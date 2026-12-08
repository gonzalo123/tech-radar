---
title: "AWS Amplify integra PostgreSQL, autenticación y hosting en Gen 3"
description: "La nueva generación reúne frontend y backend gestionado con entornos de prueba independientes."
date: 2026-12-08
source: "AWS"
source_url: "https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/"
category: "AWS"
tags:
  - amplify
  - postgresql
  - agents
featured: false
priority: 8
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-08T06:33:49+01:00
---

AWS renovó Amplify el 30 de noviembre para ofrecer alojamiento web, PostgreSQL gestionado, autenticación y una API de datos generada automáticamente bajo una misma suscripción. Recuperamos este anuncio de re:Invent por su impacto en la arquitectura de aplicaciones web.

El servicio coordina los despliegues del frontend y del backend, ejecuta las migraciones antes de activar la nueva versión y separa los datos de los entornos de prueba y producción. Admite despliegues desde Git o mediante CLI, así como renderizado en servidor con Astro, Next.js y SvelteKit.

Está disponible en nueve regiones, incluidas Irlanda, Londres y Estocolmo. Las aplicaciones existentes pueden seguir utilizando sus backends actuales. El plan básico gratuito admite hasta 25 aplicaciones y dos backends.

La [documentación de diferencias](https://docs.aws.amazon.com/amplify/latest/userguide/amplify-gen3-vs-amplify-hosting.html) advierte de que trasladar un backend Gen 1 o Gen 2 requiere crear otro con migraciones SQL y que los usuarios deben restablecer sus contraseñas.
