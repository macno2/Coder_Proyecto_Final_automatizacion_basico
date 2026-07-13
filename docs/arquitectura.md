# Diagrama de Arquitectura

Versión estática: [`arquitectura.svg`](arquitectura.svg)

Versión Mermaid (se renderiza automáticamente en GitHub):

```mermaid
flowchart TD
    subgraph AIRTABLE["🗄️ AIRTABLE — Memoria del sistema + base de conocimiento"]
        LEADS[("Leads<br/>Estado, Clasificación IA,<br/>Score, Thread ID Gmail")]
        VEND[("Vendedores<br/>Email dinámico para HITL")]
        ERRT[("Errores<br/>Tipo, mensaje, lead vinculado")]
        CRIT[("Criterios VIP<br/>Reglas de negocio activas")]
    end

    TRIG["🟢 Trigger: Nuevo Lead Pendiente<br/><small>Airtable Trigger · vista Pendientes</small>"]
    VAL{"Validar Datos<br/>Completos?"}
    ERR1["⚠️ Error: Datos Incompletos"]
    ERRU1["Estado = Error - Datos Incompletos"]
    RAG1["📚 Recuperar Criterios VIP<br/><small>Airtable Search · base de conocimiento</small>"]
    RAG2["Formatear Criterios<br/><small>Code · junta los criterios activos</small>"]
    IA["🧠 IA: Clasificar Lead<br/><small>OpenAI · prompt dinámico + RAG · máx 300 tokens</small>"]
    ERR2["⚠️ Error: Fallo IA<br/><small>API o respuesta no-JSON</small>"]
    ERRU2["Estado = Error - Fallo IA"]
    PARSE["Interpretar Respuesta IA<br/><small>Code · parsea JSON</small>"]
    PROC["Estado = Procesado por IA<br/><small>+ score, razonamiento, acción</small>"]
    HITL["🧍 HITL: Enviar Aprobación y Esperar<br/><small>Gmail → Email Vendedor (dinámico)</small>"]
    DEC{"¿Aprobado por<br/>Humano?"}
    APR["Estado = Aprobado por Humano"]
    DECVIP{"¿Es Lead VIP?"}
    SENDVIP["📧 Enviar Email al Cliente VIP<br/><small>Gmail · tono premium + SLA 4hs</small>"]
    SENDSTD["📧 Enviar Email al Cliente Estándar<br/><small>Gmail · plantilla genérica</small>"]
    ENV["Guardar Thread ID<br/>Estado = Enviado"]
    REC["Estado = Rechazado por Humano"]

    TRIG --> VAL
    VAL -- "No" --> ERR1 --> ERRU1
    VAL -- "Sí" --> RAG1 --> RAG2 --> IA
    IA -- "falla API" --> ERR2
    IA -- "OK" --> PARSE
    PARSE -- "parseo inválido" --> ERR2
    ERR2 --> ERRU2
    PARSE -- "OK" --> PROC
    PROC --> HITL
    HITL --> DEC
    DEC -- "Aprueba" --> APR --> DECVIP
    DEC -- "Rechaza" --> REC
    DECVIP -- "VIP" --> SENDVIP --> ENV
    DECVIP -- "Estándar" --> SENDSTD --> ENV

    CRIT -.->|RAG: se lee entera| RAG1
    AIRTABLE -.- TRIG
```

## Por qué estas decisiones

- **Trigger = "Record Created" sobre el campo `Creado`** (Created time) + vista `Vista Pendientes`: el disparador solo reacciona a leads *nuevos*. Las escrituras que el propio flujo hace después (Estado, Score IA, etc.) son *actualizaciones*, no *creaciones*, así que nunca se re-disparan a sí mismas → **sin bucle infinito**.
- **RAG antes de generar**: "Recuperar Criterios VIP" trae entera la tabla `Criterios VIP` y "Formatear Criterios" arma con las filas activas un bloque de texto que se inyecta en el prompt de sistema de la IA (`{{ $json.criteriosTexto }}`). La clasificación queda fundamentada en reglas de negocio reales, editables desde Airtable sin tocar el workflow — la esencia de Retrieval-Augmented Generation.
- **Dos rutas de error independientes**: datos incompletos (antes de gastar tokens de IA) y fallo de la API de IA (incluye respuesta no-JSON). Ambas escriben en `Errores` y cortan la ejecución sin romper el workflow completo.
- **Un solo punto HITL**: el envío al cliente final (acción irreversible/crítica) nunca ocurre sin que un humano apruebe explícitamente desde Gmail.
- **La clasificación VIP también se nota del lado del cliente**: tras la aprobación, "¿Es Lead VIP?" reutiliza el campo `Clasificación IA` (ya calculado por la IA) para elegir entre dos plantillas de Gmail. No agrega tablas ni campos nuevos; ambas ramas convergen en el mismo paso de guardado de `Thread ID`.
- **Cero hardcodeo**: el destinatario de la aprobación sale del campo *lookup* `Email Vendedor`; todos los textos de los mails y del prompt de IA (incluidos los criterios de clasificación, ahora recuperados por RAG) se arman con expresiones (`{{ $json... }}`) sobre datos reales, nunca escritos a mano en el nodo.
