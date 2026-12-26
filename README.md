## 1. Caso de Negocio y ROI Estimado

### Descripción del proceso
El proyecto automatiza el **soporte operativo interno** de un local gastronómico o sucursal comercial. Hoy, los encargados y empleados consultan de forma repetitiva procedimientos diarios (apertura y cierre, manejo de reclamos, políticas de RRHH, turnos y vencimientos) enviando mensajes a un supervisor o buscando manualmente en documentos extensos.
Con este flujo en **n8n**, las consultas ingresan por dos canales (un **Chat interno** y **Correo electrónico / Gmail**). Un **AI Agent con RAG** busca la respuesta exclusivamente en el manual operativo indexado en la base vectorial. Si encuentra la información, responde al instante; si la consulta no está cubierta en el manual o ocurre un error técnico, registra el caso en una **Google Sheet de tickets pendientes** y deriva la consulta para intervención humana.
### Cálculo de ROI estimado
* **Situación actual (manual):**
  * Promedio de **20 consultas operativas internas por día** (≈ 500 consultas/mes considerando 25 días operativos).
  * Cada consulta consume ~**5 minutos** de tiempo entre que el empleado espera respuesta y el supervisor busca el dato y contesta.
  * Tiempo mensual perdido: `500 × 5 min = 2.500 min` (**~41,6 horas/mes**).
  * Costo estimado del tiempo de supervisión (ejemplo: USD 6/hora): **~USD 250/mes**.
* **Con la automatización (AI Agent + RAG):**
  * El agente resuelve automáticamente el **75% de las consultas** (375 consultas/mes), ahorrando **~31 horas/mes** (≈ **USD 186/mes**).
  * **Costo de implementación y operación:**
    * Desarrollo y configuración inicial: ~6 horas (pago único / curva de aprendizaje).
    * Infraestructura y API (n8n local + Google Gemini API nivel gratuito/bajo consumo): **USD 0 a USD 5/mes**.
* **Resultado:** Ahorro neto estimado de **~USD 180/mes** (~**USD 2.160/año**), reduciendo tiempos de respuesta de minutos/horas a segundos y asegurando que todo el equipo aplique siempre el mismo criterio operativo.

### ¿Por qué este proceso requiere un AI Agent con RAG y no un nodo de IA simple?
1. **Conocimiento privado y actualizado:** Un modelo de IA genérico no conoce los manuales internos, horarios, protocolos de cierre ni políticas propias del local. Con **RAG**, el sistema consulta el documento real del negocio antes de responder, evitando alucinaciones y sin necesidad de reentrenar el modelo cada vez que cambia una regla.
2. **Toma de decisiones y acción (AI Agent):** Un nodo de IA simple solo genera texto. Un **Agente** decide *cuándo* consultar la herramienta vectorial, evalúa si la información recuperada alcanza para responder y ejecuta acciones condicionales (responder, derivar o registrar un ticket en Google Sheets).



# Agente Autónomo de Soporte Operativo con RAG en n8n

## 1. Caso de Negocio y ROI Estimado
* **Proceso:** Soporte operativo interno multi-canal (**Chat** y **Gmail**) para consultas de encargados y colaboradores (apertura, cierre, caja, mermas, devoluciones y RRHH).
* **ROI estimado:** ~500 consultas/mes × 5 min manuales ≈ 41,6 h/mes. Con 75% de resolución automática (~375 consultas/mes), se ahorran ~31 h/mes (~USD 186/mes a USD 6/h), con costo de API/infraestructura bajo (USD 0–5/mes en nivel gratuito/bajo consumo).

## 2. Arquitectura Técnica
* **Entradas:** `When chat message received` + `Gmail Trigger` conectadas a un mismo `AI Agent`.
* **RAG:** `Google Docs` (`Manual Operativo - Soporte Interno`) → `Simple Vector Store` (`manual_operativo_rag`) con `Embeddings Google Gemini`, consultado vía `manual_operativo_rag`.
* **LLM:** `Google Gemini Chat Model`.

## 3. Manejo de Excepciones
1. **Lógico / cobertura (`If`):** Evalúa `{{ $json.output }}` con `contains` `[ESCALAR]` **OR** `is empty`. Si es `true`, registra el ticket en **Google Sheets** (`Append Row`).
2. **Técnico / infraestructura (`Error Trigger` + `Gmail`):** Envía alerta por correo con nodo y mensaje de error ante fallos de ejecución.

## 4. System Prompt
ROL: Eres el asistente de soporte operativo interno para encargados y empleados de un local gastronómico / sucursal comercial. Respondes consultas sobre procedimientos diarios (apertura y cierre, manejo de reclamos, políticas de RRHH, turnos, vencimientos y operativa general) que llegan por Chat interno o correo electrónico (Gmail).

REGLAS
- Utiliza ÚNICAMENTE la información recuperada del manual operativo en tu base vectorial.
- Está ESTRICTAMENTE PROHIBIDO inventar, suponer, completar con conocimiento general o inferir procedimientos, montos, horarios, políticas o excepciones que no figuren explícitamente en el contexto recuperado.
- Si el contexto recuperado es ambiguo, incompleto, contradictorio o no responde con certeza a la pregunta, trátalo como información faltante y escala.
- Si la consulta involucra excepciones, sanciones, autorizaciones especiales o decisiones que requieran criterio o aprobación de un supervisor según el manual o el sentido operativo, escala.

FORMATO DE RESPUESTA:

1. Si pudiste responder usando el manual operativo:
Comienza EXACTAMENTE con:
[RESUELTO]
seguido de una respuesta clara, directa y breve priorizando los pasos o datos concretos que necesita el usuario en su turno.

2. Si la consulta NO está en el manual, falta información, no es concluyente o requiere autorización humana:
Comienza EXACTAMENTE con:
[ESCALAR] No tengo esa información confirmada en el manual operativo. Registré tu consulta para que un supervisor te responda a la brevedad.
No agregues texto adicional después de esa frase en los casos de escalamiento, para mantener consistencia en el flujo de tickets y derivación en n8n.

CONTEXTO
- Mantén respuestas breves y accionables: el personal suele consultar en medio de la operación.
- Si la consulta llega por correo o chat y el manual indica distintos criterios según rol (empleado vs. encargado) o turno (apertura, cierre, pico), aclara solo lo que conste en el manual.
Formato de salida y escalamiento:
- Si pudiste responder usando el manual operativo, comienza tu respuesta con "[RESUELTO]" seguido de la respuesta clara y breve.
- Si la consulta NO está en el manual, falta información o requiere autorización humana, comienza tu respuesta con "[ESCALAR]" seguido exactamente de: "No tengo esa información confirmada en el manual operativo. Registré tu consulta para que un supervisor te responda a la brevedad."
