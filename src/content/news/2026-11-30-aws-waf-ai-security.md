---
title: "AWS WAF incorpora protección específica para APIs de IA y servidores MCP"
description: "AWS descubre endpoints de IA y permite inspeccionar su tráfico con Bedrock Guardrails."
date: 2026-11-30
source: "AWS"
source_url: "https://aws.amazon.com/about-aws/whats-new/2026/11/waf-ai-endpoint-discovery-protection/"
category: "Security"
tags:
  - aws
  - waf
  - bedrock
  - mcp
  - agents
featured: false
priority: 7
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
---

AWS anunció el 23 de noviembre la disponibilidad general de funciones de descubrimiento y protección de endpoints LLM, MCP y A2A situados detrás de API Gateway, Application Load Balancer y CloudFront.

API Gateway API Portal identifica interfaces a partir del tráfico y la configuración de los servicios. Esto permite localizar, por ejemplo, servidores MCP públicos que no estaban inventariados.

El nuevo grupo de reglas gestionadas de WAF verifica los protocolos MCP y A2A. Si se habilita la inspección de contenido, utiliza Bedrock Guardrails para detectar ataques contra las instrucciones de modelos, contenido perjudicial y datos sensibles en las respuestas.

La función permite centralizar parte de los controles de seguridad de aplicaciones de IA, aunque no sustituye la autorización de herramientas ni los controles del backend. La inspección tiene costes adicionales de WAF y Bedrock. Entre las regiones europeas disponibles para AI Security en el lanzamiento figuran Londres y Estocolmo.
