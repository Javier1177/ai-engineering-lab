# Roadmap — de cero a AI Engineering (para frontend)

Guía de estudio en orden. Parte de cero: no se asume ningún conocimiento previo de IA, solo una base de frontend. Cada fase empieza con las **palabras nuevas** que vas a necesitar, para que nunca leas un término que aún no te hayamos explicado.

**Cómo usarla**

- Sigue el orden: cada paso se apoya en los anteriores.
- Marca `[x]` cuando cumplas el "Hecho cuando" del paso, no cuando termines el curso. Si no puedes explicarlo con tus palabras o hacerlo sin copiar, todavía no está hecho.
- Los pasos con carpeta ("Módulo 0X") son código que escribes tú. Claude te guía con preguntas y revisa tu código (ver `CLAUDE.md`).
- Los nombres de cursos vienen de un path generado con Gemini y **no están verificados**. Si un título no existe, busca el equivalente en el catálogo de la plataforma. Los marcados con _(sin verificar)_ son los que más dudas dan.
- Cada llamada a un LLM gasta cuota. En cualquier bucle que escribas, pon siempre un tope de iteraciones.

---

## Fase 0 — Fundamentos de IA (sin código)

**Palabras nuevas**

- **LLM** (Large Language Model): programa entrenado con enormes cantidades de texto que, dado un texto, predice cómo continuarlo. ChatGPT, Claude y Gemini son productos construidos sobre LLMs.
- **Prompt**: el texto que le envías al modelo.
- **System prompt**: instrucciones de fondo (rol, reglas, tono) que van aparte del mensaje del usuario y que el modelo trata como prioritarias.
- **Token**: trozo de texto con el que trabaja el modelo (aprox. ¾ de palabra en inglés; en español suele ser algo más). Se cobra y se limita por tokens.
- **Ventana de contexto**: máximo de tokens que el modelo puede considerar de una vez (lo que le envías más lo que responde). Si te pasas, hay que recortar o resumir.
- **Temperatura**: ajuste de aleatoriedad. Baja: respuestas más predecibles. Alta: más variadas.
- **Sin memoria (stateless)**: el modelo no recuerda nada entre llamadas. Un chat "con memoria" es tu código reenviando todo el historial cada vez, como un endpoint REST sin sesión.
- **Alucinación**: respuesta que suena convincente pero es falsa o inventada.
- **API key / token de autenticación / gateway**: la credencial para llamar al modelo. Un gateway (o proxy) es un servidor intermedio que reenvía tus llamadas al modelo.
- **Ojo:** "token" significa dos cosas distintas. Una es la pieza de texto del LLM y la otra es la credencial de autenticación.

### Paso 1 · Modelo mental de un LLM

- [ ] **Qué aprendes:** qué es y qué no es un LLM, tokens, contexto, system prompt, temperatura y por qué no recuerda entre llamadas.
- **Haz:** nada de código. Lee o ve el recurso y escribe tú, en tus notas, una explicación de 5 líneas de cada concepto, sin copiar.
- **Recursos:** Claude 101 (Claude Academy) _(sin verificar)_ o la guía introductoria de la documentación de Anthropic.
- **Hecho cuando:** puedes explicar sin mirar por qué un chat "recuerda" la conversación y qué pasa cuando se llena la ventana de contexto.
- **Opcional, para entender cómo funciona por dentro (sin matemáticas):** la charla "Intro to Large Language Models" de Andrej Karpathy y la serie de 3Blue1Brown sobre redes neuronales y transformers _(sin verificar)_.

### Paso 2 · Prompting y context engineering

