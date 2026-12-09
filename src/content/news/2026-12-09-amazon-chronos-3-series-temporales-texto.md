---
title: "Amazon Chronos-3 incorpora contexto de texto a las previsiones de series temporales"
description: "El modelo puede tener en cuenta una parada planificada o un cambio de horario sin convertir primero el aviso en una serie numérica."
date: 2026-12-09
source: "Amazon Science"
source_url: "https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language"
category: "AI"
tags:
  - amazon
  - forecasting
  - open-weights
featured: false
priority: 8
placement: secondary
breaking: false
draft: false
---

Amazon Science presentó Chronos-3 el 4 de diciembre. La nueva familia conserva la predicción a partir de series históricas y variables numéricas y añade una entrada de texto opcional. Así, una previsión de consumo puede tener en cuenta un turno cancelado aunque el aviso solo exista como nota de operaciones.

El flujo de referencia usa un modelo de lenguaje para traducir el aviso a un vocabulario limitado que Chronos-3 incorpora a la previsión. No le pide al modelo de lenguaje que corrija los resultados a posteriori. También puede pronosticar directamente la suma, el máximo o el mínimo de un intervalo, en lugar de limitarse a dar una estimación por cada instante.

Amazon ofrece cinco tamaños y [publica los pesos de Base con licencia Apache 2.0](https://huggingface.co/amazon/chronos-3-base). Una prueba útil sería comparar la previsión con y sin las notas que ya estaban disponibles antes de cada parada, usando el mismo histórico de medidas. Eso permite distinguir si el texto aporta información o si el calendario habitual ya explica el cambio.

Fuente: [Amazon Science](https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language).
