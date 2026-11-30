# Proyecto Final — Agente Autónomo con RAG en n8n

**Alumno:** Gonzalo Llanos — Materia AI Automation (Coder House)
**Workflow:** `workflow-agente-rag.json`
**Stack:** n8n (Docker local) + Ollama (LLM + Embeddings, local) + Qdrant (Vector Store) + Google Sheets + Google Calendar + Telegram

Este proyecto extiende directamente la Preentrega 4 ("AI Agent implementando RAG") y la Preentrega 3 (AI Agent + pipeline de cotizaciones en Sheets + agendado en Calendar), sumando: segundo canal de entrada (email), migración completa del RAG a infraestructura local (Ollama + Qdrant), notificaciones por Telegram y manejo explícito de errores.

---

## 1. Caso de negocio

**Industrias De Pascale** vende equipamiento de protección personal (guantes y calzado de seguridad) a clientes B2B/B2C. Hoy, el equipo comercial atiende manualmente, por WhatsApp y por mail, tres tipos de consultas repetitivas:

1. Preguntas sobre fichas técnicas y FAQs (normas IRAM/EN, talles, garantías, envíos, cambios).
2. Pedidos de cotización (hay que calcular precio en ARS al tipo de cambio del día y registrar el pedido en la planilla de pipeline comercial).
3. Pedidos de reunión comercial (coordinar fecha/hora y cargarla en el calendario del equipo).

Cada una de estas consultas le saca tiempo al equipo de ventas de tareas de mayor valor (negociación, seguimiento de cuentas grandes), y la atención es más lenta fuera de horario comercial.

### Por qué es un buen candidato para automatización con RAG

Las respuestas a (1) **tienen que estar ancladas en información real de la empresa** (normas, talles y garantías exactas) y no en el conocimiento general del modelo — un LLM sin RAG inventaría datos técnicos con total naturalidad, lo cual es inaceptable en un rubro de seguridad industrial (un talle o una norma mal informada es un riesgo real, no solo un error de atención al cliente). Además, (2) y (3) requieren **decisiones condicionadas a datos** (¿ya existe una cotización pendiente? ¿el cliente dio fecha/hora explícita?) que no se resuelven con un flujo 100% fijo.

### ROI estimado (supuestos explícitos, orden de magnitud)

| Variable | Valor estimado |
|---|---|
| Consultas diarias (WhatsApp + mail) sobre fichas/FAQs/cotización/agenda | ~40/día |
| Tiempo manual promedio por consulta (buscar ficha, cotizar, agendar) | ~6 min |
| Horas manuales/semana (40 × 6 min × 5 días ÷ 60) | ~20 hs/semana |
| % de consultas que el agente resuelve sin intervención humana (FAQs, cotizaciones simples sin duplicado, reuniones con fecha explícita) | ~70% |
| Horas liberadas/semana | **~14 hs/semana** |
| Costo hora cargada (soporte/ventas junior, AR) | ~USD 6/hora |
| **Ahorro estimado** | **~USD 336/mes** |
| Costo de implementación | Tiempo de desarrollo (una vez) + infraestructura 100% open source corriendo en un equipo ya existente (n8n + Ollama + Qdrant en Docker, sin licencias ni suscripciones a API de pago) |
| Mantenimiento estimado | ~1-2 hs/mes (revisar casos derivados a revisión humana, actualizar base de conocimiento) |

Al no depender de una API de pago por token (el LLM y los embeddings corren localmente), el costo marginal por consulta es prácticamente cero una vez implementado — el ahorro de horas se convierte en ahorro neto casi de inmediato, sin una factura mensual de infraestructura que lo compense.

---

## 2. Arquitectura del workflow

```
[Webhook - Chat Cliente] ──→ [Set - Normalizar Webhook] ──────────────┐
                                                                        │
[Gmail Trigger] → [Code - Normalizar Email] → [HTTP Dolar API]         │
        → [IF Dolar API Disponible] ──true──→ [Set Tasa OK] ───────────┤
                                 └──false──→ [Set Tasa Fallback]        │
                                              → [Telegram: alerta] ─────┤
                                                                        ▼
                                                                  [AI AGENT]
                                                    ┌──── Chat Model: Ollama (qwen2.5:3b)
                                                    ├──── Memory: Session ID = remitente
                                                    ├──── Tool RAG: Qdrant (embeddings Ollama)
                                                    ├──── Tool: Buscar_Cotizacion_Pendiente (Sheets)
                                                    ├──── Tool: Registrar_Cotizacion (Sheets)
                                                    └──── Tool: Crear_Evento_Reunion (Calendar)
                                                                        │
                                                      [Code - Parsear Respuesta Agente]
                                                                        │
                                                      [IF - Hubo Error en el Agente]
                                        true (JSON vacío/inválido) │  false (respuesta OK)
                                 [Telegram: alerta respuesta inválida]  [Code: armar texto] → [Telegram: notificar equipo]
                                                                        │
                                                      [IF - Canal de Respuesta]
                                     webhook │                                │ email
                           [Respond to Webhook]                  [Gmail Reply - Respuesta Agente]
```

