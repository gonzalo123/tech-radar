---
title: "Claude Code amplía la configuración centralizada de Bedrock"
description: "La versión 2.1.336 amplía los ajustes que los administradores pueden distribuir e incorpora el inicio de sesión con un proveedor de identidad para un proxy de Bedrock."
date: 2026-12-05
source: "Anthropic"
source_url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.336"
category: "DevTools"
tags:
  - claude-code
  - bedrock
  - devtools
featured: false
priority: 64
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-05T07:30:32+01:00
---

Claude Code 2.1.336, publicado el 3 de diciembre, amplía lo que un equipo puede distribuir desde la consola de administración Enterprise de Anthropic. El cliente aplica ahora los hooks y la línea de estado definidos en la consola y admite configurar una URL base para Bedrock, Mantle, Google Cloud Agent Platform y Microsoft Foundry desde esa misma organización.

La versión permite además iniciar sesión mediante un proveedor de identidad en un proxy de Amazon Bedrock. Para usarlo, el administrador tiene que registrar la ruta de retorno del inicio de sesión; el miembro se conecta después desde `/login`. En `/status` puede ver el perfil de AWS elegido por la organización y cómo se relaciona su inicio de sesión con una URL base configurada localmente.

La diferencia es de administración, no de modelo ni de capacidad de Bedrock. Puede reducir la configuración manual por puesto en equipos con un proxy compartido; no cambia por sí sola el flujo de quien usa Claude Code directamente con un perfil local de AWS.

[Notas de la versión 2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336)
