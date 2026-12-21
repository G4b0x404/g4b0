---
title: "Inyección SQL de principio a fin: de Burp a sqlmap en OWASP Juice Shop"
description: Montaje del lab y explotación de SQL Injection en una app web vulnerable
pubDate: 2026-12-11
category: Serie
series: appsec-dast
seriesOrder: 2
tags:
  - AppSec
  - SQL Injection
  - OWASP
  - Juice Shop
  - Burp Suite
  - sqlmap
  - Pentest Web
draft: true
---

Primer ataque de la serie de AppSec. Vamos a explotar una **inyección SQL** de principio a fin sobre [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/): primero un bypass de autenticación a mano, luego extracción de datos con `UNION`, y al final lo automatizamos con `sqlmap`. Cierre con la remediación.

Todo corre en un **laboratorio propio y aislado**. Nunca contra aplicaciones de terceros.

## 1. El lab

El laboratorio ya lo montamos en el [post anterior](/blog/herramientas-appsec-juiceshop/): Juice Shop corriendo en Docker en `http://localhost:3000`. Para este writeup solo sumamos **Burp Suite como proxy de interceptación**, que es lo que nos deja modificar las peticiones a mano.

Configura el navegador para pasar por Burp (`127.0.0.1:8080`) e instala el certificado CA para ver tráfico HTTPS. Con esto podemos **ver, pausar y modificar** cada petición antes de que llegue a la app.

> 📸 **Captura pendiente** — `images_sqli/01-burp-proxy.png`: tráfico de Juice Shop interceptado en Burp

## 2. Reconocimiento del punto de inyección

Buscamos entradas que lleguen a una consulta SQL. Dos candidatos clásicos en Juice Shop: el **login** (`POST /rest/user/login`) y la **búsqueda de productos** (`GET /rest/products/search?q=`).

Para detectar inyección, mandamos una comilla simple en el parámetro de búsqueda y observamos la respuesta:

```
GET /rest/products/search?q=test'
```

> 📸 **Captura pendiente** — `images_sqli/02-error-sqlite.png`: error SQL devuelto por la app

La app devuelve un error de SQL que, además de confirmar la inyección, nos filtra el motor: **SQLite**. Un error así ya es una mala señal de higiene: la aplicación está construyendo la consulta concatenando nuestra entrada directamente.

## 3. Bypass de autenticación (login SQLi)

El endpoint de login arma, por detrás, una consulta parecida a esta:

```sql
SELECT * FROM Users WHERE email = '<entrada>' AND password = '<hash>'
```

Si en el campo `email` inyectamos una condición siempre verdadera y comentamos el resto, anulamos la verificación de contraseña. Interceptamos el login en Burp y modificamos el cuerpo JSON:

```json
{ "email": "' OR 1=1--", "password": "x" }
```

La consulta resultante queda, en la práctica:

```sql
SELECT * FROM Users WHERE email = '' OR 1=1--' AND password = '...'
```

El `OR 1=1` hace que la condición sea siempre verdadera y el `--` comenta el chequeo de contraseña. La app nos devuelve un token de sesión del **primer usuario de la tabla** (el administrador): entramos sin credenciales válidas.

> 📸 **Captura pendiente** — `images_sqli/03-login-bypass.png`: sesión de admin obtenida vía login SQLi

## 4. Extracción de datos con UNION

El bypass de login es ruidoso pero limitado. Con una inyección **UNION-based** en la búsqueda podemos leer otras tablas, como la de usuarios.

Primero determinamos cuántas columnas devuelve la consulta original (la tabla `Products` de Juice Shop tiene 9). Luego montamos un `UNION SELECT` que calce ese número de columnas y colocamos los campos interesantes (`email`, `password`) en las posiciones visibles:

```
GET /rest/products/search?q=qwert')) UNION SELECT id, email, password, '4','5','6','7','8','9' FROM Users--
```

> 📸 **Captura pendiente** — `images_sqli/04-union-dump.png`: hashes de usuarios extraídos vía UNION

