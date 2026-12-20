---
title: "Claude Code generaliza las skills servidas por MCP"
description: "Anthropic saca de beta las skills de servidores MCP y mantiene la activación administrada para Amazon Bedrock."
date: 2026-12-20
source: "Anthropic"
source_url: "https://code.claude.com/docs/en/changelog#2-1-353"
category: "DevTools"
tags:
  - claude-code
  - mcp
  - skills
  - bedrock
featured: false
priority: 0
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-20T06:24:52.431Z
---

Anthropic declaró disponibles de forma general las skills servidas por MCP en Claude Code 2.1.353, publicada el 18 de diciembre. Un servidor puede ofrecer instrucciones reutilizables adaptadas a la cuenta o al equipo, sin exigir que cada usuario instale otro plugin para recibirlas.

En Amazon Bedrock siguen desactivadas hasta que un administrador las habilita. La integración exige conectar con el endpoint del proveedor, no con un proxy, y no está disponible en `claude -p`, GitHub Actions ni el Agent SDK. Para un equipo que ya distribuye sus procedimientos como plugin, MCP tiene sentido cuando el contenido cambia según el rol o la cuenta; un procedimiento común a todo el equipo puede seguir en el plugin.

Para las organizaciones Team y Enterprise que inician sesión con `/login`, Anthropic programa la activación por defecto para el 21 de enero de 2027, con excepciones para determinadas configuraciones de cumplimiento. Las reglas por herramienta no se aplican a las skills, así que conviene revisar por separado qué servidores pueden suministrarlas. [Disponibilidad y controles de MCP](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers).