- [ ] **Qué aprendes:** cómo estructurar un prompt (rol, contexto, tarea, ejemplos, formato de salida) y cómo decidir qué información entra en el contexto del modelo. Es lo que más mejora la calidad y el coste de lo que ya haces a diario.
- **Palabras nuevas:** **few-shot** (poner ejemplos dentro del prompt), **formato de salida** (pedir al modelo una estructura concreta, como JSON) y **context engineering** (elegir y organizar qué ve el modelo, no solo cómo se lo pides).
- **Haz:** elige 3 tareas reales de tu trabajo de frontend (revisar un componente, escribir un test…). Para cada una escribe una versión simple y otra estructurada del prompt, y compara la calidad del resultado y los tokens gastados. Apunta qué cambió y si mejoró.
- **Recursos:** la guía sobre estructura de prompts de la documentación de Claude que ya viste (apunta aquí el enlace), el resto de guías de prompt engineering de la documentación de Anthropic y "Effective context engineering for AI agents" (blog de ingeniería de Anthropic) _(sin verificar)_.
- **Hecho cuando:** puedes señalar en un prompt qué parte es instrucción, cuál es contexto y cuál es ejemplo, y tus 3 comparaciones demuestran qué cambios mejoraron el resultado y cuáles no.

---

## Fase 1 — Cimientos

**Palabras nuevas**

- **Node / `tsx`**: Node ejecuta JavaScript fuera del navegador. `tsx` ejecuta TypeScript directamente, sin compilar a mano.
- **Variable de entorno / `.env`**: configuración y secretos fuera del código. El `.env` nunca se sube a git.
- **Validación en runtime (schema, Zod)**: TypeScript solo vigila los tipos al compilar. Los datos reales que llegan en ejecución (el JSON de una API o de un LLM) pueden ser cualquier cosa. Un schema los comprueba al vuelo.

### Paso 3 · TypeScript fuera del navegador — Módulo 01 (`packages/01-node-cli-basics`)

- [ ] **Qué aprendes:** ejecutar TypeScript en Node con `tsx`, leer variables desde `.env`, leer y escribir archivos con `node:fs/promises` y pedir input por terminal.
- **Haz:** antes de empezar, pídele a Claude que prepare el plumbing (`package.json`, `tsconfig`, `tsx`), porque eso no es lógica de IA. Después escribe tú un script CLI que cargue tu configuración desde `.env` (ver `.env.example`; los nombres de las variables dependen de si usas la API directa o un gateway), lea y escriba un archivo local y pida input al usuario en un bucle. Todavía no llama a ningún LLM.
- **Recursos:** documentación de Node (`--env-file`, `node:fs/promises`, `node:readline`) y de `tsx`.
- **Hecho cuando:** ejecutas el script desde la raíz del repo, lee el `.env` y ningún secreto aparece en el código ni en git.

### Paso 4 · Contratos de datos con Zod — Módulo 02 (`packages/02-zod-schemas`)

- [ ] **Qué aprendes:** validar JSON en ejecución con `safeParse`, inferir tipos con `z.infer` y usar `.describe()` para explicar cada campo al modelo.
- **Haz:** escribe schemas para datos de ejemplo y gestiona el caso de datos inválidos (un mensaje de error útil, no una excepción que rompe todo).
- **Recursos:** documentación de Zod (zod.dev).
- **Hecho cuando:** ante un JSON mal formado tu código devuelve un error claro en vez de romperse, y sabes explicar por qué `z.infer` evita escribir el tipo dos veces.

---

## Fase 2 — Trabajar bien con un agente

**Palabras nuevas**

- **Agente**: un LLM al que le das herramientas y que trabaja en bucle hasta terminar una tarea. Claude Code es un agente.
- **`CLAUDE.md`**: instrucciones permanentes del proyecto que Claude Code lee al empezar.
- **Hook**: comando que se ejecuta automáticamente ante un evento (por ejemplo, después de editar un archivo).
- **Skill**: carpeta con instrucciones reutilizables que el agente carga solo cuando le hacen falta.
- **Subagente**: otro agente al que delegas una tarea con su propio contexto limpio. Te devuelve solo el resultado.

### Paso 5 · Claude Code a fondo: memoria y hooks

