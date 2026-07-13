
link airtable :https://airtable.com/invite/l?inviteId=invSS3gWz4rzi5ajA&inviteToken=33c83930edc3f5bfc298555971460bba07341efcdb95f5a58a8731ba2a1b0adb&utm_medium=email&utm_source=product_team&utm_content=transactional-alerts

# Esquema de Airtable — Clasificación de Leads VIP

Base sugerida: **CRM Leads VIP**

La base tiene 4 tablas. Tres relacionadas entre sí para que ningún dato quede aislado —
`Leads` ⇄ `Vendedores` (quién atiende cada lead) y `Leads` ⇄ `Errores` (trazabilidad de fallos) — más
`Criterios VIP`, que **no** se relaciona por link sino que actúa como base de conocimiento para el
paso de **RAG** (Retrieval-Augmented Generation): n8n la lee entera antes de llamar a la IA y le
inyecta esas reglas de negocio al prompt, en vez de tenerlas escritas a mano dentro del nodo.

> 📌 **RAG vs. relaciones — no es lo mismo**: las relaciones (`Vendedor Asignado`, `Errores`) son vínculos
> de base de datos que usa n8n para *rutear* (a quién avisar) y *auditar* (qué falló). El RAG es distinto:
> es el paso donde el flujo **recupera** contenido de Airtable y se lo pasa al modelo de OpenAI **antes de generar**
> la clasificación, para fundamentar su respuesta en reglas reales y editables — ver tabla `Criterios VIP` abajo.

---

## 1. Tabla `Vendedores`

| Campo | Tipo Airtable | Notas |
|---|---|---|
| **Nombre** | Single line text (campo primario) | Nombre del vendedor/a |
| **Email** | Email | Recibe las notificaciones de aprobación (HITL) de los leads que tiene asignados |
| **Rol** | Single select: `Gerente Comercial`, `Ejecutivo de Ventas` | |
| **Leads Asignados** | Link to another record (automático) | Se crea solo al vincular desde `Leads.Vendedor Asignado` |

> ⚠️ **Antes de probar el flujo**: reemplazá el email de "Ana Gómez" (o el vendedor que uses en tus pruebas) por tu propio correo real. El nodo de aprobación (HITL) le va a escribir a ese email dinámicamente — necesitás poder recibirlo y hacer clic en Aprobar/Rechazar durante la demo.

---

## 2. Tabla `Leads`

| Campo | Tipo Airtable | Notas |
|---|---|---|
| **Lead ID** | Single line text (campo primario) | Ej: `LEAD-001`. Identificador legible usado para relacionar con `Errores` |
| **Nombre** | Single line text | |
| **Email** | Email | Destino final del correo del cliente |
| **Empresa** | Single line text | |
| **Cargo** | Single line text | |
| **Presupuesto Estimado** | **Number** (entero) | Usado por la IA y por el filtro de datos completos. Debe ser Number, no texto |
| **Empleados** | **Number** (entero) | Tamaño de la empresa |
| **Mensaje** | Long text | Consulta original del lead |
| **Fuente** | Single select: `Sitio Web`, `LinkedIn`, `Referido`, `Evento`, `Llamada Fria` | |
| **Estado** | Single select: `Pendiente`, `Procesado por IA`, `Aprobado por Humano`, `Rechazado por Humano`, `Enviado`, `Error - Datos Incompletos`, `Error - Fallo IA` | Campo de estado obligatorio que gobierna el trigger |
| **Clasificacion IA** | Single select: `VIP`, `Estandar`, `Descartado` | Lo completa n8n |
| **Score IA** | Number (0-100) | Lo completa n8n |
| **Razonamiento IA** | Long text | Lo completa n8n |
| **Accion Recomendada IA** | Single line text | Lo completa n8n |
| **Fecha Ingreso** | Date | |
| **Creado** | **Created time** (automático) | Campo de sistema. Es el "Trigger Field" que usa el Airtable Trigger de n8n — **no lo edites a mano** |
| **Thread ID Gmail** | Single line text | Lo completa n8n tras el primer envío, para mantener el hilo de conversación |
| **Vendedor Asignado** | Link to another record → `Vendedores` | |
| **Email Vendedor** | **Lookup** de `Vendedor Asignado` → campo `Email` | Este es el campo que usa n8n para saber a quién mandarle el mail de aprobación, sin hardcodear ningún correo |
| **Errores** | Link to another record (automático) | Se crea solo al vincular desde `Errores.Lead` |

### Vista requerida: `Vista Pendientes`
Creá una vista (Grid) filtrada por `Estado` = `Pendiente`. El nodo **Airtable Trigger** de n8n va a mirar solo esta vista, así nunca vuelve a procesar leads ya trabajados (evita bucles y consumo innecesario de operaciones).

