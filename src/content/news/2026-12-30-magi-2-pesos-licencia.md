---
title: "Sand AI publica los pesos de MAGI-2 con una licencia no comercial"
description: "El modelo de difusión de 482B parámetros genera vídeo y audio conjuntamente; incluso una evaluación interna empresarial requiere autorización comercial."
date: 2026-12-30
source: "Sand AI"
source_url: "https://huggingface.co/sand-ai/MAGI-2"
category: "AI"
tags:
  - models
  - multimodal
  - video
  - open-weights
featured: false
priority: 7
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-30T07:30:00+01:00
---

Sand AI publicó los pesos de MAGI-2 el 28 de diciembre y fechó su nueva licencia el 29. El modelo de difusión de 482.000 millones de parámetros, con unos 27.000 millones activos por token, genera vídeo y sonido estéreo en un mismo proceso a partir de texto, imágenes iniciales o material audiovisual de referencia.

La versión base produce directamente vídeo a 540p o 720p, a 12,5 o 25 fotogramas por segundo, y audio estéreo a 44,1 kHz. Comparte una secuencia temporal de tokens entre modalidades, con 16 pasos de eliminación de ruido. No necesita una etapa separada de reescalado o interpolación de fotogramas.

El coste de infraestructura es notable. Los pesos BF16 del transformador ocupan aproximadamente 965 GB, a los que hay que sumar el codificador de texto y los componentes de audio y vídeo. El código de inferencia de Sand AI documenta ocho GPU de unos 240 GB de memoria cada una. [vLLM-Omni](https://vllm.ai/blog/2026-12-29-magi2-day0) y SGLang ofrecen otras configuraciones, incluidas cuantización y descarga de capas a memoria del host.

La licencia no es Apache 2.0 ni una licencia abierta de uso comercial. La [MAGI Model Community License](https://github.com/SandAI-org/MAGI-2/blob/main/LICENSE) permite usos no comerciales bajo sus condiciones, pero exige autorización escrita para usar el modelo o sus resultados en actividades comerciales, incluso pruebas internas de una empresa. También restringe el entrenamiento de otros modelos con sus resultados.

La publicación facilita experimentar con generación audiovisual conjunta y estudiar su ejecución distribuida. Para desarrollar un producto o evaluar el modelo en una organización con ánimo de lucro, la licencia y el consumo de memoria son dos requisitos que conviene resolver antes de preparar el despliegue.

Fuentes: [Sand AI en Hugging Face](https://huggingface.co/sand-ai/MAGI-2), [código de inferencia](https://github.com/SandAI-org/MAGI-2) y [vLLM-Omni](https://vllm.ai/blog/2026-12-29-magi2-day0).
