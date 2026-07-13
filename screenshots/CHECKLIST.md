# Checklist de Capturas de Evidencia

Esta carpeta debe contener las capturas que demuestran que el flujo corrió de verdad. Nombrá los
archivos como se indica abajo (el número al frente define el orden en que van a aparecer al ordenar
la carpeta alfabéticamente).

## Airtable

- [ ] `01-airtable-tabla-leads.png` — Tabla `Leads` completa, mostrando la columna `Estado` con varios valores distintos (Pendiente, Procesado por IA, Enviado, Error...).
- [ ] `02-airtable-tabla-criterios-vip.png` — Tabla `Criterios VIP` con sus filas y la columna `Activo`.
- [ ] `03-airtable-tabla-errores.png` — Tabla `Errores` con al menos un registro generado por una corrida real (no el de ejemplo del CSV).
- [ ] `04-airtable-vista-pendientes.png` — La vista `Vista Pendientes` filtrada.

## n8n — estructura del workflow

- [ ] `05-n8n-canvas-completo.png` — Canvas completo del workflow con los 21 nodos visibles (zoom out / "Fit to screen").
- [ ] `06-n8n-nodo-openai-prompt.png` — El nodo "Clasificar Lead con IA" abierto, mostrando el prompt de sistema con `{{ $json.criteriosTexto }}` y el de usuario con las variables del lead.
- [ ] `07-n8n-nodo-error-handling.png` — El nodo "Clasificar Lead con IA" mostrando la configuración "On Error → Continue Using Error Output".
- [ ] `08-n8n-nodo-hitl.png` — El nodo "Enviar Aprobación y Esperar" abierto, mostrando el destinatario dinámico (`Email Vendedor`).

## Corridas de prueba (5 caminos felices + 3 caminos infelices — ver §8 del PDF)

- [ ] `09-ejecucion-lead001-vip.png` — Panel de ejecución de n8n (Executions) mostrando LEAD-001 corriendo exitosamente hasta el final.
- [ ] `10-ejecucion-lead002.png`
- [ ] `11-ejecucion-lead003.png`
- [ ] `12-ejecucion-lead007-rechazo.png` — Este debe mostrar el camino de **rechazo** humano.
- [ ] `13-ejecucion-lead008.png`
- [ ] `14-ejecucion-lead004-error-datos.png` — Camino infeliz: falta Email.
- [ ] `15-ejecucion-lead005-error-datos.png` — Camino infeliz: falta Presupuesto/Empleados.
- [ ] `16-ejecucion-lead006-error-datos.png` — Camino infeliz: falta Nombre.
- [ ] `17-ejecucion-error-openai.png` — Prueba de resiliencia: credencial de OpenAI inválida a propósito, mostrando la rama "Error - Fallo IA".

## Gmail

- [ ] `18-gmail-mail-aprobacion.png` — El mail de aprobación HITL recibido, con los botones Aprobar/Rechazar visibles.
- [ ] `19-gmail-mail-cliente.png` — El mail final recibido por el cliente (puede ser tu propia casilla de prueba).
- [ ] `20-gmail-thread-id.png` — (Opcional pero recomendado) Dos mails dentro del mismo hilo, mostrando que `Thread ID Gmail` funcionó.

## Notas

- Es preferible **menos capturas pero nítidas y legibles** (texto legible sin necesidad de zoom) que muchas capturas borrosas.
- Cada captura de ejecución debería mostrar el `Estado` final del lead en Airtable al lado (o en una captura aparte), para que quede clara la correlación ejecución → resultado.
- Actualizá la tabla de la sección 8 del PDF (`docs/documentacion_proyecto.md` / `.pdf`) con el resultado real de cada corrida a medida que completás esta checklist.
