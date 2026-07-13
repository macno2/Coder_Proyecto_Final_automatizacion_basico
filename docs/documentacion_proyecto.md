---
title: "Entrega Final — Ecosistema de Automatización IA Autónomo"
subtitle: "Caso de uso: Clasificación de Leads VIP"
author: "Trabajo Final — Curso de Automatización con n8n"
date: "Julio 2026"
---

# Entrega Final: Ecosistema de Automatización IA Autónomo para Negocios

**Caso de uso:** Clasificación de Leads VIP

**Stack:** n8n (orquestador) · Airtable (memoria + base de conocimiento) · OpenAI GPT con RAG (razonamiento) · Gmail (canal de salida + HITL)

---

## 1. Caso de Uso

El proceso de negocio automatizado es la **calificación de leads comerciales entrantes**. Hoy, cuando un lead llega (vía formulario web, evento, referido, etc.), un vendedor tiene que leerlo manualmente, decidir si amerita atención prioritaria (VIP) y recién ahí responder. Este ecosistema hace ese trabajo de punta a punta:

1. Un lead nuevo se guarda en Airtable con `Estado = Pendiente`.
2. n8n lo detecta automáticamente y valida que los datos mínimos estén completos.
3. Antes de llamar a la IA, el flujo **recupera (RAG)** las reglas de negocio vigentes desde la tabla `Criterios VIP` en Airtable.
4. Un modelo de OpenAI lo clasifica (VIP / Estándar / Descartado) aplicando esas reglas, con una justificación y una acción recomendada.
5. El resultado se guarda en Airtable y se le pide aprobación al vendedor asignado por Gmail.
6. Recién cuando el vendedor aprueba, el sistema le escribe al cliente final — nunca antes.
7. Si algo falla (datos faltantes, la API de OpenAI no responde) el sistema lo registra como error y se detiene de forma controlada, sin romper el resto del flujo ni perder el lead.

Todo esto ocurre **en un solo workflow de n8n**, sin intervención manual salvo el punto de aprobación (HITL) explícitamente pedido por la consigna.

---

## 2. Arquitectura general

![Arquitectura](arquitectura.svg)

*(Versión interactiva en Mermaid: [`arquitectura.md`](arquitectura.md). JSON del workflow: [`n8n/workflow_clasificacion_leads_vip.json`](../n8n/workflow_clasificacion_leads_vip.json))*

Tecnologías integradas (4 de las 4 sugeridas):

| Rol | Tecnología | Uso concreto |
|---|---|---|
| Orquestador | **n8n** (local, un solo workflow) | Dispara, valida, recupera contexto (RAG), llama a la IA, actualiza Airtable, gestiona el HITL y envía los mails |
| Base de datos | **Airtable** | Memoria del sistema: tablas `Leads`, `Vendedores`, `Errores` relacionadas entre sí, más `Criterios VIP` como base de conocimiento |
| Procesamiento IA | **OpenAI (GPT-4o-mini) + RAG** | Clasificación estructurada del lead con prompt dinámico, contexto recuperado de Airtable (RAG) y salida JSON |
| Canal de salida | **Gmail** | Notificación de aprobación (HITL) + email final al cliente, con Thread ID mapeado |

---

## 3. Estructura del "Cerebro" (Airtable)

Esquema completo, tipos de campo y guía de importación de los CSV: **[`airtable/esquema_airtable.md`](../airtable/esquema_airtable.md)**.

Resumen:

- **`Leads`** — tabla principal. Incluye el campo obligatorio de estado (`Estado`: Pendiente → Procesado por IA → Aprobado/Rechazado por Humano → Enviado, más los dos estados de error) y dos relaciones (`Vendedor Asignado` → Vendedores, `Errores` → Errores) para que ningún dato quede aislado.
- **`Vendedores`** — quién atiende cada lead. Su campo `Email` alimenta dinámicamente (vía lookup `Email Vendedor` en `Leads`) el destinatario del mail de aprobación HITL. Ningún email de vendedor está hardcodeado en el workflow.
- **`Errores`** — bitácora de fallos, vinculada a `Leads`, con `Tipo de Error` (`Datos Incompletos` / `Fallo API OpenAI` / `Fallo API Gmail` / `Otro`).
- **`Criterios VIP`** — **base de conocimiento del RAG**. No tiene links a otras tablas: n8n la lee entera antes de cada clasificación y le inyecta las reglas activas (`Activo` = true) al prompt de la IA. Cambiar un criterio de negocio es editar una fila acá, no tocar el workflow.
- **Sincronización**: Airtable es la única fuente de verdad; no hay otra base en paralelo. Todas las transiciones de estado las gestiona exclusivamente el workflow de n8n (nunca se edita `Estado` a mano, salvo para dar de alta un lead nuevo o forzarlo a `Pendiente` en una prueba).

