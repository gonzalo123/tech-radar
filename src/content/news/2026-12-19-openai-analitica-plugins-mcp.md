---
title: "OpenAI añade métricas de adopción y rendimiento a los plugins de ChatGPT y Codex"
description: "El panel mide la activación y la retención del plugin y desglosa errores y latencia por herramienta MCP."
date: 2026-12-19
source: "OpenAI"
source_url: "https://community.openai.com/t/plugin-analytics-for-chatgpt-and-codex-updates-to-plugin-extensions-publishing-and-review/1439375"
category: "DevTools"
tags:
  - openai
  - chatgpt
  - codex
  - mcp
  - observability
featured: false
priority: 7
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-19T06:24:52.061Z
---

OpenAI anunció el 18 de diciembre un panel de analítica en beta para los plugins publicados en su directorio. Muestra instalaciones, el paso al primer uso y la retención. Por cada herramienta MCP desglosa intentos, errores y tiempos de respuesta. Los datos se actualizan a diario y pueden exportarse en CSV; el acceso por API o MCP aún no está disponible.

Las métricas ayudan a distinguir problemas de adopción de fallos de una herramienta concreta. Conviene cruzarlas con los registros del servidor: el panel cuenta intentos que nunca llegan a él y mide la latencia desde OpenAI, no el tiempo total de la tarea. Por «primer uso correcto» entiende una invocación de una skill o una llamada correcta a una herramienta, no que la persona haya resuelto su objetivo.

Por separado, OpenAI anunció que puede volver a escanear los servidores MCP alojados a diario o bajo demanda. Las herramientas nuevas o modificadas se publican tras superar las comprobaciones sin volver a presentar el plugin; los cambios en sus metadatos o sus skills todavía requieren un nuevo ZIP.

Fuentes: [anuncio para desarrolladores](https://community.openai.com/t/plugin-analytics-for-chatgpt-and-codex-updates-to-plugin-extensions-publishing-and-review/1439375) y [documentación de Plugin Analytics](https://developers.openai.com/plugins/deploy/analytics).
