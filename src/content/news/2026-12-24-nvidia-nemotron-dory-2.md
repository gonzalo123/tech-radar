---
title: "NVIDIA publica Dory 2.0, un modelo de 4B con cómputo de inferencia ajustable"
description: "El modelo reutiliza un bloque de capas entre una y cuatro veces por token para adaptar precisión y coste sin aumentar el número de parámetros."
date: 2026-12-24
source: "NVIDIA Research"
source_url: "https://research.nvidia.com/labs/nemotron/dory2.0/"
category: "AI"
tags:
  - nvidia
  - nemotron
  - llm
  - inference
  - open-weights
featured: false
priority: 8
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-24T07:31:00+01:00
---

NVIDIA presentó el 22 de diciembre Nemotron-Labs Dory2.0 4B, un modelo de lenguaje que permite elegir entre uno y cuatro ciclos internos de cálculo por petición. Los pesos están publicados en BF16, NVFP4 y GGUF, y el modelo admite contextos de hasta 256.000 tokens.

En lugar de aumentar el número de parámetros, Dory repite un bloque de 24 capas compartidas antes de producir cada token. Combina capas de atención con Gated DeltaProduct, una arquitectura que utiliza un estado de tamaño fijo. Los ciclos adicionales aumentan el cálculo por token, pero no el tamaño del modelo.

En las evaluaciones de NVIDIA, pasar de uno a cuatro ciclos elevó el resultado de SWE-bench Verified del 47,1% al 65,5%. La compañía también observó que dos ciclos redujeron el coste estimado por tarea resuelta en diez de trece pruebas frente a un único ciclo. Son mediciones del fabricante, no una garantía de rendimiento en aplicaciones reales.

La propuesta interesa a quienes despliegan modelos locales: una misma instancia puede ajustar el presupuesto de cálculo a la dificultad de las consultas. Para valorar el ahorro real conviene medir latencia, tasa de éxito y consumo en las cargas propias, no solo el coste por token.

[Pesos publicados y artículo técnico](https://research.nvidia.com/labs/nemotron/dory2.0/).