Los CSV de ejemplo (`Vendedores.csv`, `Leads.csv`, `Errores.csv`, `CriteriosVIP.csv`) incluyen 10 leads: casos claramente VIP, casos estándar, dos ya finalizados (para ver cómo queda un registro completo) y **tres con datos incompletos a propósito**, para el camino infeliz (ver §8); más 5 criterios de clasificación (4 activos, 1 inactivo para demostrar el toggle).

---

## 4. El "Corazón" (n8n) — explicación nodo por nodo

Archivo: [`n8n/workflow_clasificacion_leads_vip.json`](../n8n/workflow_clasificacion_leads_vip.json) — **24 nodos** (19 funcionales + 5 notas), un solo workflow.

| # | Nodo | Tipo | Qué hace |
|---|---|---|---|
| 1 | **Nuevo Lead Pendiente** | Airtable Trigger | Trigger inteligente: mira solo la vista `Vista Pendientes` y usa el campo `Creado` (Created time) como referencia — dispara únicamente ante leads *nuevos*, nunca ante las actualizaciones que el propio flujo hace más tarde. |
| 2 | **Validar Datos Completos** | IF | Corta el camino infeliz temprano: exige `Nombre` y `Email` no vacíos, y `Presupuesto Estimado` / `Empleados` > 0 **comparados como número**, no como texto. |
| 3 | **Registrar Error - Datos Incompletos** | Airtable (Create en `Errores`) | Deja trazabilidad de qué faltaba. |
| 4 | **Actualizar Lead - Error Datos** | Airtable (Update) | `Estado = Error - Datos Incompletos`. Fin de esa rama. |
| 5 | **Recuperar Criterios VIP** | Airtable (Search) | 📚 **Paso de RAG.** Trae **todas** las filas de la tabla `Criterios VIP` (la base de conocimiento), sin filtro — el filtrado por `Activo` se hace en el nodo siguiente. |
| 6 | **Formatear Criterios** | Code | Junta los N criterios recuperados (descarta los que tengan `Activo = false`) en un solo bloque de texto y lo adjunta al registro del lead, reconstruyéndolo vía `$('Validar Datos Completos').first().json` (el nodo de búsqueda anterior devuelve varios ítems y pierde el lead original). |
| 7 | **Clasificar Lead con IA** | OpenAI (`gpt-4o-mini`) | Prompt de sistema + usuario, **100% dinámico**: el de sistema incluye `{{ $json.criteriosTexto }}` (RAG) y el de usuario las variables del lead. `Max Tokens = 300`, `temperature = 0.3`, salida en JSON. Configurado con **"Continue On Fail" → salida de error**, así un fallo de la API no rompe el workflow. |
| 8 | **Interpretar Respuesta IA** | Code | Toma `message.content` (con *fallbacks* a otras formas de respuesta según versión de n8n) y reproyecta los campos del lead + la clasificación. Detecta si el contenido ya llegó como objeto parseado (algunas versiones de n8n lo hacen así cuando "Output Content as JSON" está activo) antes de intentar `JSON.parse`, para no romper con el error `"[object Object]" is not valid JSON`. También tiene salida de error propia por si la IA no devolviera nada interpretable. |
| 9 | **Registrar Error - Fallo IA** | Airtable (Create en `Errores`) | Recibe **ambas** salidas de error (la de la llamada a OpenAI y la del parseo) y guarda el mensaje real del error. |
| 10 | **Actualizar Lead - Error IA** | Airtable (Update) | `Estado = Error - Fallo IA`. |
| 11 | **Actualizar Lead - Procesado por IA** | Airtable (Update) | Guarda `Clasificación IA`, `Score IA`, `Razonamiento IA`, `Acción Recomendada IA` y pasa `Estado = Procesado por IA`. |
| 12 | **Enviar Aprobación y Esperar** | Gmail (*Send and Wait for Approval*) | **Punto HITL.** Envía un mail con el resumen del lead + el razonamiento de la IA a `Email Vendedor` (dinámico, vía lookup) y **pausa la ejecución** hasta que alguien hace clic en Aprobar/Rechazar. |
| 13 | **¿Aprobado por Humano?** | IF | Lee `data.approved` devuelto por el nodo anterior. |
| 14 | **Actualizar Lead - Aprobado** | Airtable (Update) | `Estado = Aprobado por Humano`. |
| 15 | **¿Es Lead VIP?** | IF | Lee `Clasificación IA` (del nodo 11, vía backreference) y decide qué plantilla de mail recibe el cliente. |
| 16 | **Enviar Email al Cliente VIP** | Gmail (Send) | Versión premium: SLA de 4hs, tono distinto, mención de ejecutivo dedicado. Mismo mapeo de `options.threadId` que la versión estándar. |
| 17 | **Enviar Email al Cliente Estándar** | Gmail (Send) | Plantilla genérica para leads no-VIP. Único punto de contacto con el cliente final en esta rama — **nunca se ejecuta sin el paso 12-13 antes**. |
| 18 | **Guardar Thread ID y Estado Enviado** | Airtable (Update) | Recibe de **cualquiera** de las dos ramas de mail (16 o 17), guarda el `threadId` real que devolvió Gmail y pasa `Estado = Enviado`. |
| 19 | **Actualizar Lead - Rechazado** | Airtable (Update) | Si el vendedor rechaza, `Estado = Rechazado por Humano` y el flujo termina sin contactar al cliente. |

