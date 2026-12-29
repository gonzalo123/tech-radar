---
title: "Kimi K3.2 Flash ya figura entre los modelos disponibles de la API de Moonshot"
description: "El acceso por consumo permite integrar el modelo de un millón de tokens de contexto y ajustar cinco niveles de razonamiento."
date: 2026-12-29
source: "Moonshot AI"
source_url: "https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart"
category: "AI"
tags:
  - kimi
  - moonshot
  - models
  - api
  - agents
  - llm-cost
featured: false
priority: 7
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-29T06:24:52.717Z
---

Tras su presentación del 22 de diciembre, Kimi K3.2 Flash, que hasta entonces estaba disponible en las aplicaciones de Kimi mientras se esperaba la API pública, ya aparece en el [catálogo de modelos disponibles de Moonshot](https://platform.kimi.ai/docs/models). La guía de integración utiliza el identificador `kimi-k3.2-flash` y el endpoint de Chat Completions compatible con el SDK de OpenAI.

Conserva las tarifas anunciadas inicialmente: 0,30 dólares por millón de tokens de entrada, 1,20 por millón de salida y 0,006 por millón de entrada recuperada de caché. Se necesita una clave de API y saldo disponible; los límites de uso dependen del nivel de cuenta. Admite entrada de imágenes y vídeo, streaming, llamadas a herramientas y salida estructurada.

El modo de razonamiento permanece habilitado. El parámetro `reasoning_effort` permite elegir entre cinco niveles, desde `low` hasta `max`, y este último es el valor predeterminado. Para tareas repetitivas de un agente, reducir ese esfuerzo explícitamente permite controlar mejor latencia y consumo; la calidad debe medirse con casos propios.

La novedad es el acceso documentado por API, no una nueva versión de los pesos. Moonshot anunció estos últimos para más adelante en su [presentación original](https://www.kimi.ai/blog/kimi-k3-2-flash).
