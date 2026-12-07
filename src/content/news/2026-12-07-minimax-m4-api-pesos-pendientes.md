---
title: "MiniMax lanza M4 en su API, con los pesos aún pendientes"
description: "El modelo multimodal declara un millón de tokens de contexto. Ya se puede evaluar por API, pero todavía no descargar para servirlo por cuenta propia."
date: "2026-12-07"
source: "MiniMax"
source_url: "https://www.minimax.io/blog/m4"
category: "AI"
tags: ["minimax","modelos","inferencia"]
placement: "normal"
draft: false
---

MiniMax anunció **M4** el 3 de diciembre y lo ofrece en su API, M Plan y MiniMax Code. Recuperamos el lanzamiento porque el modelo ya se puede evaluar en flujos largos de programación y análisis multimodal. Según el proveedor, la arquitectura reúne 2,74 billones de parámetros, de los que activa 66.000 millones por token, y admite un millón de tokens de contexto.

El punto que conviene separar: MiniMax anuncia un modelo de pesos abiertos, pero [su repositorio oficial](https://github.com/MiniMax-AI/MiniMax-M4) aún marca los pesos como pendientes. No hay una versión descargable confirmada en esa fuente ni licencia anunciada. El lanzamiento actual sirve para probar el servicio, no para planificar todavía un despliegue propio.

La [página oficial de precios](https://code.minimax.io/tools/minimax-m4) publica, en dólares por millón de tokens, 0,80 de entrada sin caché, 0,05 de lectura de caché y 3,10 de salida para la API internacional. En un flujo de programación prolongado, compararía **coste por tarea resuelta y latencia**, no solo precio por token: volver a enviar contexto y repetir intentos puede pesar más que la tarifa nominal.
