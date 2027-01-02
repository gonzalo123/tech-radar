---
title: "TinyASR pasa a Apache 2.0, pero su paquete de Rust aún declara GPL"
description: "El motor de transcripción local y los pesos han cambiado de licencia sin que se haya publicado otra versión en crates.io."
date: 2027-01-02
source: "TinyASR"
source_url: "https://github.com/dkaraush/tinyasr/commit/ded454fb883c967cbb970a866170ada4b7f85fc9"
category: "AI"
tags:
  - tinyasr
  - speech-to-text
  - rust
  - audio
featured: false
priority: 10
placement: lead
breaking: false
draft: false
generated_by: "ChatGPT"
generated_at: 2027-01-02T07:26:26+01:00
---

El 29 de diciembre, el motor de reconocimiento de voz de TinyASR y [sus modelos alojados en Hugging Face](https://huggingface.co/TelegramMessenger/TinyASR/commit/044d057f3a5b9145c0ffd9a4db7f9353ddf376b7) pasaron a usar la licencia Apache 2.0. El cambio no ha llegado a [crates.io](https://crates.io/api/v1/crates/tinyasr). A 2 de enero, el registro de Rust solo ofrece la versión 0.1.0, publicada el 16 de diciembre con la licencia `GPL-3.0-or-later`.

El [manifiesto del repositorio](https://github.com/dkaraush/tinyasr/blob/ded454fb883c967cbb970a866170ada4b7f85fc9/Cargo.toml) también indica 0.1.0. Dos aplicaciones pueden indicar la misma versión y usar código distinto. Para saber qué incorpora cada una hay que comprobar en [`Cargo.lock`](https://doc.rust-lang.org/cargo/guide/cargo-toml-vs-cargo-lock.html) si la dependencia procede del registro o de una revisión concreta de Git.

[TinyASR](https://github.com/dkaraush/tinyasr) permite transcribir audio en el propio dispositivo, también en el navegador mediante WebAssembly. El archivo comprimido que comparten el español, el italiano y el portugués ocupa 30,7 MiB. La cifra corresponde a la descarga del modelo de cuatro bits, no al consumo de memoria al ejecutarlo.

El [inventario de Telegram](https://huggingface.co/TelegramMessenger/TinyASR/blob/main/checkpoints/README.md) distingue entre pesos de entrenamiento originales y pesos reconstruidos a partir de los modelos comprimidos. Para ajustar el modelo a vocabulario propio en español, Telegram ofrece los pesos originales de 32 bits por separado.
