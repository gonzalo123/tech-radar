---
title: "Amazon Ergo 1.0 llega a Bedrock con pesos abiertos"
description: "Modelo de programación y agentes con un millón de tokens de contexto y precios desde 1 y 3 dólares por millón de tokens."
date: 2026-12-02
source: "AWS"
source_url: "https://docs.aws.amazon.com/es_es/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html"
category: "AI"
tags:
  - bedrock
  - agents
  - open-weights
  - coding
featured: false
priority: 9
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
---

Amazon lanzó el 1 de diciembre Ergo 1.0, un modelo de texto especializado en programación y tareas agénticas de larga duración. Su arquitectura de mezcla de expertos tiene 1,1 billones de parámetros totales y 55.000 millones activos por token. Los pesos se pueden descargar bajo la licencia Amazon Ergo Open-Weights.

El contexto alcanza un millón de tokens y la salida máxima es de 131.072 tokens. En Bedrock, la inferencia global cuesta 1 dólar por millón de tokens de entrada y 3 dólares por millón de salida; las tarifas del perfil estadounidense son de 1,10 y 3,30 dólares respectivamente.

El modelo admite Responses, Chat Completions, Converse e InvokeModel, llamadas a herramientas y caché de prompts. AWS documenta su integración con Codex, Kiro, OpenCode y Claude Code, este último mediante un proxy LiteLLM.

La inferencia se ofrece mediante perfiles globales o estadounidenses, sin perfil exclusivamente europeo ni ejecución en una sola región. AWS indica que aplica retención cero de datos y acceso cero por operadores. La residencia geográfica debe evaluarse por separado.
