# Coverage audit

This file records the weekly coverage audit required by `CONTRIBUTING.md`.

Keep entries concise. The purpose is to preserve important misses, deliberate rejections and process improvements, not to create a second newspaper.

---

## 2026-09-22

### Miss identified

**Jev / TypeSafe AI** was not detected when it launched on 2026-09-15. Its significance became clearer after Vercel reported unusually rapid adoption through AI Gateway.

### Action taken

- Published the Jev story as a recovered lead story.
- Added an explicit emerging-model discovery pass.
- Added a seven-day second-chance review.
- Added a persistent candidate backlog for promising but not-yet-publishable stories.
- Added a temporary watchlist for newly discovered vendors, models and tools.
- Added this weekly coverage audit as a recurring editorial safety net.

### Editorial lesson

Discovery must not depend only on known vendors. Cross-vendor adoption signals and retrospective coverage checks are necessary to detect important new entrants.

---

## 2026-10-01

### Coverage reviewed

Compared the previous seven days against major AI, agent, developer-tool and production-AI developments from primary sources and broad cross-vendor discovery.

### Result

No material uncovered gap remained after today's edition. Gemini 4 Argon was published as the current lead story. Recent major developments already covered include OpenAI Dots, GPT-6.1 Sol, Claude Sonnet 5.5, Grok 4.7 on Bedrock, Strands Harness, Claude Marketplace, OpenAI agent-stack changes and NVIDIA Open Agent Safety Platform.

### Conscious rejections

- **Meta Enterprise Platform**: strategically notable, but the announcement currently contains too little concrete technical or product detail to justify a standalone Tech Radar story.
- **ThinkingCap-Qwen3.8-27B**: rechecked; still lacks independent evaluation or meaningful ecosystem adoption, so it remains in the candidate backlog.
- **TypeSafe AI / Jev**: watchlist checked; no stronger signal than the already-covered goose 1.52 integration.

### Editorial lesson

The second-chance and coverage-audit passes are currently catching the main cross-vendor stories; no process change is required this week.

---

## 2026-10-08

### Cobertura revisada

Se compararon los anuncios de la última semana con las noticias existentes. Se identificaron huecos sobre la marca de agua textGrain de OpenAI (5 de octubre), la beta abierta de Cloudflare Artifacts (1 de octubre) y los anuncios del 7 de octubre: Claude Haiku 5.5, Microsoft Execution Containers y la nueva detección contextual de secretos de GitHub.

### Resultado y limitación

Las fuentes originales se verificaron y se prepararon los artículos, pero las llamadas de creación mediante GitHub Contents API devolvieron el bloqueo: "This tool call was blocked by OpenAI's safety checks. Please double check what you are sending." Ninguno de los artículos pudo confirmarse en main. No se atribuye el fallo a GitHub ni al build.

### Criterio editorial

Se priorizaron cambios con disponibilidad y consecuencias prácticas. Se descartaron anuncios de hardware, noticias financieras y tutoriales sin nuevas capacidades.

---

## 2026-11-18

### Cobertura revisada

Se contrastaron las novedades del 11 al 17 de noviembre en fuentes oficiales de OpenAI, Anthropic, AWS y GitHub, con una búsqueda transversal de modelos emergentes y revisión de las ediciones recientes. Se revisaron los candidatos antiguos ThinkingCap y Jev Router: sus ventanas de seguimiento terminaron en octubre sin nuevas pruebas suficientes en esta revisión. Las entradas temporales de la watchlist también habían caducado; no se identificó una nueva entidad con señales suficientes para añadirla.

### Resultado

Se recuperó la capacidad de búsqueda tabular de Amazon Bedrock Managed Knowledge Base, descrita por AWS el 16 de noviembre y no cubierta en las ediciones recientes. Se publicó el 18 de noviembre. Las noticias sobre Qwen4-Max, Claude Managed Agents, SGLang y Gemini Decision 1 ya estaban cubiertas.

### Descartes

