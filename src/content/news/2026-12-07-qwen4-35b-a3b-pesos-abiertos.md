---
title: "Qwen publica los pesos de Qwen4-35B-A3B bajo Apache 2.0"
description: "Un modelo de texto e imagen descargable, con 3.000 millones de parámetros activos por token y más de un millón de tokens de contexto nativo."
date: "2026-12-07"
source: "Qwen"
source_url: "https://huggingface.co/Qwen/Qwen4-35B-A3B"
category: "AI"
tags: ["qwen","modelos-abiertos","inferencia"]
placement: "secondary"
draft: false
---

El equipo de Alibaba Qwen publicó el 4 de diciembre los pesos de **Qwen4-35B-A3B** en Hugging Face y ModelScope, bajo licencia Apache 2.0. Recuperamos el lanzamiento porque añade a la familia Qwen4 una opción descargable distinta del modelo comercial Qwen4-Max. Admite entradas de texto e imagen y la ficha técnica declara un contexto nativo de 1.048.576 tokens.

El nombre no describe por sí solo el tamaño en memoria. Qwen indica 35.000 millones de parámetros en el modelo de lenguaje, con 3.000 millones activos por token, más componentes adicionales de embeddings y predicción. Que solo participe una parte de los expertos en cada paso reduce el cálculo, pero no convierte el conjunto de pesos en el de un modelo de 3.000 millones.

Para comparar inferencia local y API, probaría primero un lote pequeño de documentos o capturas con la longitud real de producción. Mediría memoria y latencia antes de dimensionar un servidor para el máximo de contexto. La ficha oficial documenta compatibilidad con Transformers, vLLM y SGLang; comprobaría las versiones antes de elegir el motor.

Fuentes: [ficha oficial y licencia](https://huggingface.co/Qwen/Qwen4-35B-A3B) y [anuncio fechado del equipo Qwen](https://github.com/QwenLM/Qwen4/blob/main/README.md#news).
