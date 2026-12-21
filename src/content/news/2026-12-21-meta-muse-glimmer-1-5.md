---
title: "Meta publica Muse Glimmer 1.5 para ejecutar agentes en local"
description: "El modelo multimodal de 30.000 millones de parámetros incorpora pesos cuantizados y un motor de inferencia local."
date: 2026-12-21
source: "Meta AI"
source_url: "https://research.meta.ai/blog/muse-glimmer-1-5"
category: "AI"
tags:
  - meta
  - agents
  - open-weights
featured: false
priority: 8
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-21T06:35:32+01:00
---

Meta presentó el 18 de diciembre Muse Glimmer 1.5, un modelo multimodal denso de 30.000 millones de parámetros orientado a programación y agentes que pueden funcionar sin conexión a servicios externos.

La compañía distribuye pesos en precisión completa y variantes INT4 y NVFP4. Según sus estimaciones, la variante INT4 requiere unos 22,1 GiB para los pesos y la caché de un millón de tokens, sin contar entre 2,5 y 3,5 GiB adicionales de buffers de ejecución.

Meta también publica muse-inference, un motor de inferencia para hardware local. El modelo admite imágenes y vídeo y cuenta con soporte en llama.cpp, ExecuTorch, vLLM y SGLang.

La disponibilidad de pesos permite evaluar agentes de programación locales sin enviar el código a una API externa. La memoria necesaria y el rendimiento efectivo dependerán del hardware y de la longitud del contexto.