> 🔒 **Por qué no hay bucle infinito**: el trigger está configurado en modo **"Record Created"** (no "Record Updated") sobre el campo `Creado`. Esto significa que dispara únicamente cuando **nace** un registro nuevo en la vista `Vista Pendientes`. Cuando el propio flujo más tarde actualiza `Estado`, `Score IA`, etc. sobre ese mismo registro, esa escritura es una *actualización*, no una *creación* — el trigger la ignora. Sumado a que el flujo siempre saca al lead de `Estado = Pendiente` (lo manda a `Procesado por IA`, `Error...`, etc.), el registro además desaparece de la vista. Doble seguro contra bucles.

---

## 3. Tabla `Errores`

| Campo | Tipo Airtable | Notas |
|---|---|---|
| **Error ID** | Single line text (campo primario) | Ej: `ERR-001` |
| **Lead** | Link to another record → `Leads` | |
| **Tipo de Error** | Single select: `Datos Incompletos`, `Fallo API OpenAI`, `Fallo API Gmail`, `Otro` | |
| **Mensaje de Error** | Long text | Detalle técnico del error devuelto por la API |
| **Fecha** | Date | |
| **Resuelto** | Checkbox | |

---

## 4. Tabla `Criterios VIP` (base de conocimiento — fuente del RAG)

| Campo | Tipo Airtable | Notas |
|---|---|---|
| **Criterio** | Single line text (campo primario) | Nombre corto de la regla, ej: `Presupuesto Alto` |
| **Descripcion** | Long text | El texto exacto que se le inyecta a la IA |
| **Activo** | Checkbox | Permite desactivar un criterio sin borrarlo. `Formatear Criterios` en n8n descarta los que estén destildados |

Esta tabla **no lleva ningún campo Link** — n8n la trae completa (solo los `Activo`) en cada ejecución y arma con ella un bloque de texto que reemplaza a los criterios que antes estaban escritos a mano en el prompt de sistema. Cambiar o agregar una fila acá cambia el criterio de clasificación de la IA **sin tocar el workflow**.

El CSV de ejemplo ([`CriteriosVIP.csv`](CriteriosVIP.csv)) trae 4 criterios activos y uno inactivo (`Referido Prioritario`) para poder demostrar el toggle durante la demo: si lo tildás como `Activo` y volvés a correr un lead, el razonamiento de la IA debería empezar a mencionar el referido como factor.

---

## 5. Cómo importar los CSV (paso a paso)

Airtable **no crea automáticamente campos de tipo "Link to another record" ni "Single select" al importar un CSV** — los crea como texto plano. Por eso el orden y estos pasos importan:

1. **Creá la tabla `Vendedores`** e importá [`Vendedores.csv`](Vendedores.csv). Verificá que Airtable proponga `Single select` para "Rol" (si no, cambialo manualmente) y cambiá "Email" a tipo **Email**.
2. **Creá la tabla `Leads`** e importá [`Leads.csv`](Leads.csv). Después de importar, ajustá manualmente los tipos de campo:
   - `Presupuesto Estimado`, `Empleados`, `Score IA` → **Number**
   - `Fuente`, `Estado`, `Clasificacion IA` → **Single select** (Airtable suele sugerirlo solo; si no, elegilo vos)
   - `Fecha Ingreso` → **Date**
   - `Email` → **Email**
3. Convertí el campo `Vendedor Asignado` (que quedó como texto: "Ana Gómez", "Luis Fernández", etc.) a tipo **Link to another record → Vendedores**. Airtable va a matchear automáticamente el texto contra el campo primario de `Vendedores` y crear los vínculos solo.
4. Creá el campo **Email Vendedor** como **Lookup**: `Vendedor Asignado` → `Email`.
5. Creá la vista **Vista Pendientes** filtrada por `Estado = Pendiente`.
6. **Creá la tabla `Errores`** e importá [`Errores.csv`](Errores.csv). Convertí el campo `Lead` (texto "LEAD-010") a **Link to another record → Leads** de la misma manera que en el paso 3. Cambiá `Tipo de Error` a **Single select**, `Fecha` a **Date** y `Resuelto` a **Checkbox**.
7. **Creá la tabla `Criterios VIP`** e importá [`CriteriosVIP.csv`](CriteriosVIP.csv). Cambiá `Activo` a tipo **Checkbox**. Esta tabla no tiene links, es autónoma.

## 6. Casos de prueba incluidos en los CSV

| Lead ID | Escenario | Resultado esperado |
|---|---|---|
| LEAD-001, 003, 007 | Datos completos, distintos tamaños de empresa/presupuesto | La IA clasifica VIP / Estándar según score |
| LEAD-002, 008 | Datos completos, lead chico | Clasifica como Estándar/Descartado |
| **LEAD-004** | **Sin Email** | Camino infeliz → `Estado = Error - Datos Incompletos`, se crea registro en `Errores` |
| **LEAD-005** | **Sin Presupuesto ni Empleados** | Camino infeliz → error de datos incompletos |
| **LEAD-006** | **Sin Nombre** | Camino infeliz → error de datos incompletos |
| LEAD-009 | Ya procesado (ejemplo estático) | Muestra cómo se ve un registro finalizado (`Enviado`) |
| LEAD-010 | Ya rechazado (ejemplo estático) | Muestra cómo se ve un registro rechazado por el humano, más su error histórico en `Errores` (ERR-001) |
