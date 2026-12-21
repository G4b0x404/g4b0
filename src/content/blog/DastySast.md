---
title: "DAST, SAST y pentest manual: por dónde empezar en AppSec"
description: Conceptos base de una auditoría de aplicaciones web
pubDate: 2026-12-11
heroImage: ../../assets/post0dastimage.png
category: Serie
series: appsec-dast
seriesOrder: 0
tags:
  - AppSec
  - DAST
  - SAST
  - OWASP
  - Pentest Web
  - Metodología
draft: false
---

Arranco una serie sobre seguridad de aplicaciones web. Antes de tocar la primera app vulnerable, un laboratorio o Burp, quiero dejar claros los conceptos que sostienen todo lo que viene. No es relleno teórico: es el marco que hace que un escaneo deje de ser *"le di play a una herramienta"* y pase a ser una auditoría con criterio.

Tres cosas: en qué se diferencia **DAST** de sus primos (SAST y pentest manual), cómo usar el **OWASP Top 10** sin memorizarlo, y el **flujo de trabajo** que se repite en cada evaluación.

## 1. DAST vs SAST vs pentest manual

Cuando se habla de *"probar la seguridad de una aplicación"* se mezclan tres enfoques que no son lo mismo. Entender la diferencia es lo primero, porque define **desde dónde atacas** y **qué vas a encontrar**.

### SAST — Análisis estático

Revisa el **código fuente** sin ejecutar la aplicación. Es la mirada desde adentro: lee el código y busca patrones peligrosos. Lo usa típicamente el equipo de desarrollo, integrado en el pipeline de CI/CD. Ve todo el interior, pero no sabe cómo se comporta la app cuando está corriendo de verdad.

### DAST — Análisis dinámico

Ataca la **aplicación en ejecución**, desde afuera, sin acceso al código. Es la mirada del atacante: manda peticiones, observa respuestas y detecta comportamientos vulnerables. Es justo el enfoque que piden las posiciones de auditoría y pentesting. No ve el código; ve cómo **reacciona** la app.

### Pentest manual

Un humano con herramientas (Burp, sobre todo) y, más importante, **criterio**. Encuentra lo que ninguna herramienta automatizada ve: fallas de lógica de negocio, cadenas de vulnerabilidades encadenadas, errores de control de acceso que dependen del contexto.

La conclusión que vale la pena interiorizar:

> El DAST automatizado detecta lo evidente. El pentest manual encuentra lo que de verdad importa.

Un escáner te dice *"falta este header"* o *"este parámetro parece inyectable"*. Está bien como punto de partida, pero el hallazgo que paga una auditoría —el que un atacante usaría para comprometer el sistema— casi siempre lo encuentra una persona probando a mano. Las herramientas son el **inicio** del trabajo, no el final.

## 2. El OWASP Top 10 como mapa, no como lista

El **OWASP Top 10** es la referencia estándar de las vulnerabilidades más críticas en aplicaciones web. Todo auditor lo conoce, y por eso es un buen esqueleto para organizar el aprendizaje.

El error es tratarlo como una lista para memorizar. La forma útil de usarlo es como un **mapa de qué buscar**: cuando te paras frente a una aplicación, el Top 10 te da las categorías por las que vale la pena empezar a hurgar.

Las que más vas a tocar en la práctica:

- **Broken Access Control** — Hoy es el número uno. El usuario accede a datos o acciones que no le corresponden (el clásico **IDOR**: cambiar un `id` en la URL y ver la cuenta de otro).
- **Inyección** — La app confía en datos del usuario y los mete sin filtrar en una consulta o comando (**SQL Injection** es el ejemplo de manual).
- **Fallas criptográficas** — Datos sensibles mal protegidos: sin cifrar, con algoritmos débiles o con secretos expuestos.
- **Diseño inseguro** — Fallas que vienen del diseño mismo, no de un bug puntual de código.
- **Mala configuración de seguridad** — Servicios con configuración por defecto, permisos de más, mensajes de error que filtran información.

Cada categoría del Top 10 va a terminar siendo, más o menos, un post de esta serie. Así el mapa se convierte en el índice.

## 3. El flujo de una auditoría web

Una auditoría no es *"lanzar un escáner y copiar el reporte"*. Es un proceso ordenado. Este es el flujo que vas a ver repetido en cada writeup de la serie, porque es como trabaja un auditor real.

### 3.1 Reconocimiento

Mapear la aplicación: qué hace, qué endpoints tiene, qué funciones y roles existen. Antes de atacar hay que entender el terreno.

### 3.2 Descubrimiento

Identificar las entradas (formularios, parámetros, cabeceras, APIs) y los puntos que huelen a problema. Aquí es donde se decide **dónde cavar**.

### 3.3 Explotación

Confirmar la vulnerabilidad con una **prueba de concepto**. No basta con sospechar: hay que demostrarla.

### 3.4 Impacto

Traducir el hallazgo a consecuencias reales: robar datos, suplantar a otro usuario, escalar privilegios. Es lo que convierte un detalle técnico en un **riesgo de negocio**.

### 3.5 Remediación

Cómo se arregla. El cierre defensivo: qué configuración, control o cambio de código habría frenado el ataque.

Cada post de esta serie va a seguir ese molde. Primero rompemos la aplicación —en un **laboratorio propio y aislado, nunca contra sistemas de terceros**— y después explicamos cómo se habría evitado. Atacar y defender son el mismo conocimiento visto desde dos lados.

## 4. Lo que viene

Con el marco claro, el siguiente paso es **montar el laboratorio**: una aplicación vulnerable corriendo en local (OWASP Juice Shop) y las herramientas listas para interceptar y atacar su tráfico (Burp Suite y OWASP ZAP). Eso lo vemos en el próximo post.