- [ ] **Qué aprendes:** cómo Claude Code recuerda un proyecto (`CLAUDE.md`), cómo se gestionan los permisos y qué hace un hook.
- **Haz (raíz del repo):** configura en `.claude/settings.json` un hook que ejecute `tsc --noEmit` después de cada edición. Necesita el `tsconfig` del paso 3. Recuerda que `settings.json` se versiona y `settings.local.json` no.
- **Recursos:** Claude Code 101 y Claude Code in Action (Claude Academy) _(sin verificar)_.
- **Hecho cuando:** al introducir un error de tipos en un `.ts`, el hook te lo muestra solo.

### Paso 6 · Skills y subagentes

- [ ] **Qué aprendes:** modularizar instrucciones en skills y repartir trabajo entre subagentes con contexto limpio.
- **Haz (`.claude/skills/`):** redacta tú tus 2 primeras skills (por ejemplo, tus reglas para contratos Zod, que salen del Módulo 02, y unas reglas de componentes UI) y delega una tarea a un subagente.
- **Recursos:** Introduction to Agent Skills e Introduction to Subagents (Claude Academy).
- **Hecho cuando:** una skill se activa sola en una tarea que la necesita, y sabes explicar cuándo conviene un subagente en vez de seguir en la misma conversación.

---

## Fase 3 — Hablar con un LLM "a pelo"

**Palabras nuevas**

- **Messages API**: la API de Anthropic para conversar. Envías una lista de mensajes y recibes el siguiente.
- **Tool use (function calling)**: el modelo no ejecuta nada por sí mismo. Te devuelve "quiero usar la herramienta X con estos argumentos", tu código la ejecuta y le devuelves el resultado.
- **Prompt caching**: reutilizar la parte inicial de un prompt que ya se procesó, para pagar menos y responder antes.
- **Presupuesto de tokens**: llevar la cuenta de cuántos tokens gastas y poner un límite.

### Paso 7 · Módulo 03 — API de LLM sin frameworks (`packages/03-raw-llm-api`)

- [ ] **Qué aprendes:** lo que hay debajo de cualquier chat o agente: la lista de mensajes, el historial que reenvías tú, los tokens, `tool_use` y el caching.
- **Haz:** un script en Node/TS, sin frameworks, que envíe el historial, ejecute una herramienta a mano (el modelo la pide, tú la ejecutas y devuelves el resultado), cuente tokens y pruebe el prompt caching. Registra en cada llamada los tokens de entrada y salida, la latencia y el coste aproximado, para medir la eficiencia desde el principio.
- **Recursos:** Tool use with the Messages API y Give Claude the right context (Claude Academy) _(sin verificar)_, y la documentación de la Messages API.
- **Hecho cuando:** puedes dibujar en papel la secuencia de mensajes de una llamada con herramienta y mides cuántos tokens gasta cada turno. Si usas un gateway, comprueba que el caching funciona a través de él en vez de darlo por hecho.

---

## Fase 4 — Herramientas para agentes (MCP)

**Palabras nuevas**

- **MCP (Model Context Protocol)**: estándar abierto para que un agente descubra y use herramientas y datos que expone otro programa. Piensa en un USB-C para herramientas de IA.
- **Cliente / servidor MCP**: el agente es el cliente. Tu programa, que ofrece herramientas, es el servidor.
- **Transporte**: cómo se comunican el cliente y el servidor MCP. Local: un proceso en tu máquina (stdio). Remoto: un servidor accesible por HTTP.
- **Plugin**: paquete que agrupa skills, hooks, agentes o servidores MCP para instalarlos y compartirlos con un equipo.

### Paso 8 · MCP: el concepto y uso de uno ajeno

- [ ] **Qué aprendes:** qué es un servidor MCP y cómo lo usa un agente. Primero consumes uno ya hecho y luego construyes el tuyo.
- **Haz:** conecta a Claude Code un MCP de navegador (Playwright MCP o Chrome DevTools MCP) y pídele que abra un `localhost`, lea la consola y el DOM, y corrija un fallo visual de CSS que tú hayas provocado en una página de prueba.
- **Recursos:** Introduction to Model Context Protocol (Claude Academy) y la documentación de Playwright MCP o Chrome DevTools MCP.
- **Hecho cuando:** el agente encuentra y corrige solo el fallo de CSS, y sabes decir quién es el cliente y quién el servidor en ese montaje.

