---
title: "Thinking Machines publica los pesos de Inkling 2 Mini antes de su ajuste como asistente"
description: "El modelo base se puede descargar bajo Apache 2.0 y ajustar con LoRA en Tinker."
date: "2026-12-14"
source: "Thinking Machines Lab"
source_url: "https://thinkingmachines.ai/news/inkling-2-mini-base/"
category: "AI"
tags: ["modelos-abiertos","inferencia-local"]
featured: false
priority: 7
placement: "secondary"
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: "2026-12-14T06:25:22.543Z"
---

Thinking Machines Lab publicó el 11 de diciembre Inkling 2 Mini Base, los pesos del modelo antes del entrenamiento que lo convirtió en un asistente. La novedad respecto a Inkling 2 Mini, ya publicado en noviembre, es el acceso a ese punto de partida para comparar técnicas de ajuste sin heredar el comportamiento conversacional de la versión final.

El modelo acepta texto e imágenes y genera texto. Tiene 26.400 millones de parámetros y se distribuye en un archivo de unos 20 GB; la [ficha técnica](https://thinkingmachines.ai/model-card/inkling-2-mini-base/) recomienda al menos 32 GB de VRAM para otras GPU además de la DGX Spark probada por el laboratorio. Los pesos se descargan desde Hugging Face bajo Apache 2.0. Tinker ofrece ajuste mediante LoRA y una API de completado de texto.

No es una actualización del asistente de noviembre ni está pensado para sustituirlo en producción: no sigue instrucciones ni usa un formato de chat de serie, y el laboratorio no publica una batería de evaluaciones específica para esta variante.
