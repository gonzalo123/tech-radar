---
title: "Vercel activa en beta pública el enrutamiento automático de modelos"
description: "AI Gateway selecciona modelos por dificultad y coste, conservando la afinidad de sesión para aprovechar las cachés de prompts."
date: 2026-12-28
source: "Vercel"
source_url: "https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway"
category: "AI"
tags:
  - agents
  - llm-cost
  - observability
  - claude-code
featured: false
priority: 8
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-28T06:24:40.681Z
---

Vercel lanzó el 26 de diciembre la beta pública de Auto Routing en AI Gateway. Las aplicaciones envían peticiones de texto al identificador `vercel/auto`; un modelo de decisión clasifica su dificultad y el gateway selecciona un modelo elegible teniendo en cuenta su capacidad y el coste estimado.

La diferencia con una selección independiente para cada petición es que mantiene la afinidad de sesión. Mientras la caché del contexto siga activa, evita cambiar a un modelo más barato si eso implica volver a procesar todo el historial. Puede escalar a un modelo más capaz cuando compense perder la caché, y mantiene el modelo durante las iteraciones de herramientas.

Es compatible con AI SDK 6 o posterior y con las interfaces OpenAI Chat Completions, Responses y Anthropic Messages. Los registros de AI Gateway permiten consultar qué modelo y proveedor respondieron y por qué se eligieron. No existe un recargo específico de enrutamiento, pero se factura por tokens tanto la inferencia final como la clasificación cuando esta se ejecuta.

La [documentación](https://vercel.com/docs/ai-gateway/models-and-providers/auto-routing) advierte de que Auto Routing no admite credenciales propias de proveedores (BYOK). La retención cero y la prohibición de entrenamiento con los prompts tampoco están garantizadas por defecto para los modelos de destino. Para un proxy de agentes de programación, el aspecto más interesante es el coste de perder una caché de contexto extensa: conviene medirlo antes de establecer reglas de cambio de modelo por petición.
