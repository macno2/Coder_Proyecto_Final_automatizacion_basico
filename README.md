Link Airtable : https://airtable.com/invite/l?inviteId=invSS3gWz4rzi5ajA&inviteToken=33c83930edc3f5bfc298555971460bba07341efcdb95f5a58a8731ba2a1b0adb&utm_medium=email&utm_source=product_team&utm_content=transactional-alerts

# Clasificación de Leads VIP — Ecosistema de Automatización IA -

Trabajo final del curso de Automatización con n8n. Un solo workflow que dispara, clasifica leads con
IA (usando RAG sobre una base de conocimiento en Airtable), espera aprobación humana (HITL) y le
escribe al cliente por Gmail — todo sin intervención manual salvo el punto de aprobación.

📄 **Documento completo:** [`docs/documentacion_proyecto.pdf`](docs/documentacion_proyecto.pdf) (o la versión fuente en [`docs/documentacion_proyecto.md`](docs/documentacion_proyecto.md))
🗺️ **Diagrama de arquitectura:** [`docs/arquitectura.svg`](docs/arquitectura.svg) · [`docs/arquitectura.md`](docs/arquitectura.md)
⚙️ **Workflow de n8n:** [`n8n/workflow_clasificacion_leads_vip.json`](n8n/workflow_clasificacion_leads_vip.json)
🗄️ **Esquema y CSV de Airtable:** [`airtable/`](airtable/)
🔗 **Base de Airtable (modo lectura):** _[[Link aca ]](https://airtable.com/invite/l?inviteId=invSS3gWz4rzi5ajA&inviteToken=33c83930edc3f5bfc298555971460bba07341efcdb95f5a58a8731ba2a1b0adb&utm_medium=email&utm_source=product_team&utm_content=transactional-alerts)_
📸 **Evidencia de pruebas:** [`screenshots/`](screenshots/) — checklist en [`screenshots/CHECKLIST.md`](screenshots/CHECKLIST.md)


## Stack

n8n (orquestador, un solo workflow) · Airtable (memoria + base de conocimiento para RAG) · OpenAI GPT-4o-mini (clasificación) · Gmail (aprobación HITL + salida al cliente)

## Estructura del repo

```
├── README.md                          este archivo
├── airtable/
│   ├── esquema_airtable.md            diseño completo de las 4 tablas + cómo importar los CSV
│   ├── Vendedores.csv
│   ├── Leads.csv
│   ├── Errores.csv
│   └── CriteriosVIP.csv               base de conocimiento del RAG
├── n8n/
│   └── workflow_clasificacion_leads_vip.json
├── docs/
│   ├── documentacion_proyecto.md/.pdf entrega completa (caso de uso, arquitectura, nodo por nodo, pruebas, seguridad)
│   ├── arquitectura.svg
│   └── arquitectura.md                mismo diagrama en Mermaid
└── screenshots/
    └── CHECKLIST.md                   qué capturar como evidencia
```

## Inicio rápido

1. Importar los 4 CSV de `airtable/` en una base nueva de Airtable siguiendo `airtable/esquema_airtable.md`.
2. Importar `n8n/workflow_clasificacion_leads_vip.json` en n8n y conectar tus propias credenciales (Airtable, OpenAI, Gmail).
3. Seguir la guía de puesta en marcha completa: sección 7 de [`docs/documentacion_proyecto.pdf`](docs/documentacion_proyecto.pdf).

Detalle completo del caso de uso, decisiones de arquitectura, explicación nodo por nodo, plan de pruebas y checklist de seguridad: ver el PDF.