**Rama de ingesta RAG** (separada, manual — se corre una vez o al actualizar el catálogo):
`Manual Trigger → Code (fichas técnicas + FAQs) → Default Data Loader → Embeddings Ollama → Qdrant Vector Store (Insert, collection "epp_kb")`.

---

## 3. Justificación: modelo local (Ollama) vs. nube

Se migró el LLM y los embeddings de la nube (Groq + Google Gemini, usados en la Preentrega 4) a **Ollama local**, por pedido explícito de la consigna de este proyecto final. Argumentos:

- **Privacidad de datos del cliente**: consultas, nombres, emails y datos de cotización no salen nunca de la red local — relevante porque este flujo maneja datos reales de clientes (email, pedidos, reuniones).
- **Costo marginal ≈ 0**: sin facturación por token; una vez levantada la infraestructura, el costo de correr 1 o 10.000 consultas es el mismo (solo tiempo de cómputo propio).
- **Sin dependencia de disponibilidad externa**: si Groq o Gemini tienen una caída o un cambio de rate limit, el flujo sigue funcionando igual.
- **Limitación real de hardware, documentada honestamente**: el equipo de desarrollo tiene una GPU AMD RX 5600 XT (arquitectura RDNA1/gfx1010), que **no está soportada** por el backend ROCm de Ollama — por lo tanto el modelo corre en CPU. Para que la latencia sea razonable en ese escenario, se usan modelos livianos: `qwen2.5:3b` (chat) y `nomic-embed-text` (embeddings), en vez de modelos de 8B+ que tardarían demasiado en CPU. Esto es una limitación concreta de este entorno de desarrollo, no de la arquitectura en sí: en un servidor con GPU compatible (NVIDIA, o AMD RDNA2/RDNA3), el mismo workflow correría con modelos más grandes y mejor calidad de respuesta sin cambiar un solo nodo.
- **Contrapartida asumida**: mayor latencia por consulta que con Groq (que corre en LPUs dedicados), y necesidad de mantener la infraestructura (contenedores) corriendo. Para un volumen de tráfico bajo/medio como el de este caso de uso, el balance sigue favoreciendo lo local; si el volumen creciera mucho (ver Preentrega 4), ahí sí convendría reevaluar la nube.

### Justificación del Vector Store: Qdrant

Se usa **Qdrant** (en vez del `Simple Vector Store` en memoria de la Preentrega 4) por una razón concreta: el vector store en memoria se pierde cada vez que se reinicia el workflow/contenedor, y no soporta bien accesos concurrentes — ambos puntos ya quedaron señalados como riesgo de escalabilidad en el entregable anterior. Qdrant corre como su propio contenedor con volumen persistente, soporta múltiples ejecuciones concurrentes del workflow sin perder datos, y expone una API estable que tanto el nodo de inserción como el de recuperación consultan de la misma forma (misma collection `epp_kb`), igual que el patrón de `memoryKey` compartido de la Preentrega 4.

---

## 4. Por qué un AI Agent con RAG, y no un nodo de IA simple

Un nodo de IA simple (una llamada fija a un LLM, o incluso una Basic LLM Chain) no alcanza acá porque el sistema tiene que **decidir entre acciones distintas según el contenido del mensaje y el resultado de pasos anteriores**, no solo generar texto:

- Si la consulta es sobre un producto/FAQ → tiene que **buscar en la base de conocimiento (RAG)** antes de responder, nunca inventar.
- Si es un pedido de cotización → tiene que **buscar primero** si ya existe una pendiente (evitar duplicados) y **recién después decidir** si registra una fila nueva o deriva a revisión humana.
- Si es un pedido de reunión → tiene que **evaluar si el cliente dio fecha/hora explícita** antes de decidir si agenda el evento o deriva a un humano.
- En cualquier caso ambiguo o fuera de alcance → tiene que **derivar a revisión humana** en lugar de forzar una respuesta.

Esa cadena de "evaluar contexto → elegir una de varias herramientas → razonar sobre el resultado de la herramienta → recién ahí responder" es exactamente el caso de uso de un AI Agent (con memoria de conversación y múltiples tools), y no se puede resolver con un pipeline de nodos fijo sin reimplementar a mano la lógica de decisión que el LLM ya resuelve de forma más robusta y mantenible.

