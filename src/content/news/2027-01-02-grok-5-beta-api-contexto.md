---
title: "Grok 5 llega en beta con acceso restringido a la API"
description: "La beta admite 576.000 tokens de contexto y duplica la tarifa de toda la petición cuando la entrada alcanza los 256.000 tokens."
date: 2027-01-02
source: "SpaceX Super Intelligence"
source_url: "https://spacexsi.com/news/grok-5"
category: "AI"
tags:
  - grok
  - models
  - coding-agents
  - inference
featured: false
priority: 7
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2027-01-02T07:28:58+01:00
---

SpaceX Super Intelligence presentó el 31 de diciembre Grok 5, un modelo de 1,8 billones de parámetros orientado a la programación y la ingeniería. Su arquitectura de tipo *transformer* reutiliza capas en bucle al procesar cada token. Durante la beta, solo los equipos empresariales seleccionados pueden acceder a él por API.

El modelo `grok-5-beta` acepta texto e imágenes y responde con texto. La [documentación de la API](https://docs.grok.com/developers/grok-5-beta) fija en 576.000 tokens la suma de entrada y salida. El millón de tokens anunciado por la compañía está previsto para después de la beta.

El umbral que determina el precio es más bajo. Con menos de 256.000 tokens de entrada, la [tarifa promocional](https://docs.grok.com/developers/models/grok-5-beta) por millón de tokens es de 1 dólar por la entrada, 0,10 dólares por la entrada en caché y 3 dólares por la salida. Al alcanzar ese umbral se duplican las tres tarifas para toda la petición, no solo para el exceso.

Por ejemplo, si un agente envía 250.000 tokens de un repositorio y genera 10.000, el coste de los tokens es de 0,28 dólares sin caché. Si añade otros 20.000 tokens de código y mantiene la misma salida, el coste sube a 0,60 dólares. En la primera petición el total ya supera los 256.000 tokens, pero solo cuenta la entrada para elegir la tarifa.
