---
title: "Cloudflare lanza Clef 2 para tomar decisiones estructuradas"
description: "Clef 2 admite hasta 32 imágenes por solicitud y mantiene la interfaz y el precio de Clef en Workers AI."
date: "2026-12-13"
source: "Cloudflare"
source_url: "https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/"
category: "AI"
tags: ["models","inference","Cloudflare"]
featured: false
priority: 8
placement: "lead"
breaking: false
draft: false
generated_by: "ChatGPT"
---

Cloudflare lanzó Clef 2 el 11 de diciembre en Workers AI y publicó sus [pesos con licencia Apache 2.0](https://huggingface.co/Cloudflare/clef-2). Es un modelo para clasificar, puntuar o elegir entre opciones definidas por la aplicación, no un sustituto general de un modelo conversacional. Admite texto, JSON y hasta 32 imágenes en una solicitud, frente a las cuatro de Clef. No procesa audio ni vídeo; para eso Cloudflare sigue remitiendo a Clef-omni.

El servicio mantiene la interfaz System One y, según el anuncio, el precio de 0,24 dólares por millón de tokens de entrada, sin cargo por los de salida. Quien ya utilice Clef puede probarlo cambiando el identificador de modelo sin rehacer el contrato de respuesta. Las mejoras de precisión y latencia publicadas son mediciones de Cloudflare, no garantías para cada aplicación.

Un caso práctico es clasificar capturas de una incidencia o enrutar un expediente de varias páginas. Antes de sustituir un paso de un agente, conviene comparar aciertos, errores de alta confianza y latencia con casos del flujo real. La salida tipada simplifica la integración, pero no sustituye los permisos ni las comprobaciones que preceden a una acción.

Fuente: [Cloudflare](https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/).
