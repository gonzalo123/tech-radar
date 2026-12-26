---
title: "Z.ai publica los pesos de GLM-5.4 para despliegue propio"
description: "La distribución MXFP8 ocupa unos 780 GB y la BF16, 1,51 TB; ambas quedan sujetas a la licencia específica del modelo."
date: 2026-12-26
source: "Z.ai"
source_url: "https://huggingface.co/zai-org/GLM-5.4"
category: "AI"
tags:
  - models
  - modelos-abiertos
  - inferencia
  - coding
featured: false
priority: 9
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
---

Z.ai publicó el 23 de diciembre los pesos descargables de GLM-5.4, el modelo multimodal que presentó en noviembre para su suscripción de programación. La nueva distribución permite ejecutar el modelo en infraestructura propia, sin depender de un servicio de inferencia del proveedor.

Hugging Face identifica 754.000 millones de parámetros. El repositorio de la distribución MXFP8 ocupa alrededor de 780 GB, frente a los 1,51 TB de la variante BF16. Son tamaños de almacenamiento, no requisitos totales de memoria durante la inferencia. Z.ai enlaza instrucciones de despliegue con SGLang, vLLM, TokenSpeed y Transformers.

El modelo conserva la arquitectura recurrente de GLM-5.4, que reutiliza un bloque de 28 capas en dos iteraciones, y la documentación de su API mantiene una ventana de contexto de un millón de tokens. La disponibilidad de los pesos no implica que cualquier equipo pueda alcanzar esa longitud con un coste razonable.

La licencia GLM-5.4 permite el uso, la modificación y la distribución, incluso comercial, con condiciones propias. Entre ellas, exige una revisión de seguridad de Z.ai antes del uso comercial a los operadores de servicios de modelos cuyos ingresos agregados con sus afiliadas superen los 1.000 millones de dólares en un periodo de doce meses. No es una licencia Apache 2.0.

Para las organizaciones que quieran evaluar el modelo con datos bajo su control, la novedad es la posibilidad de servirlo ellas mismas. La dimensión de los archivos obliga a estudiar la infraestructura y los costes de inferencia antes de plantear una migración.

Fuentes: [ficha de GLM-5.4](https://huggingface.co/zai-org/GLM-5.4), [archivos MXFP8](https://huggingface.co/zai-org/GLM-5.4/tree/main), [variante BF16](https://huggingface.co/zai-org/GLM-5.4-BF16/tree/main), [historial](https://huggingface.co/zai-org/GLM-5.4/commits/main) y [licencia](https://huggingface.co/zai-org/GLM-5.4/blob/main/LICENSE).
