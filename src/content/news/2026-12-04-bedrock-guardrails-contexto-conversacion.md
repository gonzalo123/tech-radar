---
title: "Bedrock Guardrails incorpora el historial de la conversación a sus comprobaciones"
description: "En vista previa restringida, Bedrock usa el contexto de la sesión para evaluar mensajes y llamadas a herramientas antes de ejecutarlas."
date: 2026-12-04
source: "AWS"
source_url: "https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/"
category: "Security"
tags:
  - aws
  - bedrock
  - agents
  - security
featured: false
priority: 65
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-04T08:18:50+01:00
---

Amazon anunció el 29 de noviembre una vista previa restringida de Guardrails que evalúa cada turno con el contexto de la sesión, no solo con el último mensaje. La aplicación envía sus instrucciones de sistema y los turnos anteriores; Bedrock selecciona el contexto pertinente.

La API `InvokeGuardrailChecks` añade una comprobación para detectar intentos de manipulación que solo se aprecian al considerar varios turnos y otra que evalúa mensajes y llamadas a herramientas en busca de riesgos de seguridad. Si la aplicación invoca esta última antes de ejecutar una herramienta, puede bloquear la operación, pedir confirmación o registrar el aviso. La decisión corresponde a la aplicación.

La vista previa está disponible para clientes autorizados en Virginia del Norte y Oregón. Es una comprobación adicional para agentes que ejecutan acciones, no un sustituto de limitar lo que cada herramienta tiene permiso para hacer.

[Anuncio de AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/)