*(Los 5 nodos restantes son notas visuales — Sticky Notes — que marcan en el canvas las zonas de RAG, IA/resiliencia, HITL, diferenciación VIP y errores de datos; no participan en la lógica.)*

### Por qué la clasificación VIP también cambia el mail del cliente
Antes de este agregado, `Clasificación IA` solo afectaba el mail interno de aprobación (nodo 12) — el cliente recibía siempre el mismo texto, fuera VIP o no. El nodo 15 ("¿Es Lead VIP?") lee ese mismo campo ya calculado por la IA y branchea entre dos plantillas de Gmail (16 y 17) que convergen de nuevo en el nodo 18. No agrega ningún campo ni tabla nueva a Airtable — reutiliza `Clasificación IA` y los mismos campos del lead (`Nombre`, `Empresa`, `Mensaje`, `Email`, `Thread ID Gmail`) que ya se leían para el mail estándar.

### RAG: por qué nodos 5 y 6 en vez de escribir los criterios a mano
Antes de este agregado, los criterios de clasificación (presupuesto, tamaño de empresa, cargo) estaban escritos como texto fijo dentro del prompt de sistema. Ahora viven en la tabla `Criterios VIP` y se recuperan en cada ejecución — es decir, el paso de **Retrieval-Augmented Generation** que pide la consigna. Beneficio concreto: para agregar o cambiar una regla de negocio (por ejemplo, activar `Referido Prioritario`) alcanza con editar Airtable; el workflow no se toca. No se agregó manejo de error dedicado a este paso porque lee una tabla interna, propia y de bajo riesgo — distinto del llamado a la API de OpenAI, que sí es obligatorio blindar según la consigna.

### Por qué no hay "hardcodeo"
- El destinatario del HITL sale de `{{ $json['Email Vendedor'][0] }}` (campo *lookup*, no un string fijo).
- Los criterios de clasificación de la IA salen de Airtable (RAG), no están tipeados en el nodo.
- Todo el contenido del prompt de IA y de los dos mails sale de expresiones `{{ $json... }}` sobre los datos reales del lead.
- Los `Base ID` / `Table ID` de Airtable quedan como placeholders (`REEMPLAZAR_...`) para que cada quien los apunte a su propia base — ver §7.

---

## 5. Human-in-the-Loop (HITL)

El nodo **"Enviar Aprobación y Esperar"** (nodo 12) es el corazón del HITL: usa la operación nativa de Gmail *Send and Wait for Approval*, que:

1. Envía el mail de aprobación con dos botones (Aprobar / Rechazar).
2. Pausa la ejecución del workflow (no consume recursos mientras espera).
3. Retoma automáticamente apenas el vendedor hace clic, inyectando `data.approved` (`true`/`false`) en el ítem.

