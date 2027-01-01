---
title: "River AI publica los pesos de River-1-Base con 2,66 billones de parámetros"
description: "El modelo base activa 52.800 millones de parámetros por token y admite un contexto de un millón de tokens."
date: 2027-01-01
source: "River AI"
source_url: "https://river.ai/river-1-base"
category: "AI"
tags:
  - open-weights
  - inference
  - moe
featured: false
priority: 9
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2027-01-01T06:27:48+01:00
---

River AI publicó el 31 de diciembre River-1-Base, un modelo de mezcla de expertos con 2,66 billones de parámetros totales y 52.800 millones activos por token. Admite un contexto nativo de un millón de tokens.

El modelo combina atención local y global con tablas de memoria condicional. Según la empresa, su entrenamiento utilizó 15,42 billones de tokens. Los resultados de rendimiento publicados proceden de sus propias evaluaciones.

La [ficha técnica de Hugging Face](https://huggingface.co/riverai-org/River-1-Base) documenta una descarga de 5,32 TB y una implementación de referencia para PyTorch. La licencia permite el uso comercial y la adaptación, con condiciones sobre el nombre de los modelos derivados.

Se trata de un modelo base preentrenado, no de un asistente ajustado para seguir instrucciones. Su arquitectura reduce el cálculo por token respecto a un modelo denso de tamaño equivalente, pero el almacenamiento y la memoria necesarios siguen siendo considerables.