### Paso 9 · Módulo 04 — Servidor MCP propio (`packages/04-custom-mcp-server`)

- [ ] **Qué aprendes:** exponer tus propias herramientas a un agente con el SDK de TypeScript de MCP.
- **Haz:** un servidor MCP local con 2 o 3 herramientas validadas con Zod, conectado a tu Claude Code. Parte de una necesidad real de frontend (por ejemplo, consultar tu design system o tus mocks de API) en vez de un ejemplo de juguete.
- **Recursos:** Quickstart del SDK de TypeScript de MCP (`@modelcontextprotocol/sdk`; la mención a "SDK v2" del path original está _sin verificar_) y MCP Inspector.
- **Hecho cuando:** Claude Code descubre tus herramientas y las usa, y sabes explicar qué le llega al modelo cuando una herramienta falla.

### Paso 10 · APIs y errores que un agente entiende

- [ ] **Qué aprendes:** diseñar respuestas y errores que se explican solos, para que un agente pueda corregirse.
- **Haz:** elige una herramienta del Módulo 04 y rediseña sus respuestas y errores. Comprueba el resultado con el agente.
- **Recursos:** Agent-Friendly APIs (Vercel Academy).
- **Hecho cuando:** el error de tu herramienta dice qué falló y cómo corregirlo, y el agente se recupera sin ayuda tuya.

### Paso 11 · Llevar tus herramientas al equipo

- [ ] **Qué aprendes:** hacer que lo que construyes lo use cualquier compañero sin tu ayuda: un MCP compartido, configuración de proyecto, y skills y hooks reutilizables.
- **Haz:** elige una herramienta de tu MCP que resuelva una necesidad real del equipo de frontend (por ejemplo, consultar el design system o tus mocks de API). Hazla instalable con una configuración de proyecto (`.mcp.json`), con los secretos fuera del repo y un README de uso. Decide si va como servidor local o remoto y apunta por qué. Revisa en la documentación de Claude Code cómo se comparten skills, hooks y plugins en un equipo y prueba uno.
- **Recursos:** documentación de Claude Code (MCP a nivel de proyecto, plugins) y documentación de MCP (transportes).
- **Hecho cuando:** otra persona (o tú, en otra carpeta y desde cero) instala la herramienta siguiendo solo tu README y la usa, sin ningún secreto en el repo.

---

## Fase 5 — Agentes: seguridad y harness

**Palabras nuevas**

- **Harness**: el programa que rodea al modelo y que ejecuta el bucle del agente, las herramientas, los permisos y la gestión del contexto. Claude Code es un harness. En el Módulo 05 construyes uno pequeño.
- **Bucle agéntico**: pedir algo al modelo, si pide una herramienta ejecutarla y devolverle el resultado, y repetir hasta que termine.
- **Sandbox**: entorno aislado donde ejecutar comandos sin riesgo para tu máquina.
- **Human-in-the-loop (HITL)**: una persona aprueba (y/N) las acciones antes de que se ejecuten.
- **Compactación de contexto**: resumir o podar el historial cuando se acerca al límite de la ventana.
- **Prompt injection**: instrucciones maliciosas escondidas en datos que el modelo lee (una web, un archivo) para manipularlo.

### Paso 12 · Seguridad básica antes de dar poderes

- [ ] **Qué aprendes:** por qué un agente que ejecuta comandos es peligroso si se le engaña (prompt injection y exceso de autonomía).
- **Haz:** lee las entradas _Prompt Injection_ y _Excessive Agency_ del OWASP Top 10 for LLM Applications y apunta 3 formas en que tu futuro harness podría ser engañado.
- **Recursos:** OWASP Top 10 for LLM Applications (genai.owasp.org).
- **Hecho cuando:** puedes explicar por qué el contenido de una web o de un archivo que lee el agente debe tratarse como no confiable.

