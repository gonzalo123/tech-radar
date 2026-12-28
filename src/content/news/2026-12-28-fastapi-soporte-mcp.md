---
title: "FastAPI 0.169 integra servidores MCP mediante FastMCP"
description: "La nueva integración permite publicar herramientas desde una aplicación FastAPI; las dependencias de autenticación de REST no se heredan automáticamente."
date: 2026-12-28
source: "FastAPI"
source_url: "https://fastapi.tiangolo.com/tutorial/mcp/"
category: "Python"
tags:
  - fastapi
  - python
  - mcp
  - agents
featured: false
priority: 10
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-28T06:24:40.681Z
---

FastAPI incorporó el 27 de diciembre soporte integrado para el Model Context Protocol (MCP) en la [versión 0.169.0](https://fastapi.tiangolo.com/release-notes/#01690-2026-12-27). La opción de instalación `fastapi[standard,mcp]` incluye FastMCP, y el método `app.mcp()` permite montar un servidor MCP sobre la propia aplicación.

El servidor utiliza Streamable HTTP en `/mcp` por defecto. Los desarrolladores registran explícitamente las funciones que quieren ofrecer a los agentes mediante `@mcp.tool`. Una función sencilla puede servir simultáneamente como herramienta MCP y como endpoint REST. No convierte automáticamente todas las rutas existentes en herramientas.

Hay una precaución importante antes de utilizarlo en producción: las dependencias de FastAPI, incluidas las globales de autenticación, no se aplican por sí solas a las herramientas MCP. La documentación indica que el servidor debe protegerse mediante un proveedor de autenticación de FastMCP, configurado con `app.mcp(auth=...)`, y que la inyección de dependencias de las herramientas debe contemplar también el mecanismo propio de FastMCP.

La integración reduce el código necesario para exponer operaciones de un backend Python a agentes, pero no elimina la necesidad de delimitar permisos y verificar el acceso a cada herramienta. En aplicaciones existentes resulta razonable comenzar con funciones de lectura bien acotadas.
