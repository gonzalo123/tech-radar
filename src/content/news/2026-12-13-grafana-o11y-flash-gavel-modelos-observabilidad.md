---
title: "Grafana publica modelos para investigar incidencias y evaluar agentes"
description: "O11y-1 Flash consulta datos de observabilidad; Gavel-1 puntúa si un agente cumplió lo que se le pidió."
date: "2026-12-13"
source: "Grafana Labs"
source_url: "https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/"
category: "AI"
tags: ["models","observability","MCP"]
featured: false
priority: 7
placement: "secondary"
breaking: false
draft: false
generated_by: "ChatGPT"
---

Grafana Labs anunció el 10 de diciembre dos modelos con papeles distintos. [O11y-1 Flash](https://grafana.com/blog/introducing-grafana-o11y-1-flash/) es un modelo de 27.000 millones de parámetros que, conectado al servidor MCP de Grafana, ayuda a formular consultas, construir paneles e investigar incidencias. Sus pesos están disponibles en BF16 y FP8 con licencia Apache 2.0. Ejecutarlo en infraestructura propia requiere servir el modelo, conectarlo a un agente compatible con MCP y delimitar sus permisos sobre las fuentes.

[Gavel-1](https://grafana.com/whats-new/2026-12-10-introducing-gavel-1--a-judge-for-your-ai-agents/) aborda un problema diferente: contrasta la petición con las acciones y respuestas de las herramientas para estimar si el agente falló, cumplió en parte o cumplió. La versión alojada está en vista previa privada; las variantes Flash (5.000 millones de parámetros) y Nano (2.000 millones) tienen pesos disponibles bajo Apache 2.0 y se pueden ejecutar en infraestructura propia.

Para un primer piloto separaría ambas funciones: un agente con permisos de solo lectura y un evaluador que señale sesiones dudosas para revisión. Un resultado favorable del evaluador no prueba por sí solo que el agente acertara; conviene calibrarlo con incidentes y resultados revisados por el equipo.

Fuente: [Grafana Labs](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/).
