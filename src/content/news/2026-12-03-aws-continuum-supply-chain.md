---
title: "AWS Continuum abre la preview del bloqueo de paquetes y servidores MCP maliciosos"
description: "El bloqueo se aplica antes de instalar dependencias; las imágenes de runtime tienen una preview distinta y de acceso restringido."
date: 2026-12-03
source: "AWS"
source_url: "https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-software-supply-chain-preview/"
category: "Security"
tags:
  - aws
  - mcp
  - security
  - supply-chain
featured: false
priority: 8
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-03T06:02:48.451Z
---

AWS anunció el 1 de diciembre una preview pública de Continuum para la cadena de suministro de software. La función comprueba paquetes de código abierto y servidores MCP antes de instalarlos y bloquea los que el servicio identifica como maliciosos. Está disponible en Virginia del Norte, Oregón y Fráncfort, con un precio basado en las evaluaciones de paquetes.

AWS anunció por separado una preview de acceso restringido de imágenes de ejecución para Python, Node.js, Java y Go, basadas en Amazon Linux 2027. El acceso a esas imágenes no forma parte de la preview pública del bloqueo.

La novedad respecto a la cobertura anterior de Continuum en Tech Radar es el punto de control: aquí se intenta impedir que se instale una dependencia identificada como maliciosa, en lugar de analizar vulnerabilidades en código que ya está en un repositorio.

Fuente: [AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-software-supply-chain-preview/).
