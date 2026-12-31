---
title: "LLaDA3.0-Air-Preview propone y verifica bloques de tokens con un solo modelo"
description: "InclusionAI publica con licencia MIT los pesos de un modelo de visión y lenguaje que combina difusión por bloques y verificación autorregresiva."
date: 2026-12-31
source: "InclusionAI"
source_url: "https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview"
category: "AI"
tags:
  - open-weights
  - inference
  - multimodal
  - agents
featured: false
priority: 8
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-31T07:27:37+01:00
---

InclusionAI, el equipo de Ant Group, publicó el 30 de diciembre los pesos de LLaDA3.0-Air-Preview bajo licencia MIT. El modelo de visión y lenguaje genera varios tokens en paralelo mediante difusión por bloques y verifica la propuesta en una sola pasada autorregresiva. Así evita tener que desplegar un segundo modelo para preparar el borrador.

El equipo [comparó ambos modos de generación](https://www.inclusion-ai.org/LLaDA3.0/) sobre el mismo modelo en BF16. Frente a la generación convencional, token a token, midió una aceleración media de 3,27× en tareas generales y de 2,58× en las que combinan texto e imagen.

En las pruebas con agentes, el factor de 2,44× corresponde a los pasos del modelo, no a la tarea completa. Si un agente dedica cinco segundos a generar texto y otros cinco a esperar a una herramienta, acelerar la generación en esa proporción reduciría el total de diez a unos siete segundos. Es un ejemplo de cálculo, no una medición del laboratorio.

La descarga ocupa unos 233 GiB. La configuración de referencia utiliza Linux, cuatro GPU compatibles con BF16 y FlashAttention-3 y una rama específica de SGLang. El ejemplo admite una sola petición activa, por lo que las cifras no permiten estimar cuántos usuarios simultáneos podría atender un servidor.
