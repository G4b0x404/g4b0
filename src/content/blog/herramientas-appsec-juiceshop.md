---
title: "SAST, SCA y DAST en acción: las herramientas de AppSec sobre OWASP Juice Shop"
description: Correr las herramientas reales sobre una misma app y comparar qué encuentra cada una
pubDate: 2026-12-11
heroImage: ../../assets/appsec-tools-banner.png
category: Serie
series: appsec-dast
seriesOrder: 1
tags:
  - AppSec
  - SAST
  - SCA
  - DAST
  - Semgrep
  - Snyk
  - OWASP ZAP
  - Juice Shop
draft: false
---

En el post anterior vimos la teoría: SAST mira el código, DAST ataca la app corriendo, y el pentest manual encuentra lo que las herramientas no ven. Ahora lo hacemos tangible: corremos las herramientas **reales** sobre una misma aplicación —[OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)— y comparamos qué detecta cada enfoque.

La gracia es que Juice Shop es **open source**, así que podemos analizar su código fuente (SAST/SCA) y además atacarlo en ejecución (DAST). Mismo objetivo, dos miradas.

Todo corre en un **laboratorio propio y aislado**.

## 1. El lab: dos vías, dos propósitos

Vamos a **atacar** y a **analizar** la misma app, así que la obtenemos de dos formas **independientes** (no son pasos encadenados):

**a) La imagen Docker — para el DAST.** Baja una versión ya empaquetada desde Docker Hub y la corre; no necesita el código fuente. Es la app en ejecución que ZAP va a atacar:

```bash
docker run --rm -p 3000:3000 bkimminich/juice-shop
```

La app queda en `http://localhost:3000`.

**b) El código fuente — para el SAST/SCA.** Semgrep y Snyk analizan archivos de código, no una app corriendo, así que clonamos el repo (no hace falta ejecutarlo, solo tenerlo en disco para escanearlo):

```bash
git clone https://github.com/juice-shop/juice-shop.git
cd juice-shop
```

En resumen: la imagen Docker corre la app sola (DAST) y el clon solo sirve para escanear el código (SAST/SCA). Son dos descargas en paralelo, cada una para su herramienta.

![Juice Shop corriendo en localhost:3000](images_tools/01-juiceshop-home.png)

## 2. SAST con Semgrep

Semgrep analiza el código fuente buscando patrones peligrosos, sin ejecutar nada. Es gratis y rápido:

```bash
semgrep scan --config auto .
```

En nuestro lab, la versión gratuita (**Semgrep OSS**) escaneó **1220 archivos** con 406 reglas y reportó **69 hallazgos**: patrones peligrosos en el código como consultas construidas por concatenación, uso inseguro de funciones y malas prácticas. Es la mirada "desde adentro".

![Semgrep escaneando el código de Juice Shop](images_tools/02-semgrep-scan.png)

![Resumen del escaneo: 69 hallazgos sobre 1220 archivos](images_tools/02-semgrep-summary.png)

## 3. SCA con Snyk

Snyk se enfoca en **dependencias vulnerables** (Software Composition Analysis). Juice Shop incluye librerías viejas a propósito, así que es ideal para mostrarlo:

```bash
npm install -g snyk
snyk auth
snyk test        # dependencias vulnerables (SCA)
snyk code test   # análisis de código (SAST)
```

El reporte lista paquetes con CVEs conocidos y la ruta por la que entran. En nuestro lab, `snyk test` revisó **530 dependencias** y encontró **127 issues** en 298 rutas vulnerables: **6 críticas, 56 altas, 62 medias y 3 bajas**. En un banco esto es media auditoría: la mayoría de hallazgos reales viven en las dependencias, no en el código propio.

![snyk test: dependencias vulnerables de Juice Shop](images_tools/03-snyk-test.png)

![Resumen de Snyk: 127 issues (6 críticas, 56 altas, 62 medias, 3 bajas)](images_tools/03-snyk-summary.png)

Snyk además hace **SAST** sobre tu propio código con `snyk code test`. En el lab reportó **340 issues** (27 altas, 31 medias, 282 bajas): contraseñas y secretos hardcodeados, transmisión en texto claro (HTTP), entre otros. Así una sola herramienta cubre las dos caras: dependencias (SCA) y código propio (SAST).

![snyk code test: hallazgos en el código propio](images_tools/03-snyk-code.png)