- OpenAI y NATO (17 de noviembre): colaboración significativa para defensa cibernética, pero sin nueva API o capacidad técnica general para desarrolladores detallada en el anuncio.
- Tutoriales y casos de cliente de AWS sobre AgentCore, migración de mainframes y guardrails: útiles como referencias, pero sin un lanzamiento adicional suficientemente diferenciado.
- Modelos emergentes encontrados en el rastreo transversal: sin evidencia nueva de adopción o rendimiento que justifique publicar solo por su aparición.

### Lección editorial

Revisar novedades de servicios AWS publicadas entre ediciones permite detectar capacidades concretas que no aparecen en los anuncios de modelos. Mantener la distinción entre nuevas funciones y tutoriales evita inflar la edición.

---

## 2026-11-25

### Cobertura revisada

Se comparó la cobertura del 18 al 24 de noviembre con búsquedas transversales de modelos y fuentes oficiales de IA y herramientas. GPT-6.2 Astra y Sol, GLM-5.4, Inkling 2 Mini, Hy4 y Strands Decider v2 ya estaban cubiertos. Recursive Flint también tenía cobertura anterior. No hay candidatos ni entradas temporales de seguimiento vigentes.

### Resultado

Se publicaron Bonsai 2.5 27B y la ampliación de CloudFormation, anunciados el 24 de noviembre. La ficha de pesos de Bonsai confirma la disponibilidad, pero sus resultados de calidad siguen siendo evaluaciones del fabricante.

### Descartes y limitaciones

- Daybreak Red en bedrock-runtime: acceso restringido a clientes elegibles de GovCloud estadounidense.
- OpenSearch Serverless en Ciudad del Cabo: ampliación regional.
- Cambios de notificaciones de GitHub: mejora operativa menor.
- La búsqueda retrospectiva no es exhaustiva; no se identificó otro hueco suficientemente verificado.

### Lección editorial

Mantener la búsqueda transversal de modelos comprimidos y contrastar los anuncios con las fichas de pesos descargables, distinguiendo tamaño de pesos de memoria total de ejecución.

---

## 2026-12-03

### Cobertura revisada

Se contrastaron las novedades del 26 de noviembre al 2 de diciembre con el inventario de noticias, el resumen de re:Invent, los anuncios de Google y Mistral, el changelog de Kiro y el catálogo de OpenRouter. Se revisó el historial de AWS y las noticias del repositorio como comprobación retrospectiva de infraestructura y herramientas para agentes. S3 Files, Amazon Ergo, el enrutamiento de Bedrock Gateway, Athena con DuckDB y el lanzamiento de GLM-5.4 ya tenían ficha. No quedaban candidatos ni entradas de seguimiento vigentes al iniciar la revisión.

### Resultado

Se incorporaron Gemini 4 Live y Live Translate, AWS Greenlight, AWS Continuum para la cadena de suministro, Clipstral y Kiro Crew compartido. La función de cadena de suministro de Continuum es distinta de la de análisis de código cubierta en octubre. Gemini queda como noticia principal por la disponibilidad anunciada para desarrolladores.

### Descartes y límites

- La ficha de GLM-5.4 en OpenRouter no basta por sí sola para justificar otra noticia sobre el modelo.
- Los anuncios de NVIDIA que aún no constituyen una disponibilidad comprobada no se trataron como lanzamientos. Project C2 queda fuera de esta edición: acceso restringido y sin priorizarlo frente a las cinco incorporaciones.
- La revisión retrospectiva fue selectiva; no pretende ser una comprobación exhaustiva de todos los lanzamientos del año.

### Lección editorial

Una selección preliminar no equivale a cerrar una edición. Conviene verificar y publicar las piezas de mayor impacto antes de ampliar la búsqueda, y distinguir una edición vacía tras una revisión completa de una que quedó a medias.

---

## 2026-12-10

### Cobertura revisada

