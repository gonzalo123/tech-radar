---
title: "MiniCPM-o 5.5 publica pesos abiertos para agentes audiovisuales en tiempo real"
description: "OpenBMB libera bajo Apache 2.0 un modelo de 35B parámetros que combina voz, vídeo, razonamiento y llamadas a herramientas durante una conversación continua."
date: 2026-12-30
source: "OpenBMB"
source_url: "https://github.com/OpenBMB/MiniCPM-o"
category: "AI"
tags:
  - models
  - multimodal
  - agents
  - open-weights
featured: false
priority: 10
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-30T07:30:00+01:00
---

OpenBMB publicó el 29 de diciembre los pesos y el código de MiniCPM-o 5.5 bajo licencia Apache 2.0. El modelo, disponible mediante API desde el 23 de diciembre, utiliza una arquitectura de mezcla de expertos de 35.000 millones de parámetros, con unos 3.000 millones activos por token.

Su principal novedad es combinar conversación audiovisual bidireccional con razonamiento y llamadas a herramientas. Mediante multiplexación temporal, el modelo alterna bloques de percepción, generación de voz y ejecución de funciones sin obligar al usuario a esperar al final de cada operación. Puede recibir interrupciones y cambiar de objetivo mientras se procesa una tarea.

OpenBMB también presenta CPM-o Desktop y AgentBus, una arquitectura en la que la interacción de baja latencia delega tareas largas a agentes externos como Codex o Claude Code. Es una separación interesante para asistentes que necesitan responder mientras otra herramienta trabaja en segundo plano.

Los pesos están disponibles en BF16 y formatos cuantizados, como GGUF, AWQ y GPTQ. El [equipo de vLLM](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) documenta un despliegue BF16 en dos H100 de 80 GB y examina el protocolo para recibir llamadas y devolver resultados a través de una sesión persistente. OpenBMB informa asimismo de una demostración cuantizada en un iPad M4 con 7,58 GiB de memoria; no equivale a ese mismo rendimiento en cualquier dispositivo.

La ejecución simultánea no garantiza que las acciones sean correctas: la evaluación OmniLiveAct que recoge vLLM obtuvo un 42,8 % de llamadas correctas y oportunas de acuerdo con su criterio. Para un agente con herramientas de producción sigue siendo necesario limitar permisos, validar argumentos y controlar las acciones de escritura.

Fuentes: [OpenBMB](https://github.com/OpenBMB/MiniCPM-o), [pesos y documentación](https://huggingface.co/openbmb/MiniCPM-o-5_5) y [vLLM-Omni](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5).
