---
name: ares-estado
description: Usa esta skill cuando el usuario pregunte cómo va su operación en el bot de WhatsApp en este momento — conversaciones por revisar o sin responder, pagos pendientes, ventas de hoy o si sus bots están conectados y con buena calidad. Es solo lectura, a través del MCP.
---

# Estado de la operación por MCP

Todas las tools de esta skill son de lectura: sirven a cualquier rol y no cambian nada. Para editar flujos usa la skill `ares-flujos`; para análisis de un periodo, `ares-reportes`.

## Qué tool usar

| La persona pregunta por…                        | Tool                           |
| ----------------------------------------------- | ------------------------------ |
| Ventas de hoy                                   | `get_daily_stats`              |
| Pagos por revisar, validados o rechazados       | `get_payments`                 |
| Qué pendientes hay y cuántos son                | `get_attention_queue`          |
| Buscar o filtrar chats (etapa, anuncio, bot)    | `get_conversations`            |
| Si los bots están conectados y su calidad       | `get_whatsapp_instance_status` |
| Qué flujos hay y cuáles están activos           | `list_flows`                   |

## Pendientes (`get_attention_queue`)

- «¿Qué requiere atención del equipo?»: llama `get_attention_queue {}`. `counts` trae `reply`, `payment`, `delivery`, `total` (conversaciones distintas) y `with_team`; son los totales: no hace falta contar filas.
- `reply` = «Te toca»: en revisión y el cliente escribió después de la última vez que una persona atendió. Los envíos automáticos no la apagan, tampoco la entrega tardía de una tarea externa. `payment` = pago por revisar, en cualquier etapa. `delivery` = entrega fallida. `with_team` = en revisión sin «Te toca»: solo sale al pedirlo con `kind` y no suma en `total`.
- Orden: actividad más reciente primero, sin límite de días. Cada fila trae `kinds`, `waiting_since` (desde cuándo espera) y `handoff_reason` (por qué pasó a una persona; la tool explica cada código, `null` = sin motivo).
- Siguiente página: el mismo `kind`, `cursorAt: nextCursor.at` y `cursorId: nextCursor.id`; `nextCursor` `null` = no hay más. `pageSize` de 1 a 50 (por defecto 20).
- Para responder o marcar como atendido, usa la skill `ares-atencion`.

## Conversaciones (`get_conversations`)

- Filtra por `state` con la etapa exacta: `nuevo`, `en_flujo`, `flujo_terminado`, `revision_manual`, `revision_agente`, `en_ai`, `esperando_pago`, `pago_confirmado`, `en_remarketing`.
- Filtros nuevos: `control` (`bot` o `team` = «Tu equipo») y `pending` (`responder`, `revisar_pago`, `entregar`, `algo_fallo`). Cada fila trae además `control`, `progress` (el avance: `nuevo`, `en_flujo`, `esperando_pago`, `pago_confirmado`, `flujo_terminado`), `pendings` e `issue_reason`. `stage` y su filtro `state` siguen funcionando igual.
- `needs_reply` en cada fila = «Te toca». `hasUnread: true` trae los no leídos; `unanswered: true`, los que escribieron en las últimas 24 horas y recibieron menos de dos mensajes después; `paymentReview: true`, los que tienen un pago por revisar.
- «¿A quién no se le entregó?»: `deliveryIssue: "any"` trae solo las conversaciones con una entrega fallida (o un código: `external_task_error`, `external_task_timeout`, `external_task_late` (la tarea pasó el tiempo prometido y el chat sigue esperando), `payment_delivery_failed`, `ai_batch_undelivered`). Cada item trae `deliveryIssue` (`{ code, at, detail }` o `null`). Para ver qué falta de cada tarea externa usa `list_external_tasks` (filtros `open`, `late`, `undelivered`) y `get_external_task`. Es una marca aparte de la etapa: la conversación puede seguir en `en_flujo` o `esperando_pago`.
- Otros filtros: `flowId`, `paid` (`with` o `without` venta), `fromAd` (llegaron por anuncio), `adName`, `search`, `instanceId` (el bot).
- `compact: true` trae filas cortas (contacto, etapa, última actividad y mensaje, no leídos, marcas y motivo): úsalo para repasar muchas.
- Pagina por cursor: la respuesta trae `hasMore` y `nextCursor`; para la siguiente página reenvía sus campos `cursorUpdatedAt` y `cursorId` (`nextCursor` `null` = no hay más). Esta lista no trae total: no lo inventes, di «hay más» o cuenta lo que trajiste.
- `pageSize` por defecto 20: sube el valor si necesitas contar, pero no pidas todo el historial.

## Pagos (`get_payments`)

- `state`: `pending_manual_review` (esperan a una persona), `validated` (venta), `rejected`.
- Filtros: `flowId`, `instanceId`, `from` y `to` (fecha `AAAA-MM-DD`), `phone`, `page` y `pageSize` (máximo 100), `sortBy`, `sortDir`.
- Para repasar o sumar muchos pagos usa `compact: true`: filas cortas, sin imagen ni evaluación del comprobante. Para revisar un pago concreto, pídelo sin `compact`.
- Solo una venta cuenta como ingreso si está `validated`. Un pago sin `amount` no se puede sumar: dilo, no lo cuentes como cero.
- Los montos vienen en la moneda de cada pago; no los sumes entre monedas distintas. Para totales convertidos usa `get_daily_stats` o `get_reports_kpis`.

## Ventas de hoy (`get_daily_stats`)

Devuelve las ventas validadas de hoy en la zona horaria de la organización. Si `fxMissing` nombra una moneda, el total y el promedio salen `null` por falta de tasa: repórtalo así, nunca como 0.

## Bots (`get_whatsapp_instance_status`)

Para saber si pueden enviar basta `compact: true`.

Por cada bot: nombre (`label`), si está activo, su flujo, la calidad (`quality_rating`), el límite de mensajería (`messaging_limit_tier`), cuándo se revisó la calidad y su número. No trae tokens ni secretos.

- Calidad baja o límite bajo: avisa a la persona; puede frenar envíos.
- `quality_checked_at` viejo o vacío: la calidad puede estar desactualizada, dilo.
- Si algo parece caído, esta tool no lo arregla: indica que lo revise en el dashboard (menú Bots).

## Cómo responder

- Empieza por la respuesta («Tienes 3 pagos por revisar») y luego el detalle en una tabla corta.
- Un error o dato desconocido se dice tal cual: «no pude leerlo» o «—», nunca como cero o vacío.
- En el texto para la persona habla siempre de «bots».
- Nunca muestres identificadores internos ni identificadores de WhatsApp: presenta al contacto por su nombre o teléfono.
