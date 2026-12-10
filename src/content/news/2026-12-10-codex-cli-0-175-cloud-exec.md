---
title: "Codex CLI permite automatizar tareas Cloud desde scripts"
description: "La versión 0.175.0 incorpora ejecución remota no interactiva y elimina los antiguos comandos cloud y apply."
date: 2026-12-10
source: "OpenAI"
source_url: "https://github.com/openai/codex/releases/tag/rust-v0.175.0"
category: "DevTools"
tags:
  - codex
  - agents
featured: false
priority: 7
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-10T06:26:22+01:00
---

OpenAI publicó Codex CLI 0.175.0 el 9 de diciembre. La versión añade `codex exec --cloud` para lanzar tareas remotas desde scripts, reanudar conversaciones Cloud y recibir resultados en JSON.

A diferencia de la integración interactiva publicada en la versión anterior, esta interfaz permite incorporar la ejecución remota a automatizaciones. Los antiguos comandos `codex cloud` y `codex apply` desaparecen, por lo que los scripts existentes deben revisarse.

La actualización también permite declarar hooks en los plugins mediante `plugin.json`, sujetos al mecanismo de aprobación existente. El comando `/diff` abarca ahora todo el árbol de trabajo.
