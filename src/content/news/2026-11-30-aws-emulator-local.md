---
title: "AWS publica un emulador local desarrollado por agentes autónomos"
description: "Permite probar llamadas a servicios AWS desde equipos locales y CI sin desplegar recursos en la nube."
date: 2026-11-30
source: "AWS"
source_url: "https://aws.amazon.com/blogs/aws/test-your-applications-against-aws-locally-with-aws-emulator/"
category: "AWS"
tags:
  - testing
  - agents
  - docker
  - rust
featured: false
priority: 8
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
---

AWS lanzó el 11 de noviembre AWS Emulator, un entorno local para probar aplicaciones que utilizan sus SDK y CLI sin necesitar una cuenta AWS. Recuperamos el anuncio por su impacto en los ciclos de desarrollo y pruebas automatizadas.

El emulador está implementado en Rust, se distribuye para Linux y puede ejecutarse mediante Docker en macOS y Windows. Las aplicaciones pueden dirigir sus llamadas al endpoint local sin cambiar su lógica. El proyecto no tiene coste de servicio y su código se distribuye bajo CC0.

Amazon explica en su [artículo sobre el desarrollo del emulador](https://www.aboutamazon.com/news/aws/how-autonomous-ai-agents-built-aws-emulator) que los agentes escriben pruebas contrastadas con AWS real, detectan divergencias y corrigen la implementación mediante controles automatizados antes de integrar los cambios.

La cobertura varía según la operación: las no implementadas devuelven HTTP 501. Tampoco reproduce completamente la evaluación de políticas IAM ni las interacciones entre cuentas o regiones. Es una opción para pruebas funcionales locales, no un sustituto de las validaciones de integración y seguridad en AWS.