### Paso 13 · Módulo 05 — Mini coding harness (`packages/05-mini-coding-harness`)

- [ ] **Qué aprendes:** cómo funciona por dentro un agente como Claude Code.
- **Haz:** tu mini-Claude Code en TypeScript, con bucle agéntico (`while` + `tool_use`), herramientas de archivos y bash, sandbox, confirmación y/N en la terminal y compactación de contexto. Incluye un tope de iteraciones.
- **Recursos:** Build Your Own AI Coding Agent Harness (Vercel Academy) y "How to Build an AI Agent Harness from Scratch in TypeScript" (freeCodeCamp). Lee antes "Building effective agents" (Anthropic) _(sin verificar)_. Opcional al terminar: compara tu harness con el Claude Agent SDK para ver qué te da hecho.
- **Hecho cuando:** tu harness resuelve una tarea pequeña de varios pasos, pide confirmación antes de ejecutar comandos y se detiene solo si no progresa.

---

## Fase 6 — IA dentro de un producto web

**Palabras nuevas**

- **Streaming**: recibir la respuesta trozo a trozo mientras se genera (el efecto de escritura de un chat).
- **Route Handler**: endpoint de servidor en Next.js (`route.ts`). Ahí vive la API key para que nunca llegue al navegador.
- **Vercel AI SDK**: librería que simplifica streaming, herramientas y UI con LLMs. Entra aquí y no antes, para que primero entiendas lo que hace por debajo.
- **Invisible AI**: usar un LLM sin chat visible, por ejemplo para convertir "diésel rojo por menos de 15.000 €" en los filtros de un buscador.
- **Generative UI**: la interfaz, es decir, qué componentes se pintan, la decide el modelo en tiempo real.
- **WebMCP / AG-UI**: propuestas de estándar para que una web exponga herramientas al navegador o al agente, y para los eventos entre agente e interfaz.

### Paso 14 · Endpoints de servidor y streaming

- [ ] **Qué aprendes:** cómo llamar a un LLM desde una web sin exponer la API key y cómo mostrar la respuesta progresivamente.
- **Haz (`apps/06-genui-playground`):** un Route Handler en Next.js que llame al LLM con la key en el servidor y envíe el texto en streaming a un componente React.
- **Recursos:** documentación de Next.js (Route Handlers) y de MDN (`ReadableStream`).
- **Hecho cuando:** la key no aparece en la pestaña Network del navegador y el texto se pinta de forma progresiva.

### Paso 15 · Módulo 06 — Invisible AI y Generative UI (`apps/06-genui-playground`)

- [ ] **Qué aprendes:** extraer datos estructurados de texto libre y pintar componentes dinámicos según lo que decide el modelo.
- **Haz:** una app en React/TS que convierta texto libre en filtros validados con Zod, sin chat, y pinte componentes interactivos dinámicos.
- **Recursos:** Builders Guide to the AI SDK (Vercel Academy).
- **Hecho cuando:** el flujo texto libre, filtros validados y UI actualizada funciona de principio a fin, y sabes decir qué hace el AI SDK que antes hacías a mano.

### Paso 16 · Humano en el bucle, en la interfaz

- [ ] **Qué aprendes:** pedir aprobación al usuario antes de que un agente ejecute una acción.
- **Haz (`apps/06-genui-playground`):** tarjetas de confirmación donde el usuario aprueba o rechaza una acción, con estado persistente.
- **Recursos:** Building Agents with eve _(sin verificar)_ o Building Filesystem Agents (Vercel Academy).
- **Hecho cuando:** rechazar una acción la impide de verdad, y el estado sobrevive a recargar la página.

### Paso 17 · Estándares emergentes (opcional)

- [ ] **Qué aprendes:** hacia dónde va la relación entre webs y agentes.
- **Haz:** explora WebMCP, el protocolo AG-UI y Transformers.js (modelos pequeños en el navegador con WebGPU). Sin código obligatorio.
- **Recursos:** github.com/ag-ui-protocol/ag-ui y la documentación de Transformers.js.
- **Hecho cuando:** puedes resumir en 3 líneas qué problema resuelve cada uno.

