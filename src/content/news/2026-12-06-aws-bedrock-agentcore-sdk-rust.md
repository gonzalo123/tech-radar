---
title: "AWS añade un SDK de Rust para alojar agentes en Bedrock AgentCore"
description: "El crate bedrock-agentcore implementa las rutas de Runtime y gestiona respuestas en streaming y credenciales de AgentCore Identity."
date: 2026-12-06
source: "AWS"
source_url: "https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html"
category: "AWS"
tags:
  - "aws"
  - "bedrock"
  - "agentcore"
  - "rust"
featured: false
priority: 80
placement: "secondary"
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-06T06:22:16.711Z
---

AWS incorporó en diciembre un SDK de Rust para Amazon Bedrock AgentCore, junto a los de Python y TypeScript. El crate `bedrock-agentcore` sirve para alojar dentro de AgentCore Runtime un agente escrito en Rust. No es el cliente de AWS que usa una aplicación externa para invocar un agente ya desplegado.

El SDK levanta el servidor que atiende las rutas `/invocations` y `/ping` de Runtime. También permite emitir respuestas en streaming, indicar que el agente sigue ocupado con trabajo en segundo plano y utilizar el hook de calentamiento. A través de AgentCore Identity, el agente puede obtener las claves de API o los tokens OAuth 2.0 que necesita para llamar a servicios externos.

Un equipo que ya tiene lógica en Rust puede probarla en el Runtime sin mantener su propio adaptador HTTP para ese protocolo ni introducir otro lenguaje solo para el despliegue. La referencia de AWS está generada a partir de la versión `0.0.1`; para una primera prueba conviene fijar versión y comprobar streaming y manejo de errores antes de plantear una migración.

[Notas de versión de AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html) · [Referencia del SDK de Rust](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-rust-sdk-reference.html)