Esto evita el **"efecto metralleta"**: el sistema jamás le escribe al cliente final sin que un humano lo haya validado antes. Si no hay respuesta, el workflow queda pausado (no avanza ni "dispara" nada) — se puede configurar un límite de tiempo de espera desde las opciones del nodo si se quiere un timeout automático.

---

## 6. Salida multicanal (Gmail)

- **Aprobación (interna):** nodo 12, a `Email Vendedor`.
- **Cliente final (externa):** nodo 16 (VIP) o 17 (Estándar) según `Clasificación IA`, a `Email` del lead.
- **Thread ID:** el campo `Thread ID Gmail` en `Leads` arranca vacío. Los nodos 16/17 lo leen para decidir si responden dentro de un hilo existente o arrancan uno nuevo; el nodo 18 guarda el `threadId` real que Gmail devuelve (venga de la rama que venga), así cualquier contacto futuro con ese mismo lead se mantiene ordenado en el mismo hilo.

---

## 7. Puesta en marcha (checklist de configuración)

1. **Airtable:** crear la base y las 4 tablas siguiendo [`esquema_airtable.md`](../airtable/esquema_airtable.md) e importar los CSV en el orden indicado ahí (incluye `CriteriosVIP.csv`, la base de conocimiento del RAG). Reemplazar el email de al menos un vendedor por uno real (para poder recibir y aprobar el HITL en la demo).
2. **Credenciales en n8n:** importar `workflow_clasificacion_leads_vip.json` (Import from File). Abrir cada nodo de Airtable/OpenAI/Gmail y seleccionar tus propias credenciales (por seguridad, las credenciales **nunca** se exportan en el JSON).
3. **Re-seleccionar Base/Tabla:** en cada nodo de Airtable, los campos `Base` y `Tabla` van a mostrar el placeholder `REEMPLAZAR_...` — abrilos y elegí tu base/tabla real desde la lista desplegable (guarda automáticamente el ID correcto).
4. **Vista y campo trigger:** en el nodo "Nuevo Lead Pendiente", confirmá `Trigger Field = Creado`. **Importante:** el filtro por vista no es un campo visible por defecto — desplegá **Additional Fields → + Add Field → View ID** y pegá ahí el ID de la vista `Vista Pendientes` (lo sacás de la URL de Airtable con esa vista abierta: el segmento que arranca con `viw...`). Sin este paso el nodo ignora la vista y sondea **toda la tabla** ordenando por `Creado`, lo que puede traer de vuelta un lead que ya cambió de estado. *(Alternativa/refuerzo: en vez de o además de View ID, podés agregar **Additional Fields → Formula** con `{Estado} = "Pendiente"` — mismo efecto, sin depender de un ID.)*
5. **Modelo de IA:** verificar que el modelo configurado (`gpt-4o-mini`) esté disponible en tu cuenta de OpenAI, o cambiarlo por otro.
6. Activar el workflow (toggle "Active").
7. **Antes de publicar:** para probar manualmente sin activar el workflow, tené en cuenta que "Execute workflow"/"Fetch Test Event" en el nodo trigger puede devolver un resultado cacheado de la sesión del editor en vez de volver a consultar Airtable. Si notás que siempre trae el mismo lead pese a haber cambiado su `Estado`, revisá también que el campo `Creado` en Airtable sea tipo **Created time** y no **Last modified time** (si fuera este último, cada escritura del workflow sobre ese registro lo haría "parecer nuevo" de nuevo, alimentando un bucle).

---

## 8. Test de Estrés — plan de pruebas

> **Completar esta sección con capturas reales luego de correr el flujo.** Checklist de qué capturar: [`screenshots/CHECKLIST.md`](../screenshots/CHECKLIST.md).

Cómo disparar una corrida de prueba: activar el workflow y, en Airtable, pasar el `Estado` de un lead a `Pendiente` (o crear un registro nuevo) — el Trigger Field `Creado` hace que cuente como "nuevo" y dispare. También se puede usar "Test workflow" en n8n con datos anclados (*pinned data*) sobre el nodo trigger.