---

## Fase 7 — Conocimiento, calidad y producción

**Palabras nuevas**

- **Embedding**: lista de números que representa el significado de un texto. Textos parecidos dan vectores cercanos.
- **Chunking**: trocear documentos largos en fragmentos.
- **RAG** (Retrieval-Augmented Generation): buscar los fragmentos relevantes de tus documentos y dárselos al modelo en el prompt para que responda con tus datos y cite la fuente.
- **pgvector**: extensión de Postgres para guardar y buscar vectores (disponible en Supabase).
- **Eval**: test automático para salidas de IA. Esas salidas no son deterministas, así que mides con casos de prueba si empeoran al cambiar un prompt o un modelo.
- **Promptfoo**: herramienta para ejecutar evals.
- **Model routing**: usar modelos baratos para tareas simples y modelos grandes solo para razonar.

### Paso 18 · Embeddings y vectores (concepto)

- [ ] **Qué aprendes:** cómo se convierte un texto en coordenadas para buscar por significado, y por qué se trocean los documentos.
- **Haz:** nada de código. Lee o ve el recurso y explica el concepto con tus palabras.
- **Recursos:** una introducción visual a embeddings y la sección conceptual de laxman824.github.io/learn _(sin verificar)_.
- **Hecho cuando:** puedes explicar por qué "coche económico" y "vehículo barato" quedan cerca aunque no compartan palabras.

### Paso 19 · Módulo 07 (parte 1) — RAG (`apps/07-rag-and-evals-app`)

- [ ] **Qué aprendes:** conectar tu aplicación a documentos privados.
- **Haz:** guarda varios Markdown o PDF en Supabase con pgvector, trocéalos, calcula sus embeddings y haz que la interfaz responda citando el fragmento exacto.
- **Recursos:** guía oficial de AI SDK con Supabase pgvector (supabase.com/docs/guides/ai).
- **Hecho cuando:** responde preguntas sobre tus documentos citando la fuente, y contesta "no lo sé" cuando la respuesta no está en ellos.

### Paso 20 · Módulo 07 (parte 2) — Evals (`apps/07-rag-and-evals-app/evals`)

- [ ] **Qué aprendes:** probar sistemas cuyas respuestas no son siempre iguales.
- **Haz:** 15 o 20 casos en Promptfoo que detecten regresiones al cambiar un prompt, un modelo o una skill. Empieza con pocos casos, porque cada ejecución gasta cuota. Revisa también las trazas (qué se envió, cuántos tokens y cuánto costó cada llamada); Braintrust sirve para ambas cosas.
- **Recursos:** Introduction to Evals (Claude Academy), Braintrust Foundations (braintrust.dev/foundations) y el Quickstart de Promptfoo (promptfoo.dev).
- **Hecho cuando:** empeoras un prompt a propósito y tus evals lo detectan.

### Paso 21 · Seguridad completa, costes y cierre

- [ ] **Qué aprendes:** revisar todo lo construido con ojos de producción.
- **Haz:** audita tus herramientas contra el OWASP Top 10 for LLM Applications y aplica permisos mínimos. Combina modelos baratos y grandes (model routing). Ejecuta tus evals en CI y completa las field notes (el `README.md` de cada módulo).
- **Aviso sobre CI:** GitHub Actions no puede llegar a un endpoint de LLM privado o accesible solo por VPN, y no deberías guardar credenciales de tu empresa como secretos de un repo público. Para el CI usa una key propia, o deja los evals solo en local.
- **Recursos:** OWASP Top 10 for LLM Applications, The AI-native SDLC Playbook (Claude Academy) _(sin verificar)_ y Creating a Software Factory (Vercel Academy) _(sin verificar)_.
- **Hecho cuando:** cada módulo tiene sus field notes escritas por ti, y sabes decir qué herramienta tuya podría hacer más daño si la engañaran y cómo la proteges.
