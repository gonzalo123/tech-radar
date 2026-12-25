---
title: "Tencent publica Hy4.1 Flash con pesos descargables y mejoras en uso de ordenadores"
description: "El modelo multimodal de 220.000 millones de parámetros conserva el precio de Hy4 Flash y ofrece una variante INT4."
date: 2026-12-25
source: "Tencent Hunyuan"
source_url: "https://huggingface.co/tencent/Hy4.1-flash"
category: "AI"
tags:
  - models
  - modelos-abiertos
  - multimodal
  - computer-use
  - inferencia
featured: false
priority: 8
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
---

Tencent lanzó el 24 de diciembre Hy4.1 Flash, un modelo multimodal con pesos descargables en formato estándar y cuantizado INT4. Admite texto e imágenes, genera texto y dispone de una ventana de contexto de hasta un millón de tokens. Mantiene el precio de la API de Hy4 Flash.

Su arquitectura de mezcla de expertos suma 220.000 millones de parámetros, de los que activa aproximadamente 12.000 millones por token. Combina atención dispersa y ventanas deslizantes e incorpora un modelo auxiliar para acelerar la generación mediante decodificación especulativa.

Tencent atribuye al nuevo entrenamiento mejoras en la generación de interfaces web, el manejo de documentos y el uso de aplicaciones. En su evaluación OSWorld 2.1, Hy4.1 Flash obtuvo un 74,9 % de éxito, 6,8 puntos porcentuales más que Hy4 Flash. Los resultados proceden del fabricante y no garantizan ese rendimiento en flujos de trabajo reales.

Los pesos se distribuyen bajo la licencia Tencent Hy, no Apache 2.0. El fabricante documenta su despliegue con vLLM y SGLang mediante una API compatible con OpenAI. La variante INT4 reduce los requisitos de memoria, aunque el tamaño total sigue exigiendo infraestructura considerable.

Fuentes: [ficha técnica de Tencent](https://huggingface.co/tencent/Hy4.1-flash) y [registro oficial de versiones](https://hunyuan.tencent.com/model/hy-model/update-log).