Se contrastaron los anuncios del 3 al 9 de diciembre con el contenido de `src/content/news/`, las notas oficiales de Anthropic, Meta y Cohere, y una búsqueda transversal de modelos y herramientas. MiniMax M4, Qwen4-35B-A3B, Strands Box, Chronos-3 y Amplify Gen 3 con PostgreSQL ya tenían noticia. La edición del día 10 cubrió Gemini Enterprise/Minis, Codex CLI 0.175 y DR Tulu 2. Las entradas anteriores de candidatos y seguimiento están caducadas.

### Hallazgo y decisión editorial

- **Prioridad para la próxima edición:** [autorización de agentes de Anthropic](https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants). El 8 de diciembre llegó en beta previa solicitud para Claude Managed Agents en la API de Claude; el 9 se anunció también para la modalidad self-hosted. Permite al agente llamar con identidad propia a un servidor MCP protegido por OAuth. Es distinto de la federación OIDC para entrar en la API de Claude, del proveedor Terraform ya cubierto y de la identidad SPIFFE de AWS. No se verificó equivalencia en Bedrock ni compatibilidad con Swarm.
- **Segunda revisión:** [Muse Ember 1.1](https://research.meta.ai/blog/muse-ember-1-1) y [Cohere Transcribe 2 / Nano](https://docs.cohere.com/v2/changelog/transcribe-2) aún no tienen ficha. El primero se revisará por disponibilidad y coste, no solo por puntuaciones; los segundos, por su despliegue local con pesos abiertos. No se reabre la edición del 10 para incorporarlos.
- [Freehand](https://github.com/microsoft/FreeHand/releases/tag/v0.1.0) es una preview experimental del 3 de diciembre: esperar una distribución estable o una prueba reproducible antes de recomendarla. [ReviewBench-M](https://arxiv.org/html/2612.07307v1) aporta un buen contraste entre pruebas verdes y cobertura de la intención de una revisión, pero es un preprint con jueces automatizados, no una tasa de fallos de producción. [A2UI 1.0](https://developers.googleblog.com/en/a2ui-10-build-delightful-fast-reliable-agentic-experiences/) no es un anuncio de esta ventana.

### Lección editorial

Añadir a la revisión semanal una comprobación explícita de cambios en identidad y autorización de agentes. Separar quién autentica la llamada a la API de quién se autentica ante la herramienta, y comprobar en qué producto y modalidad está disponible. Este rastreo selectivo no pretende ser exhaustivo.

---

## 2026-12-25

### Cobertura revisada

Se contrastaron las ediciones del 18 al 24 de diciembre con rastreadores transversales de lanzamientos y fuentes originales de Tencent, Z.ai, OpenAI, NVIDIA y AWS. GPT-Live 1.2, Gemini Helium, Muse Glimmer 1.5, Prime Intellect 4, Claude Opus/Sonnet 5.6 en AWS, Kimi K3.2 Flash, Dory 2.0 y Voxtral 3.1 ya tenían cobertura. El inventario completo de main (276 artículos antes del rescate) se verificó sin truncamiento. La retrospectiva de infraestructura se centró en AgentCore Policy: la integración nativa con Bedrock Guardrails de junio precede al soporte de terceros de diciembre.

### Resultado

- Publicado Tencent Hy4.1 Flash, anunciado el 24 de diciembre: pesos y variante INT4, distintos del Hy4 de noviembre.
- Recuperada la disponibilidad general de guardrails de terceros en AgentCore Policy del 1 de diciembre, con guía técnica del 23. No estaba cubierta por las noticias sobre Greenlight, Guardrails con contexto, IAM SPIFFE, Strands Box o el gateway de modelos.

### Candidatas para la siguiente edición

El rescate está limitado a dos artículos. Estas novedades quedan pendientes de selección editorial, no se descartan por antigüedad:

- [GLM-5.4](https://huggingface.co/zai-org/GLM-5.4): los pesos llegaron el 23 de diciembre, después del lanzamiento de noviembre ya cubierto. Contrastar licencia específica y disponibilidad de la variante BF16.
- [NVIDIA NOCA v0.0.2](https://github.com/NVIDIA/NOCA/releases): el 23 de diciembre añadió integración con Codex y captura incremental de eventos, entre otros cambios. Comprobar requisitos, madurez y aislamiento antes de recomendar su uso.
- [Generación de sonido en ChatGPT y Codex](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex): nueva capacidad para proyectos creativos; no disponible en la API. Evaluar por su impacto en flujos de desarrollo multimedia.
- [GPT-6.2 Cyber](https://openai.com/index/introducing-gpt-6-2-cyber/): anuncio del 21 de diciembre, distinto del GPT-6 Cyber cubierto en noviembre; acceso restringido a clientes seleccionados. Evaluar la novedad de disponibilidad en Bedrock y los controles, sin presentarlo como un servicio general.

### Lección editorial

Verificar individualmente los cambios de disponibilidad (pesos, GA, integración real) aunque el producto ya tenga ficha. El nuevo procedimiento de inventario funcionó, pero la edición principal volvió a terminar antes de escribir; el rescate completó las dos piezas prioritarias. Revisar las candidatas anteriores en la próxima edición. La retrospectiva es selectiva, no un inventario exhaustivo de lanzamientos del año.

---

## 2027-01-02

### Cobertura del 26 de diciembre al 1 de enero

Se revisaron las 13 noticias de esos siete días y el inventario completo de `main` (291 artículos antes de esta edición). Se contrastaron los catálogos de OpenRouter y Hugging Face, los anuncios de los laboratorios y las publicaciones de los proyectos. De las candidatas del 25 de diciembre ya se cubrieron GLM-5.4, NVIDIA NOCA y la generación de sonido en Codex. [GPT-6.2 Cyber en Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-cyber-6-2-amazon-bedrock/) sigue limitado a clientes autorizados. Se aplaza hasta que cambien las condiciones de acceso.

### Dos omisiones recuperadas

- [TinyASR](../src/content/news/2027-01-02-tinyasr-apache-licencia-crates.md): el cambio a Apache 2.0 del 29 de diciembre no se refleja en la única versión de crates.io. El manifiesto de Git conserva el mismo número que el paquete publicado.
- [Grok 5](../src/content/news/2027-01-02-grok-5-beta-api-contexto.md): se pudo consultar el anuncio del 31 de diciembre y contrastarlo con la guía de la API. Se distingue el contexto disponible en beta del anunciado para después y se calcula el efecto del cambio de tarifa.

### Próximas candidatas

- [vLLM-Router 0.2.0](https://github.com/vllm-project/router/releases/tag/v0.2.0), del 31 de diciembre: la planificación opcional puede conservar el servidor que genera la respuesta y volver a elegir el que procesa la entrada en cada turno. No es el modelo MOBIUS-1 de Semantic Router. Las [mediciones del día 28](https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling) corresponden a una compilación experimental, no al paquete publicado.
- [Qwen-Image-3.5](https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5): la salida RGBA nativa permite obtener transparencias sin recortar el fondo. Priorizar la disponibilidad en la API frente a las demostraciones del fabricante.

### Retrospectiva de doce meses y cambio de método

La revisión de observabilidad de agentes detectó una diferencia sin cubrir en las fichas de Runtime V2, Evaluations y CloudWatch Omni. El [anuncio de AgentCore del 23 de julio](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-bedrock-agentcore-unified-observability-single-log-group/) citaba ADOT 0.17.1 para reunir trazas y registros por agente. La [guía operativa](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-configure.html) exige 0.18.0 o posterior: las versiones anteriores ignoran el destino y siguen enviando los segmentos a `aws/spans`. Queda como candidata de cobertura recuperada.

En adelante, contrastar cada anuncio con el paquete instalable y la documentación de la versión disponible. Una versión en Git, una compilación experimental y un paquete distribuido pueden describir comportamientos distintos.
