---
title: "NVIDIA publica Nemotron 3.5 Decision para decisiones de agentes"
description: "El modelo abierto de 8.000 millones de parámetros devuelve probabilidades sobre opciones predefinidas sin generar texto."
date: "2026-12-17"
source: "NVIDIA"
source_url: "https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/"
category: "AI"
tags: ["models","agents","inference"]
featured: false
priority: 8
placement: "lead"
breaking: false
draft: false
generated_by: "ChatGPT"
---

NVIDIA presentó el 15 de diciembre Nemotron 3.5 Decision, un modelo abierto de 8.000 millones de parámetros especializado en elegir entre alternativas definidas por una aplicación. Recibe el contexto, una pregunta y las opciones, y devuelve probabilidades sin generar una respuesta textual.

Dispone de dos modos: uno reutiliza la lectura del contexto para varias preguntas y otro procesa cada pregunta junto con el contexto para mejorar la precisión. NVIDIA ofrece pesos en BF16 y NVFP4 y señala compatibilidad con vLLM, SGLang y llama.cpp.

El modelo permite separar decisiones de enrutamiento y clasificación del razonamiento generativo de un agente. Las probabilidades pueden servir para derivar casos dudosos a otro modelo o a una persona, previa calibración con datos propios. No sustituyen los controles de autorización.

Fuente: [NVIDIA](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/).
