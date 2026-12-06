---
title: "Anthropic y OpenAI adelantan su migración a la criptografía poscuántica"
description: "Tras detectar debilidades no divulgadas, ambas compañías apuntan al primer semestre de 2027. Los estándares poscuánticos de NIST no están afectados según el comunicado."
date: 2026-12-06
source: "Anthropic y OpenAI"
source_url: "https://openai.com/index/joint-statement-recent-advances-cryptography/"
category: "Security"
tags:
  - "anthropic"
  - "openai"
  - "criptografia"
  - "pqc"
featured: true
priority: 90
placement: "lead"
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-06T06:22:16.711Z
---

Anthropic y OpenAI comunicaron el 5 de diciembre que sus equipos habían detectado por separado debilidades matemáticas en algunos sistemas criptográficos durante pruebas con modelos aún no publicados. Las compañías dicen que los estándares poscuánticos de NIST no están afectados y que no hay una amenaza inmediata para el público.

Los dos laboratorios informaron a las autoridades estadounidenses y no han divulgado qué sistemas concretos están afectados ni el método de descubrimiento. El comunicado no permite concluir que un algoritmo específico o el TLS de un proveedor esté comprometido. Sí incluye un cambio concreto: ambas compañías adelantan su propia migración al primer semestre de 2027 y prevén terminar antes con los sistemas críticos.

Para un equipo de plataforma, la medida útil ahora es inventariar dónde depende de criptografía de clave pública: terminación TLS, certificados internos, firmas de software y bibliotecas de terceros. Eso permite pedir a los proveedores un calendario de compatibilidad y priorizar pruebas de interoperabilidad sin sustituir algoritmos a ciegas.

[Comunicado de OpenAI](https://openai.com/index/joint-statement-recent-advances-cryptography/) · [Comunicado de Anthropic](https://www.anthropic.com/news/joint-statement-cryptography) · [Guía de migración de NIST](https://pages.nist.gov/nccoe-migration-post-quantum-cryptography/)
