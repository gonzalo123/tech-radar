---
title: "Zyphra publica ZAYA1.5 con decodificación especulativa por difusión"
description: "Un modelo de pesos abiertos combina generación de bloques y verificación autorregresiva en una sola pasada."
date: 2026-12-12
source: "Zyphra"
source_url: "https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion"
category: "AI"
tags:
  - open-weights
  - inference
  - agents
featured: false
priority: 7
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
---

Zyphra presentó el 10 de diciembre ZAYA1.5-8B-Diffusion, un modelo de texto con licencia Apache 2.0 y 131.072 tokens de contexto. Combina una arquitectura de mezcla de expertos con un mecanismo que propone varios tokens mediante difusión y los verifica en la misma pasada, sin recurrir a un segundo modelo.

Tiene 8.800 millones de parámetros, de los que 1.300 millones están activos por token. El checkpoint completo alcanza aproximadamente 9.500 millones al incluir las cabezas adicionales de predicción.

El fabricante comunica una aceleración de hasta 2,1 veces respecto a su propia decodificación autorregresiva y un 61,1 % en SWE-bench Verified. La mejora de velocidad disminuye con la concurrencia y todavía requiere validación independiente.

La ficha documenta imágenes específicas de vLLM para hardware NVIDIA y AMD compatible. Transformers permite cargar el modelo, pero sin aprovechar la aceleración por difusión. El interés práctico reside en evaluar si esta arquitectura reduce la latencia de agentes desplegados en infraestructura propia.
