---
title: "AWS integra el aislamiento de Strands Box en AgentCore Runtime"
description: "El entorno gestionado aplica políticas a las acciones del agente y mantiene las credenciales de las herramientas fuera de la microVM."
date: 2026-12-09
source: "AWS"
source_url: "https://aws.amazon.com/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/"
category: "AWS"
tags:
  - aws
  - bedrock
  - strands-agents
  - agents
  - security
featured: false
priority: 9
placement: lead
breaking: false
draft: false
---

AWS [anunció el 1 de diciembre](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/) que AgentCore Runtime permite desplegar agentes con Strands Box desde su CLI. El 8 de diciembre publicó la arquitectura y un ejemplo de despliegue. Antes, el equipo tenía que empaquetar el entorno aislado y preparar los recursos de AWS por su cuenta.

Cada sesión tiene su propia microVM. Dentro, Strands Box comprueba acciones como el acceso a un archivo, la ejecución de un comando o una petición HTTP según las reglas escritas en Dogwood. En las rutas configuradas para las herramientas, es AgentCore Gateway quien añade las credenciales fuera de la microVM. Las decisiones de permitir o denegar se registran en CloudWatch Logs.

Lo útil para un equipo que ya aloja agentes en AWS es poder probar la misma política en local y en el entorno gestionado, sin entregar al agente los secretos de las herramientas. La política y los permisos del gateway aún se tienen que definir: desplegar en una microVM no decide, por ejemplo, qué operaciones de escritura necesita el agente.

Fuente: [AWS](https://aws.amazon.com/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/).
