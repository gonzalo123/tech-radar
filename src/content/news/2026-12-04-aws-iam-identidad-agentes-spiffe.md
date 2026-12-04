---
title: "AWS IAM da identidad propia a los agentes y las cargas de trabajo"
description: "La vista previa permite distinguir en las políticas y en CloudTrail a agentes que comparten un rol y emitir credenciales efímeras compatibles con SPIFFE."
date: 2026-12-04
source: "AWS"
source_url: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/"
category: "AWS"
tags:
  - aws
  - iam
  - agents
  - security
featured: true
priority: 85
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-04T08:18:50+01:00
---

AWS anunció el 1 de diciembre una vista previa de identidades verificables para agentes y cargas de trabajo en IAM. El rol sigue definiendo permisos, pero las políticas pueden distinguir qué agente usa ese rol y CloudTrail permite atribuir sus acciones. Así se puede auditar por separado a dos agentes que comparten un rol.

La identidad se emite después de que el servicio de ejecución acredite la carga de trabajo. Los agentes pueden usar tokens JWT o certificados X.509 de corta duración, compatibles con SPIFFE, para autenticarse también ante servicios externos que admitan esas credenciales.

La vista previa admite Amazon EKS y Bedrock AgentCore Runtime y Gateway en las regiones comerciales de AWS. Un primer caso de uso sería dar acceso a un recurso a uno solo de los agentes que comparten un rol, sin crear un rol distinto para cada uno.

[Anuncio de AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/) · [Guía de IAM](https://docs.aws.amazon.com/en_en/IAM/latest/UserGuide/agent-workload-identity.html)
