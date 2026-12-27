---
title: "InclusionAI publica Ling-3.3-flash con pesos MIT"
description: "El modelo multimodal de 560.000 millones de parámetros incorpora mejoras en agentes y automatización, con contexto nativo de un millón de tokens."
date: 2026-12-27
source: "InclusionAI"
source_url: "https://huggingface.co/inclusionAI/Ling-3.3-flash"
category: "AI"
tags:
  - open-weights
  - multimodal
  - agents
  - coding
featured: false
priority: 9
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-27T06:24:42.984Z
---

Ant Group anunció el 26 de diciembre Ling-3.3-flash, desarrollado por InclusionAI, con pesos descargables bajo licencia MIT. Mantiene los 560.000 millones de parámetros de su predecesor, de los que activa 25.000 millones por token. Acepta texto, imágenes y vídeo, con una ventana de contexto nativa de un millón de tokens.

En las evaluaciones recogidas por el fabricante, pasa de 30 a 41 puntos en el índice de inteligencia de Artificial Analysis v5.1.1 y de 64,4 a 78,7 en AutomationBench-AA. Son resultados de evaluación, no garantías de rendimiento en agentes de producción.

La [distribución en Hugging Face](https://huggingface.co/inclusionAI/Ling-3.3-flash/tree/main) ocupa unos 567 GB. La documentación incluye instrucciones de despliegue con SGLang y vLLM; para servir el contexto completo, muestra configuraciones con ocho GPU H200/B200 o cuatro GB300. El tamaño activo por token no equivale a la memoria necesaria para alojar el modelo.

Para evaluar el modelo sin montar esa infraestructura, [DeepInfra](https://deepinfra.com/inclusionAI/Ling-3.3-flash) ya ofrece una API compatible con OpenAI, a 0,30 dólares por millón de tokens de entrada y 0,90 de salida. Su límite es de 262.144 tokens por solicitud, inferior al contexto nativo del modelo.
