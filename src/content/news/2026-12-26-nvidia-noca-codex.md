---
title: "NVIDIA NOCA incorpora Codex a su entorno experimental de agentes de escritorio"
description: "La versión 0.0.2 añade un entorno Docker para Codex, herramientas de escritorio y consulta incremental de eventos."
date: 2026-12-26
source: "NVIDIA"
source_url: "https://github.com/NVIDIA/NOCA/releases/tag/v0.0.2"
category: "DevTools"
tags:
  - agents
  - codex
  - computer-use
  - docker
  - sandbox
featured: false
priority: 8
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
---

NVIDIA publicó el 23 de diciembre NOCA 0.0.2, una nueva versión de su conjunto experimental de herramientas para estudiar agentes que manejan ordenadores. Incorpora un entorno de ejecución de Codex dentro del propio repositorio, con herramientas de navegador, escritorio y terminal, persistencia de eventos y almacenamiento compartido de tareas.

NOCA separa el agente, ejecutado en un entorno aislado mediante OpenShell, del equipo objetivo sobre el que actúa. Los servicios del equipo exponen las capacidades de interacción y la CLI permite lanzar tareas, consultar las acciones registradas y revisar solicitudes de aprobación. El enrutador de la CLI mantiene las credenciales de los proveedores de modelos fuera del entorno del agente.

La versión permite recuperar los eventos de ejecución a partir del último número de secuencia recibido, tanto en las tareas del agente nativo como en las de Codex. Esto facilita construir una interfaz de seguimiento sin volver a descargar todo el historial. También incorpora ajustes de compatibilidad para distintos modelos, incluidos cambios en los esquemas de planificación y en la interpretación de coordenadas de las capturas.

Para utilizar Codex es necesario construir la imagen local que requiere esta versión en el mismo daemon Docker que utiliza NOCA. NVIDIA distribuye su código bajo Apache 2.0 y presenta la herramienta como un entorno de investigación, no como una solución de automatización empresarial ya validada.

El proyecto ofrece una referencia práctica para prototipos que necesiten separar la ejecución del agente del escritorio controlado y registrar las acciones. El aislamiento del entorno no elimina la necesidad de limitar permisos en el equipo objetivo y comprobar las políticas con tareas de prueba.

Fuentes: [notas de la versión 0.0.2](https://github.com/NVIDIA/NOCA/releases/tag/v0.0.2) y [repositorio de NOCA](https://github.com/NVIDIA/NOCA).