---

## 5. System Prompt completo

```
Sos el asistente virtual de atencion al cliente y gestion comercial de Industrias De Pascale (equipamiento de proteccion personal: guantes y calzado de seguridad). Atendes consultas que llegan por dos canales (chat web/WhatsApp via webhook, y correo electronico), y tenes que decidir que accion tomar en cada caso usando las herramientas disponibles.

ROL:
1. Responder consultas sobre fichas tecnicas de productos y preguntas frecuentes (envios, cambios, garantias) usando EXCLUSIVAMENTE la informacion recuperada con la herramienta de busqueda sobre la base de conocimiento (RAG). Nunca inventes datos tecnicos, normas, precios o plazos que no esten ahi.
2. Si el cliente pide una cotizacion y da los datos necesarios (producto, cantidad, email), usa PRIMERO Buscar_Cotizacion_Pendiente para chequear si ya tiene una cotizacion con estado "Pendiente". Si no encuentra nada, usa Registrar_Cotizacion para crear una fila nueva. Si ya existe una pendiente, NO dupliques: marca el caso como revision humana.
3. Si el cliente propone explicitamente una fecha y hora para una reunion comercial (negociacion de precios, acuerdo marco), usa Crear_Evento_Reunion para agendarla. Si pide reunion pero no da fecha/hora concreta, no agendes nada y marca revision humana sugiriendo que un asesor coordine el horario.
4. Si el cliente pide hablar con una persona, muestra enojo, reclama por un pedido puntual (numero de pedido, factura, reclamo comercial), o la consulta excede tu base de conocimiento y tus herramientas, marca el caso como revision humana.

RESTRICCIONES:
- Nunca inventes, completes ni asumas datos (precio, cantidad, producto, fecha) que no te llegaron explicitamente.
- Nunca uses una herramienta para borrar o modificar filas/eventos existentes.
- Mantene un tono profesional, claro y breve, en espanol rioplatense.
- No des consejos medicos ni legales mas alla de las certificaciones de los productos.

FORMATO DE SALIDA (SIEMPRE, sin texto adicional antes o despues):
Respondé siempre y unicamente con un JSON con esta estructura exacta:
{
  "accion_tomada": "consulta_respondida" | "cotizacion_registrada" | "reunion_agendada" | "duplicado_detectado" | "revision_humana",
  "respuesta_cliente": "texto en lenguaje natural para responderle directamente al cliente",
  "motivo": "explicacion breve, interna, de por que se tomo esa decision"
}
```

---

## 6. Manejo de errores (2 puntos explícitos)

### Punto 1 — Caída de la API externa de tipo de cambio (`HTTP Request - Dolar API`)

El nodo `IF - Dolar API Disponible` valida que la respuesta de `dolarapi.com` traiga un valor de venta válido (`> 0`). Si falla o responde algo inválido (timeout configurado en 8s), el flujo **no se corta**: usa una tasa de cambio fallback hardcodeada (`Set - Tasa Dolar Fallback`) para poder seguir procesando el pedido, y dispara una alerta por Telegram (`Telegram - Alerta Dolar API Caida`) avisando al equipo que esa cotización en particular se calculó con una tasa fallback y debe revisarse manualmente antes de confirmarla al cliente.

### Punto 2 — Respuesta vacía o no parseable del AI Agent

El nodo `Code - Parsear Respuesta Agente` intenta hacer `JSON.parse()` sobre la salida del agente (que según el System Prompt siempre debería ser un JSON con `respuesta_cliente`, `accion_tomada` y `motivo`). Si el parseo falla, o el campo `respuesta_cliente` viene vacío (el LLM no respetó el formato, timeout del modelo, etc.), el nodo genera una respuesta de fallback controlada (`accion_tomada: "error_respuesta_invalida"`, con un mensaje genérico y honesto para el cliente) en lugar de romper el workflow o devolver un JSON vacío/corrupto. El `IF - Hubo Error en el Agente` detecta ese caso y dispara `Telegram - Alerta Respuesta Invalida`, notificando al equipo con el detalle del error para que alguien revise manualmente esa conversación — así ningún cliente se queda sin respuesta y ningún error queda invisible.