| # | Lead usado | Escenario | Resultado esperado | Resultado obtenido | Evidencia |
|---|---|---|---|---|---|
| 1 | LEAD-001 | Camino feliz — VIP claro (presupuesto y empresa grandes) | `Estado` termina en `Enviado` (tras aprobar) con `Clasificación IA = VIP` | _completar_ | _completar_ |
| 2 | LEAD-002 | Camino feliz — lead chico | `Clasificación IA = Estándar` o `Descartado` | _completar_ | _completar_ |
| 3 | LEAD-003 | Camino feliz — caso intermedio | Clasificación coherente con el razonamiento de la IA | _completar_ | _completar_ |
| 4 | LEAD-007 | Camino feliz — VIP evidente + rechazo humano | Al **rechazar** en el mail HITL, `Estado = Rechazado por Humano` y el cliente **no** recibe mail | _completar_ | _completar_ |
| 5 | LEAD-008 | Camino feliz — lead chico | Flujo completo sin errores | _completar_ | _completar_ |
| 6 | **LEAD-004** | 🔴 Camino infeliz — falta `Email` | `Estado = Error - Datos Incompletos`, se crea registro en `Errores`, la IA **no** llega a ejecutarse | _completar_ | _completar_ |
| 7 | **LEAD-005** | 🔴 Camino infeliz — falta `Presupuesto Estimado` y `Empleados` | Igual que arriba | _completar_ | _completar_ |
| 8 | **LEAD-006** | 🔴 Camino infeliz — falta `Nombre` | Igual que arriba | _completar_ | _completar_ |

Prueba adicional recomendada de resiliencia de API: renombrar temporalmente la credencial de OpenAI (o poner una API key inválida), disparar un lead con datos completos, y verificar que caiga en la rama **"Error - Fallo IA"** con el mensaje real de la API guardado en `Errores`.

Prueba adicional recomendada de RAG: en la tabla `Criterios VIP`, tildar `Activo` en la fila `Referido Prioritario` y volver a correr un lead con `Fuente = Referido` (ej. LEAD-003 o LEAD-007) — el `Razonamiento IA` debería empezar a mencionar el referido como factor, evidenciando que el criterio se está recuperando en tiempo real y no está fijo en el prompt.

Prueba adicional recomendada de diferenciación VIP: aprobar un lead clasificado `VIP` (ej. LEAD-001 o LEAD-007) y otro clasificado `Estándar` (ej. LEAD-002 u 008), y comparar los dos mails recibidos por el cliente — deberían tener asunto y cuerpo distintos (nodo 16 vs. nodo 17), ambos con el `Thread ID Gmail` correctamente guardado al final.

---

## 9. Check de Seguridad (respuestas)

- **¿Filtro para evitar bucles infinitos?** Sí. El trigger usa el campo `Creado` (Created time) — inmutable una vez creado el registro — como referencia de "novedad", combinado con la vista `Vista Pendientes`. Las actualizaciones que el propio flujo hace sobre `Estado`, `Score IA`, etc. son *updates*, no *creates*, así que nunca re-disparan el trigger. Detalle en [`arquitectura.md`](arquitectura.md#por-qué-estas-decisiones).
- **¿Se comparan tipos de datos correctos en los filtros?** Sí. En "Validar Datos Completos", `Presupuesto Estimado` y `Empleados` se comparan con el operador de tipo **number** (`> 0`), no como texto.
- **¿El prompt de IA es dinámico?** Sí, y no solo con datos del lead: el propio mensaje de sistema se arma con `{{ $json.criteriosTexto }}`, un texto recuperado en tiempo real de la tabla `Criterios VIP` (RAG) — ni los datos del lead ni las reglas de negocio están escritos a mano en el nodo. El mensaje de usuario usa `{{ $json.Nombre }}`, `{{ $json.Empresa }}`, `{{ $json.Cargo }}`, `{{ $json['Presupuesto Estimado'] }}`, `{{ $json.Empleados }}`, `{{ $json.Fuente }}` y `{{ $json.Mensaje }}`.
- **¿Se implementó RAG?** Sí. Los nodos 5-6 ("Recuperar Criterios VIP" → "Formatear Criterios") recuperan la base de conocimiento de Airtable y la inyectan en el prompt antes de generar la clasificación — ver §4.

---

## 10. Entregables

- Diagrama de arquitectura: [`docs/arquitectura.svg`](arquitectura.svg) / [`docs/arquitectura.md`](arquitectura.md)
- Workflow n8n: [`n8n/workflow_clasificacion_leads_vip.json`](../n8n/workflow_clasificacion_leads_vip.json)
- Esquema + CSV de Airtable: [`airtable/`](../airtable/)
- Base de Airtable (modo lectura): `[completar link cuando la base esté publicada]`
- Capturas de evidencia: [`screenshots/`](../screenshots/)
