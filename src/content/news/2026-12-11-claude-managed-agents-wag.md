---
title: "Claude Managed Agents incorpora identidad propia para acceder a servidores MCP"
description: "Anthropic permite obtener tokens OAuth por agente sin almacenar secretos de acceso a la herramienta."
date: 2026-12-11
source: "Anthropic"
source_url: "https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants"
category: "AI"
tags:
  - agents
  - mcp
  - oauth
  - security
featured: false
priority: 8
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-11T06:34:15+01:00
---

Anthropic incorporó el 8 de diciembre los Workload Authorization Grants (WAG) a Claude Managed Agents en la API de Claude, en beta previa solicitud. La función permite que un agente acceda a un servidor MCP protegido por OAuth con su propia identidad, sin que el desarrollador tenga que guardar un secreto de acceso a ese servidor.

Anthropic firma un JWT de corta duración que identifica al agente y a su organización, y lo intercambia por un token de acceso ante el servidor de autorización de la herramienta. El servidor MCP debe admitir WAG, basado en un borrador de especificación del IETF. Los permisos efectivos los determina el servidor de autorización.

La función está pensada para procesos autónomos, como la clasificación de incidencias, y no sustituye los tokens delegados cuando se actúa en nombre de un usuario. La documentación indica que no es elegible para retención cero de datos. No debe confundirse con la autenticación de la aplicación ante la API de Claude.