La respuesta ahora incluye los correos y los **hashes de contraseña** de todos los usuarios, mezclados con el listado de productos. De aquí a crackear los hashes offline hay un paso corto.

## 5. Automatizando con sqlmap

Lo anterior demuestra el control manual, que es lo que importa entender. Para acelerar la extracción, apuntamos `sqlmap` al mismo endpoint:

```bash
sqlmap -u "http://localhost:3000/rest/products/search?q=test" \
  --dbms=sqlite --batch --dump
```

`sqlmap` confirma la inyección, identifica el motor y vuelca las tablas automáticamente. Es la parte "DAST automatizado" del asunto: rápido, pero fue el reconocimiento manual el que encontró y entendió el punto de entrada.

> 📸 **Captura pendiente** — `images_sqli/05-sqlmap-dump.png`: sqlmap volcando la base de datos

## 6. La misma falla con cada herramienta

Vale la pena mirar esta misma inyección con los tres enfoques del Post 0, porque deja clarísimo qué cubre cada uno:

- **SAST (Semgrep)** — sobre el código fuente, marca la línea donde la consulta se arma concatenando la entrada del usuario. Te apunta la **causa raíz**, pero no confirma si es explotable en ejecución.
- **DAST (OWASP ZAP)** — con el *active scan* sobre la app corriendo, ZAP detecta la inyección **desde afuera**, sin ver el código. Confirma que es explotable, pero no te dice en qué línea está.
- **Manual (Burp + sqlmap)** — lo que hicimos arriba: encontrar, entender y explotar la cadena completa hasta volcar la base.
- **SCA (Snyk) — no aplica.** Snyk busca dependencias vulnerables, no la lógica propia de la app. Esta SQLi vive en el código de la aplicación, así que Snyk no la vería. Es el ejemplo perfecto de que ninguna herramienta lo cubre todo.

> 📸 **Captura pendiente** — `images_sqli/06-semgrep-sqli.png`: Semgrep marcando la consulta vulnerable en el código

> 📸 **Captura pendiente** — `images_sqli/07-zap-sqli.png`: ZAP detectando la inyección en el active scan

## 7. Impacto

Con una sola inyección logramos:

- **Bypass de autenticación**: acceso como administrador sin credenciales.
- **Fuga de datos**: volcado de la tabla de usuarios (correos y hashes).
- Base para **escalar**: crackeo offline de los hashes y acceso a cuentas reales.

En una aplicación real esto equivale a comprometer toda la base de clientes desde un único parámetro mal manejado.

## 8. Remediación

La raíz del problema es construir SQL concatenando entrada del usuario. Cómo se cierra:

- **Consultas parametrizadas / prepared statements** — el motor trata la entrada como dato, nunca como código. Es la defensa principal y la que de verdad elimina la clase de bug.
- **Usar el ORM correctamente** — evitar consultas crudas con interpolación de strings; dejar que el ORM parametrice.
- **Validación y normalización de entrada** — como capa adicional, no como defensa única.
- **Mensajes de error genéricos** — no devolver el error del motor al cliente; eso ya le regaló al atacante el tipo de base de datos.
- **Mínimo privilegio en la cuenta de BD** — para acotar el daño si la inyección igual ocurre.

## Cierre

La inyección SQL sigue viva porque nace de algo simple: confiar en la entrada del usuario dentro de una consulta. El patrón de este writeup —reconocer, explotar a mano, automatizar y luego remediar— es el mismo molde que vamos a repetir con cada categoría del OWASP Top 10. En el próximo post: **Broken Access Control / IDOR**.

<!--
NOTA DE BORRADOR (quitar antes de publicar):
Cuando montes el lab y tengas las capturas, crea la carpeta images_sqli/ dentro
de content/blog/ y reemplaza cada bloque "📸 Captura pendiente" por la imagen real:
![descripción](images_sqli/01-juiceshop-home.png)
-->
