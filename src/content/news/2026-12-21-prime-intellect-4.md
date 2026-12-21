---
title: "Prime Intellect publica INTELLECT-4 y su entorno de agentes recursivos"
description: "El modelo de pesos descargables se ha entrenado junto a un entorno de ejecución de Python y delegación de tareas."
date: 2026-12-21
source: "Prime Intellect"
source_url: "https://www.primeintellect.ai/blog/intellect-4"
category: "AI"
tags:
  - agents
  - open-weights
  - python
featured: false
priority: 5
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-21T06:35:32+01:00
---

Prime Intellect publicó el 18 de diciembre INTELLECT-4, un modelo MoE de 284.000 millones de parámetros totales y 13.000 millones activos, con un contexto de un millón de tokens. El lanzamiento incluye los pesos y las herramientas utilizadas en su posentrenamiento.

El modelo parte de DeepSeek V4 Flash Base y se ha entrenado junto a Prime Agent. Este entorno permite ejecutar Python en un kernel persistente, invocar herramientas desde código, delegar subtareas y compactar el contexto durante trabajos prolongados.

Los pesos están disponibles en Hugging Face y el fabricante ofrece acceso mediante Prime Inference y OpenRouter. La publicación conjunta del modelo y su entorno permite estudiar cómo influye el diseño del agente en el rendimiento, más allá de comparar modelos aislados.
