---
title: "vLLM Semantic Router publica MOBIUS-1, un modelo de decisiones multimodal"
description: "El modelo abierto evalúa varias preguntas sobre un contexto compartido y devuelve probabilidades, con extensiones para extraer y verificar información."
date: 2026-12-29
source: "vLLM Semantic Router"
source_url: "https://huggingface.co/vllm-sr/mobius-1"
category: "AI"
tags:
  - decision-models
  - agents
  - models
  - inference
  - rag
featured: false
priority: 5
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-29T06:25:08.747Z
---

El proyecto [vLLM Semantic Router](https://github.com/vllm-project/semantic-router) anunció MOBIUS 1.0 el 24 de diciembre. Su primer modelo, MOBIUS-1, tiene unos 28.400 millones de parámetros contando la parte visual. Sustituye la capa de generación del modelo base por una capa de decisión que devuelve probabilidades para las alternativas propuestas, sin decodificar una respuesta textual.

Puede evaluar varias cuestiones sobre una sola entrada de texto, imagen, vídeo o PDF. El núcleo admite elección entre opciones, respuestas binarias y puntuaciones; seis extensiones añaden extracción de campos, identificación de fragmentos, verificación de respuestas frente a sus fuentes, relaciones y localización y seguimiento visual. Estas extensiones requieren un segundo procesamiento del contexto.

La ficha técnica indica una ventana de 65.536 posiciones, hasta 128 preguntas por llamada con Transformers y hasta 4.096 si se utiliza el runtime de vLLM Semantic Router. Los pesos están publicados bajo Apache 2.0 en BF16, FP8 e INT4. La versión BF16 requiere aproximadamente 64 GB de memoria de GPU. La guía de Transformers usa código personalizado del repositorio, que conviene revisar y fijar por revisión antes de desplegar.

Es una opción autohospedable para clasificar solicitudes, seleccionar modelos o herramientas y comprobar si una respuesta se apoya en una fuente. La documentación del [runtime](https://vllm-sr.ai/docs/model-runtime/supported-models/mobius/overview/) advierte de que no todas las extensiones se integran directamente con las reglas del router. La calibración, coste y latencia deben evaluarse con datos propios; las decisiones probabilísticas no sustituyen los controles de autorización.
