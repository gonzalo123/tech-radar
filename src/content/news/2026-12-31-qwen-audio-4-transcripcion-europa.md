---
title: "Qwen-Audio-4 llega a Europa con transcripción por hablante"
description: "La API de Fráncfort devuelve texto, tiempos y hablante por frase en grabaciones de hasta cinco minutos por petición."
date: 2026-12-31
source: "Alibaba Cloud"
source_url: "https://www.alibabacloud.com/help/en/model-studio/newly-released-models"
category: "AI"
tags:
  - qwen
  - audio
  - speech-to-text
  - agents
featured: false
priority: 10
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2026-12-31T07:25:00+01:00
---

Alibaba Cloud incorporó el 30 de diciembre a Model Studio la familia Qwen-Audio-4. En Fráncfort, con ámbito de despliegue en la Unión Europea, ofrece el modelo de transcripción de grabaciones `qwen-audio-4-asr`. Admite español y cuesta 0,00003 dólares por segundo de audio, incluidos los silencios: 0,108 dólares por una hora acumulada.

La [API HTTP](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-asr-http-api) permite distinguir quién habla en cada momento. Con `diarization_enabled` a `true`, devuelve las frases con sus marcas de tiempo y un identificador de hablante. La opción está desactivada por defecto. También admite vocabulario específico para nombres propios y términos técnicos.

El [límite de cinco minutos por petición](https://www.alibabacloud.com/help/en/model-studio/non-realtime-speech-recognition-user-guide) condiciona el diseño de un buscador de vídeo. Para indexar una entrevista de una hora hacen falta al menos doce fragmentos. La aplicación debe sumar a cada marca de tiempo el inicio del fragmento y no dar por hecho que el hablante 1 de dos peticiones distintas sea la misma persona.

En Singapur y Pekín, Alibaba también presentó transcripción en directo con identificación opcional de los turnos de palabra, síntesis de voz y [Qwen-Audio-4-Live](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-live). Este último mantiene la conversación mientras la aplicación u otro modelo ejecuta una tarea en segundo plano.

En Singapur, Live [factura](https://www.alibabacloud.com/help/en/model-studio/model-pricing) la espera a la mitad de la tarifa activa. Silenciar el micrófono no basta: la tarifa reducida empieza cuando el servidor emite `session.paused`. Para reactivar la sesión por voz hay que seguir enviando audio durante la espera.