![Resumen de Snyk Code: 340 issues (27 altas, 31 medias, 282 bajas)](images_tools/03-snyk-code-summary.png)

## 4. SonarQube (opcional): el dashboard de banco

Si quieres mostrar el formato que se usa en empresas grandes, SonarQube Community te da el dashboard clásico de calidad + seguridad. Es más pesado, así que lo dejo como opcional. Se levanta con Docker:

```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:community
```

Luego creas el proyecto, generas un token y lanzas el análisis con el scanner sobre el código:

```bash
docker run --rm --network host \
  -e SONAR_HOST_URL="http://localhost:9000" \
  -e SONAR_TOKEN="<tu_token>" \
  -v "$(pwd):/usr/src" \
  sonarsource/sonar-scanner-cli \
  -Dsonar.projectKey=juice-shop -Dsonar.sources=.
```

Sobre las **76k líneas** de Juice Shop, el dashboard reportó **65 issues de seguridad**, **107 de fiabilidad** y **124 de mantenibilidad**. El valor acá no es solo el número, sino el formato: es el panel que un equipo de seguridad en un banco revisa a diario.

![Dashboard de SonarQube para Juice Shop](images_tools/04-sonarqube.png)

## 5. DAST con OWASP ZAP

Ahora la mirada "desde afuera": ZAP ataca la app en ejecución sin ver el código. Un escaneo baseline rápido, generando además un reporte HTML con el flag `-r`:

```bash
docker run --rm -t --network host -v "$(pwd):/zap/wrk:rw" zaproxy/zap-stable \
  zap-baseline.py -t http://localhost:3000 -r zap-report.html
```

Abres `zap-report.html` en el navegador y tienes el reporte con las alertas por severidad. En el lab, ZAP resumió: **0 alertas de riesgo alto, 2 medias, 3 bajas y 3 informativas** (0 falsos positivos), sobre todo **headers de seguridad faltantes** (Content-Security-Policy, Cross-Origin-Embedder-Policy) y configuración. Es rápido, pero genérico: el baseline es **pasivo**, así que ve lo que está a la vista desde afuera (headers, cookies) y **no** la inyección SQL de fondo. Para eso hace falta el *active scan* o, mejor, el análisis manual — lo vemos en el próximo post.

![Reporte HTML de OWASP ZAP sobre Juice Shop](images_tools/05-zap.png)

## 6. Comparando: qué encontró cada uno

Esta es la tabla que vale oro, porque muestra en concreto la tesis del post anterior:

| Enfoque | Herramienta | Hallazgos en el lab | Qué cubre bien | Qué se le escapa |
| --- | --- | --- | --- | --- |
| SAST | Semgrep | 69 hallazgos (1220 archivos) | Patrones peligrosos en el código | Si la ruta es explotable en ejecución |
| SAST | Snyk Code | 340 issues | Secretos hardcodeados, HTTP en claro | El contexto de runtime |
| SCA | Snyk | 127 issues (6 crít., 56 altas) | Dependencias con CVEs conocidos | La lógica propia de la app |
| Calidad | SonarQube | 65 seg. / 107 fiab. / 124 mant. | Panel de calidad + seguridad | La explotabilidad real |
| DAST | ZAP | 2 medias, 3 bajas | Fallos visibles desde afuera (headers, config) | Lógica de negocio y cadenas complejas |
| Manual | Burp + criterio | la SQLi explotada (próximo post) | La explotación real y encadenada | Lento; depende del analista |

La conclusión se sostiene sola: cada herramienta cubre una franja, ninguna lo ve todo, y el hallazgo que de verdad compromete la app casi siempre lo cierra el análisis manual. Eso es lo que veremos en el próximo post.

## 7. Las herramientas comerciales (contexto)

En una empresa grande o un banco te vas a cruzar con herramientas de pago que no montamos aquí, pero conviene conocer:

- **SAST:** Checkmarx, Fortify.
- **DAST:** Acunetix, Invicti, AppScan.

Hacen lo mismo que las gratuitas con más integración y soporte. Nombrarlas importa: en una entrevista demuestra que conoces el panorama real, no solo las open source.

## Cierre

Las herramientas son el punto de partida de toda auditoría, no el final. Ya vimos qué encuentra cada una sobre Juice Shop; en el próximo post bajamos al detalle con la primera vulnerabilidad a mano: **inyección SQL de principio a fin**, de Burp a sqlmap.
