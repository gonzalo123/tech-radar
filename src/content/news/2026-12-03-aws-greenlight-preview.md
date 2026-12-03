---
title: "AWS Greenlight verifica y aplica reglas para agentes antes de ejecutar sus acciones"
description: "La preview traduce reglas de negocio a políticas verificables y aplica los controles fuera del agente."
date: 2026-12-03
source: "AWS"
source_url: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/"
category: "AI"
tags:
  - aws
  - bedrock
  - agents
featured: false
priority: 9
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-03T06:02:48.451Z
---

AWS anunció el 1 de diciembre la preview de Greenlight, un servicio que convierte reglas de negocio en políticas para las llamadas a herramientas de un agente. Utiliza razonamiento automatizado para detectar huecos y conflictos en las reglas antes de ponerlas en producción. Una vez aprobadas, las políticas se aplican fuera del modelo, antes de ejecutar cada acción.

La preview se integra con Kiro, Claude Code y Codex para preparar políticas y permite desplegarlas en Amazon Bedrock AgentCore Gateway y Strands Box. Entre las regiones de la preview están Fráncfort, Irlanda y Estocolmo.

La diferencia con una instrucción en el prompt es dónde se toma la decisión. Un agente puede proponer una acción; un control externo comprueba si está permitida. La verificación cubre las reglas que el equipo ha definido, no todas las decisiones posibles del agente ni la corrección de sus respuestas.

Fuente: [AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/).
