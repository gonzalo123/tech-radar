---
title: "Bedrock AgentCore integra controles de seguridad de terceros en sus políticas"
description: "AgentCore Gateway puede comprobar peticiones con proveedores externos y aplicar decisiones de política sin integrar cada servicio en el código del agente."
date: 2026-12-25
source: "AWS"
source_url: "https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/"
category: "AWS"
tags:
  - aws
  - bedrock
  - agentcore
  - agents
  - security
featured: false
priority: 7
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
---

AWS habilitó el 1 de diciembre los guardrails de terceros en AgentCore Policy, en disponibilidad general, y el 23 de diciembre publicó una guía técnica de integración. La novedad, que recuperamos en esta edición, permite aplicar comprobaciones de proveedores de seguridad a mensajes, respuestas y llamadas a herramientas de los agentes.

Los primeros proveedores compatibles son Check Point Lakera Guard, Netskope AI Guardrails, Rubrik Agent Cloud, SentinelOne Prompt Security y Zscaler AI Guard. CrowdStrike está anunciado, pero no figura entre los disponibles en el lanzamiento. Los clientes aportan su licencia y sus credenciales, que se gestionan mediante AgentCore Identity.

Cuando una petición atraviesa AgentCore Gateway y coincide con una política, se envía al proveedor la parte configurada de su contenido. El resultado del detector se evalúa con las reglas Cedar junto con otros controles, incluidos los guardrails de Bedrock. Si el proveedor no responde o devuelve un error, la petición se deniega. Las decisiones y la latencia se registran en CloudWatch.

Esto permite centralizar controles para varios agentes sin repetir la integración en cada uno. La protección se limita al tráfico que pasa por el gateway y está sujeto a las políticas definidas. También implica valorar qué datos se envían a proveedores externos y qué latencia añaden. Está disponible en las regiones con AgentCore Policy, salvo AWS GovCloud.

Fuentes: [anuncio de AWS del 1 de diciembre](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/) y [guía de implementación del 23 de diciembre](https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/).