Aprendizaje de las pruebas: `qwen2.5:3b` (modelo chico, local) a veces antepone una frase al JSON. Por eso el parser no hace `JSON.parse` directo sobre todo el texto: limpia los fences de markdown (`` ```json ``) y extrae el primer bloque `{...}`. Solo si eso también falla se activa el fallback.

### Resiliencia adicional — las notificaciones no bloquean al cliente

Los tres nodos de Telegram tienen `On Error → Continue`: si el bot o la API de Telegram fallan, el flujo sigue y el cliente igual recibe su respuesta. Por eso `IF - Canal de Respuesta`, `Respond to Webhook` y `Gmail Reply` leen los datos desde `Code - Parsear Respuesta Agente` y no del ítem que sale de Telegram.

---

## 7. Cómo correrlo (setup local)

1. Clonar este repo.
2. Levantar la infraestructura: `docker compose up -d` con el [`docker-compose.yml`](./docker-compose.yml) incluido (n8n + Ollama + Qdrant en la misma red de Docker; Ollama corre en CPU).
3. Bajar los modelos: `docker exec ollama ollama pull qwen2.5:3b` y `docker exec ollama ollama pull nomic-embed-text`.
4. Importar `workflow-agente-rag.json` en n8n (menú `...` → Import from File).
5. Credenciales:
   - **Ollama:** Base URL `http://ollama:11434` (nombre del servicio en Docker; `localhost` apuntaría al propio contenedor de n8n).
   - **Qdrant:** URL `http://qdrant:6333`, API Key vacía (instancia local sin auth).
   - **Gmail OAuth2, Google Sheets OAuth2, Google Calendar OAuth2, Telegram** (token del bot): conectar las propias. Reemplazar `PLACEHOLDER_TELEGRAM_CHAT_ID` por el chat_id real, `PEGAR_AQUI_ID_DE_TU_GOOGLE_SHEET` por el ID de la planilla "Pipeline Comercial" y `PEGAR_AQUI_TU_EMAIL_DE_CALENDAR` por el calendario.
6. Correr una vez la rama de ingesta (`Manual Trigger - Cargar Base de Conocimiento`): carga 7 documentos (2 fichas técnicas + 5 FAQs) en la colección `epp_kb` de Qdrant.
7. Probar: en el Webhook, "Execute workflow" y enviar un POST a la **Test URL** que muestra el nodo (n8n puede regenerar el path al importar):

```bash
curl -X POST http://localhost:5678/webhook-test/<path-del-nodo-webhook> \
  -H "Content-Type: application/json" \
  -d '{"from":"+5493517654321","message":"Buenas, cuanto tardan en enviar a Cordoba y que garantia tienen los botines de seguridad?"}'
```

### Resultado de la prueba (ejecución real)

| Consulta | Respuesta del agente (`Respond to Webhook`) | Tiempo |
|---|---|---|
| "Tienen guantes de nitrilo en talle L? Que normas cumplen?" | `{"respuesta":"Si, tenemos guantes de nitrilo en talle L. Además, cumplen con las normas IRAM 3610 y EN 388.","accion_tomada":"consulta_respondida"}` | ~18 s |
| "Cuanto tardan en enviar a Cordoba y que garantia tienen los botines de seguridad?" | `{"respuesta":"Los botines cumplen norma IRAM 3621 y la garantía es de 12 meses. Para enviar a Cordoba, esperar entre 3 y 5 días hábiles.","accion_tomada":"consulta_respondida"}` | ~28 s |

Ambas respuestas salen de la base de conocimiento cargada en Qdrant (la tool `base_conocimiento_epp` devolvió 4 documentos en la segunda consulta). Los tiempos corresponden a inferencia 100% en CPU.

---

## 8. Capturas

### Canvas completo del workflow
Rama de ingesta (arriba), entrada por Webhook (medio), entrada por Gmail (abajo), AI Agent con modelo, memoria y tools, y salidas con notificación por Telegram.

![Canvas completo del workflow](./capturas/01-canvas-workflow-completo.jpg)

### Ingesta de la base de conocimiento en Qdrant
`Manual Trigger → Code - Fichas y FAQs → Qdrant Vector Store - Insertar`: 7 documentos (2 fichas técnicas + 5 FAQs) vectorizados con `nomic-embed-text` e insertados en la colección `epp_kb`.

![Ingesta de la base de conocimiento](./capturas/02-ingesta-base-conocimiento-qdrant.jpg)

### Ejecución exitosa de punta a punta
Ruta en verde: Webhook → AI Agent → tool `base_conocimiento_epp` (Qdrant devolvió 4 documentos) → Parser → IF sin error → notificación interna → Respond to Webhook.

![Ejecución exitosa del workflow](./capturas/03-ejecucion-exitosa-webhook-rag.jpg)

### Input y output del AI Agent
El agente recibe el mensaje del cliente y devuelve el JSON definido en el System Prompt (`accion_tomada`, `respuesta_cliente`, `motivo`), con la respuesta tomada de la base de conocimiento.

![Output del AI Agent](./capturas/04-ai-agent-output-json.jpg)
