---
title: "Bedrock incorpora un gateway de modelos con presupuestos y enrutamiento inteligente"
description: "AWS abre una preview restringida para centralizar el acceso y el coste de modelos propios y externos."
date: 2026-12-02
source: "AWS"
source_url: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/"
category: "AWS"
tags:
  - bedrock
  - llm-cost
  - observability
  - agents
featured: false
priority: 8
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
---

AWS anunció el 1 de diciembre Amazon Bedrock Gateway y su sistema de enrutamiento inteligente, ambos en preview para clientes seleccionados. El gateway permite administrar las peticiones a modelos de Bedrock y proveedores externos compatibles desde un servicio gestionado.

La integración con IAM o proveedores de identidad como Okta y Microsoft Entra ID permite atribuir peticiones a usuarios y aplicaciones, restringir modelos por grupo y aplicar presupuestos diarios, semanales o mensuales. También admite modelos alternativos ante indisponibilidad y registra el consumo en S3.

El enrutamiento inteligente selecciona modelos según la complejidad de cada petición y admite un modo de evaluación en paralelo sobre tráfico real antes de activarlo. AWS comunica ahorros iniciales del 40 al 50 % frente al uso sistemático del modelo más capaz de una familia; no son una garantía para otras cargas.

Para equipos que mantienen un proxy propio de modelos, estas funciones ofrecen una alternativa gestionada que conviene evaluar cuando se amplíe el acceso.
