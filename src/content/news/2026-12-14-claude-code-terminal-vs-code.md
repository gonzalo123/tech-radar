---
title: "Claude Code puede consultar la salida del terminal de VS Code"
description: "La extensión de Anthropic añade acceso a comandos recientes, su salida y las pestañas abiertas, con reglas de permiso configurables."
date: "2026-12-14"
source: "Anthropic"
source_url: "https://claude.com/changelog/vs-code-reads-terminal-and-tabs"
category: "DevTools"
tags: ["claude-code","vscode"]
featured: false
priority: 35
placement: "lead"
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: "2026-12-14T06:24:53.112Z"
---

Anthropic anunció el 13 de diciembre que la extensión de Claude Code para VS Code puede consultar los comandos recientes del terminal integrado, su salida y los archivos abiertos en pestañas. Así, al fallar una compilación, se puede pedir al asistente que examine el error sin copiarlo al chat ni volver a ejecutar el comando.

La consulta no siempre muestra una solicitud de permiso: puede hacerse sin aviso en los modos Auto, Plan y Bypass. En Manual y Accept edits, la extensión pide autorización. Las reglas de permisos permiten exigir aprobación en cualquier modo o desactivar por separado el acceso al terminal y a las pestañas.

Anthropic excluye algunas configuraciones, entre ellas las que usan proveedores externos o tienen desactivada la telemetría. La novedad, por tanto, no está disponible en una instalación de Claude Code que use Amazon Bedrock.
