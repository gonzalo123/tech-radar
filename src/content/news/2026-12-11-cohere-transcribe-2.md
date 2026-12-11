---
title: "Cohere publica dos modelos de transcripción con pesos abiertos"
description: "Transcribe 2 y Nano admiten 14 idiomas, marcas temporales por palabra y ejecución propia."
date: 2026-12-11
source: "Cohere"
source_url: "https://docs.cohere.com/v2/changelog/transcribe-2"
category: "AI"
tags:
  - models
  - open-weights
  - audio
featured: false
priority: 5
placement: normal
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-11T06:34:15+01:00
---

Cohere lanzó el 7 de diciembre Transcribe 2 y Transcribe 2 Nano, dos modelos de reconocimiento de voz de 2.000 y 450 millones de parámetros respectivamente, con licencia Apache 2.0. Ambos admiten 14 idiomas, incluido el español.

Los modelos incorporan detección automática del idioma, marcas temporales por palabra y la opción de eliminar muletillas y repeticiones de la transcripción. Cohere comunica una reducción del 30 % en errores en inglés para Transcribe 2 frente a su modelo anterior, según sus evaluaciones.

Los pesos se pueden descargar desde Hugging Face y ejecutar mediante Transformers o vLLM. También están disponibles en la API de Cohere. La variante Nano ofrece una alternativa para evaluar la transcripción en equipos con recursos limitados sin enviar necesariamente el audio a una API externa.
