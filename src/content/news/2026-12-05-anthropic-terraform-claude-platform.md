---
title: "Anthropic lanza un proveedor de Terraform para Claude Platform"
description: "La beta permite gestionar espacios de trabajo, identidades y recursos de Claude Managed Agents como código."
date: 2026-12-05
source: "Anthropic"
source_url: "https://claude.com/changelog/manage-claude-platform-with-terraform"
category: "DevTools"
tags:
  - anthropic
  - terraform
  - agents
featured: false
priority: 75
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-05T07:30:32+01:00
---

Anthropic publicó el 3 de diciembre el proveedor oficial `anthropics/anthropic` para Terraform, en beta. Permite revisar en un plan de Terraform cambios de Claude Platform que afectan tanto a la organización como a los agentes gestionados.

El proveedor cubre espacios de trabajo, cuentas de servicio y reglas de federación de identidades. Para Claude Managed Agents también puede gestionar agentes, entornos, bóvedas y skills. Al usar la API de Claude, el proveedor comprueba que las credenciales corresponden a la organización configurada antes de planificar o aplicar cambios. La autenticación y los recursos disponibles dependen de la plataforma, por lo que este anuncio no implica que la misma configuración sirva para una conexión ordinaria a Bedrock.

Para un equipo que ya revisa su infraestructura en Git, la novedad es poder incluir en esa misma revisión la configuración de los agentes y las identidades con que operan. Las definiciones de los recursos y sus parámetros pueden cambiar durante la beta.

[Anuncio de Anthropic](https://claude.com/changelog/manage-claude-platform-with-terraform) · [Documentación del proveedor](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/behavior)
