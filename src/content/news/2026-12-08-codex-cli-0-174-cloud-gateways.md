---
title: "Codex CLI permite iniciar sesiones Cloud y configurar gateways desde el terminal"
description: "La versión 0.174.0 reúne tareas locales y remotas y facilita el acceso a proveedores compatibles."
date: 2026-12-08
source: "OpenAI"
source_url: "https://github.com/openai/codex/releases/tag/rust-v0.174.0"
category: "DevTools"
tags:
  - codex
  - agents
  - cli
featured: false
priority: 6
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-08T06:33:49+01:00
---

OpenAI publicó Codex CLI 0.174.0 el 4 de diciembre. La versión permite iniciar conversaciones remotas con `codex --cloud` y recuperarlas con `codex resume --cloud`, seleccionando el entorno de ejecución para cada proyecto.

El centro de control de agentes reúne tareas locales y remotas y permite acoplar su listado junto a la conversación mediante una opción de configuración. También incorpora un asistente de acceso a Google Cloud Vertex AI y a gateways personalizados; los compatibles pueden suministrar su catálogo mediante `/models`.

La actualización corrige además la recuperación de conversaciones tras desconexiones y el mantenimiento de restricciones de solo lectura al reanudar sesiones.
