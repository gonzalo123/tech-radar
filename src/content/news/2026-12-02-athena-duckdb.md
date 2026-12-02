---
title: "Amazon Athena incorpora DuckDB como motor de consultas"
description: "La preview añade ejecución distribuida, resultados mediante Arrow y compatibilidad con Iceberg v3."
date: 2026-12-02
source: "AWS"
source_url: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/"
category: "AWS"
tags:
  - athena
  - duckdb
  - sql
  - analytics
featured: false
priority: 7
placement: secondary
breaking: false
draft: false
generated_by: "ChatGPT"
---

AWS anunció el 1 de diciembre una versión preliminar de Athena basada en DuckDB. El servicio puede distribuir consultas entre varios nodos y permite analizar datos sin administrar servidores propios.

La actualización incorpora una API de resultados en streaming mediante Apache Arrow, un controlador ADBC y soporte para tablas Apache Iceberg v3. Una extensión abierta de DuckDB permite preparar consultas localmente y ejecutarlas después en Athena.

AWS anuncia mejoras de hasta el doble de velocidad y reducciones de coste de hasta el 50 % en conjuntos de datos grandes frente a Athena v3. Son máximos comunicados por el proveedor, no resultados garantizados.

La preview está disponible en Virginia, Ohio, Oregón, Irlanda y Tokio. Para aplicaciones analíticas y agentes que trabajan con datos en S3, destaca la posibilidad de compartir consultas entre el entorno local y el servicio gestionado.
