---
name: ares-tarea-externa-guia
description: Guía completa para integrar el nodo «Tarea externa»: qué envía la plataforma (eventos, cuerpo, cabeceras, firma), qué recibe (tools MCP y respuestas), estados de la tarea y de cada entregable, plazos, avisos, reenvío, entregas parciales, tardías y extras, pedidos múltiples en orden, conteo con el nodo Variables, «Continuar» automático y cambios para nodos existentes.
---

# Guía de integración: nodo «Tarea externa»

Esta guía describe todo lo que ofrece la plataforma para una tarea externa. Qué parte implementar es decisión de cada integrador: lo mínimo es responder el webhook y cerrar la tarea; el resto (entregables, entregas parciales, reenvío, continuación automática) es opcional y se activa en el nodo. Los pasos básicos de subida y cierre también están en la skill `ares-tarea-externa`.

## 1. Qué envía la plataforma

`POST` a la URL del nodo, `Content-Type: application/json`, con estas cabeceras:

- `X-Ares-Task-Id`: el id de la tarea.
- `X-Ares-Signature: t=<unix>,v1=<hex>`: la firma.

Eventos (campo `event`):

- `external_task.created`: la tarea se creó.
- `external_task.reminder`: la misma petición otra vez, con la misma firma y el mismo `X-Ares-Task-Id`, más `items` (`[{ id, state }]`, el estado de cada entregable). Se manda al pasar el tiempo prometido (si lo activaste en el nodo) o cuando una persona pulsa «Reenviar al webhook». Máximo 3 reenvíos por tarea. Trátalo como idempotente: si ya trabajas esa tarea, no la dupliques, solo completa lo que falte.

Cuerpo de `external_task.created`:

| Campo | Qué es |
|-------|--------|
| `event`, `task_id`, `created_at` | Evento, id de la tarea y fecha de creación |
| `promised_at` | Hasta cuándo se prometió al cliente (por `timeout_minutes`) |
| `expires_at` | Compatibilidad: el plazo de la tarea |
| `hard_expires_at` | Límite para entregar: pasado este momento la tarea sale por «Tiempo agotado» |
| `deliverables` | Lista de entregables definidos en el nodo (`[{ id, label, type, required }]`), vacía si no hay |
| `flow {id,name}`, `node_id`, `conversation_id`, `bot_id` | Dónde ocurre |
| `contact {phone}` | El cliente |
| `vars` | Copia de las variables con valor de ESE pedido (las vacías no se envían) |
| `payment {id,amount,currency,validated_at}` o `null` | El último pago validado |

La URL de una foto capturada es pública (no pide sesión) y deja de funcionar unos 3 días después de que la persona la envió: descárgala al recibir el webhook.

Cada envío (creación, reintento automático y recordatorio) deja una nota interna en el chat de la conversación con el resultado, el id de la tarea, el plazo y los datos exactos que viajaron; no incluye la firma ni la ruta de tu URL. Es lo primero que hay que mirar para diagnosticar.

Responde **2xx de inmediato** y trabaja después. Otra respuesta (o un error de red tras un reintento) marca la tarea como fallida. Las claves nuevas (`promised_at`, `hard_expires_at`, `deliverables`) se pueden ignorar sin romper nada.

### Verificar la firma

`v1 = HMAC_SHA256(secreto, "<t>.<cuerpo crudo>")` en hex, con el cuerpo **crudo** sin volver a serializarlo. Rechaza si `t` difiere más de 300 s de tu reloj. El secreto se genera en Ajustes → Integraciones.

```ts
import { createHmac, timingSafeEqual } from "node:crypto";
export function verify(raw: string, header: string, secret: string): boolean {
  const [t, v1] = header.split(",").map((p) => p.split("=")[1] ?? "");
  const want = createHmac("sha256", secret).update(`${t}.${raw}`).digest("hex");
  const ok = v1.length === want.length && timingSafeEqual(Buffer.from(v1), Buffer.from(want));
  return ok && Math.abs(Date.now() / 1000 - Number(t)) < 300;
}
```

## 2. Qué recibe la plataforma (tools MCP, rol `agent`)

- `request_task_upload` / `request_task_uploads`: piden la URL para subir uno o hasta 15 archivos. Haz `PUT` de los bytes con el mismo `Content-Type`; la URL dura 10 minutos.
- `complete_external_task { taskId, outcome, messages?, vars?, errorNote?, continue? }`: cierra la tarea. `outcome` es `ok` o `error`.
- `deliver_external_task_items { taskId, items: [{ itemId, message }], close?, continue? }`: entrega por entregable (1 a 15 por llamada). Cada `message` es un mensaje normal (`text`, `image`, `video`, `audio` o `document` con su `key`).
- `list_external_tasks { filter?, limit?, cursor? }`: tus tareas. `filter`: `open` (por defecto, el chat sigue esperando), `late` (pasaron el tiempo prometido), `undelivered` (con algo sin enviar) o `all`. Responde `{ tasks, nextCursor }`.
- `get_external_task { taskId }`: el detalle de una tarea (sección 3).
- `extend_external_task { taskId, minutes }`: mueve el tiempo prometido (1 a 120 por llamada), nunca más allá del límite para entregar.
- `retry_external_task_delivery { taskId }`: reintenta lo que no llegó de una tarea ya cerrada o vencida (es el botón «Reintentar» del panel, con las mismas reglas). Reenvía solo lo que falta, uno por vez, sin duplicar lo ya enviado y sin los entregables `doubtful`. Una petición por tarea cada 60 s. Respuesta `status`: `queued` (con `messages`; sigue el avance con `get_external_task`), `too_soon` (con `retryAfterSeconds`), `nothing_to_retry`, `still_delivering` o `already_running` (espera), `needs_confirmation` (solo quedan `doubtful`: una persona decide), `files_expired`, `not_retryable`, o el motivo por el que el bot no puede enviar (`bot_paused`, `org_suspended`, `plan_disabled`, `banned_permanent`, `banned_temp`, `restricted_new_chat`).
- `get_whatsapp_instance_status {}`: cada bot trae `connection_status` (`connected` o `disconnected`), `bot_mode`, `can_send` y, si es false, `send_block` y `blocked_until`. Cruza su `id` con el `botId` de `list_external_tasks` y `get_external_task` para saber si conviene reintentar ya. Con la línea desconectada el envío no falla: queda en espera y sigue solo al reconectar.

Respuestas de `deliver_external_task_items`: `status` es `accepted` (se envió lo entregado), `partial` (faltan entregables requeridos), `delivered_late` (la tarea ya había vencido y se entregó directo al chat), `already_delivered` (ese entregable ya estaba enviado: repetir no duplica) o `rejected` (con `reason`). Trae además `items` con el estado de cada entregable.

## 3. Estados

**De la tarea** (`status`): `pending` (el chat espera en el nodo), `completed` (cerrada con `ok`), `failed` (cerrada con error o fallida) y `timed_out` (llegó al límite para entregar). `waiting` es verdadero mientras está `pending`.

**De cada entregable** (`state`), según sus mensajes:

| Estado | Significa |
|--------|-----------|
| `pending` | Todavía no llegó nada |
| `uploaded` | Llegó, aún no se envía al cliente |
| `sending` | Se está enviando |
| `sent` | Enviado al cliente |
| `failed` | El envío fue rechazado |
| `doubtful` | No se sabe si llegó. No lo repitas: una persona lo decide |

`get_external_task` devuelve: `taskId`, `conversationId`, `flowName`, `nodeId`, `status`, `waiting`, `createdAt`, `promisedAt`, `expiresAt` (el límite), `payment`, `items` (cada uno con `id`, `label`, `type`, `required`, `extra`, `state`, `deliveredAt`), `notes` (lo que el cliente escribió mientras esperaba), `webhook { status, resendCount, resentAt }`, `acceptsDelivery`, `reason` (por qué no acepta entregas, si aplica) y `continuation` (sección 8).

`acceptsDelivery` es verdadero si la tarea no falló, falta algún entregable requerido y (sigue pendiente o el pedido está pagado y tiene menos de 7 días). Un pedido pagado e incompleto nunca se descarta.

## 4. Plazos

Hay dos, y los dos cuentan desde que se crea la tarea:

- **Prometido** (`timeout_minutes`, 1 a 240, por defecto 10): lo que se le dice al cliente. Pasarlo NO saca al chat del nodo.
- **Límite para entregar** (`hard_limit_hours`, 1 a 48, por defecto 24; debe ser mayor que el prometido): hasta aquí el chat espera. Al llegar sale por «Tiempo agotado».

`extend_external_task` mueve el prometido. Si necesitas más tiempo antes de que pase, amplíalo; si ya pasó, igual puedes entregar hasta el límite.

## 5. Avisos al cliente y al equipo

Todo se configura en el nodo y es opcional:

- **Cliente, al pasar el prometido** (`customer_notice_on_promised`, activo por defecto): una vez, el texto de `busy_late_message`. Por defecto: «Tu pedido está tardando un poco más de lo normal. Ya lo estamos revisando y te lo enviamos en cuanto esté listo.» Ningún texto por defecto promete el pedido siguiente.
- **Cliente que escribe mientras espera**: recibe un aviso corto, como máximo uno cada 30 minutos. Sus mensajes quedan en las `notes` de la tarea.
- **Equipo, tras N mensajes del cliente** (`team_alert_after_messages`, 1 a 10, por defecto 3) y **al pasar el prometido** (`team_alert_on_promised`, activo por defecto): la conversación aparece en «Te toca» con el motivo «Tarda más de lo prometido» (`external_task_late`). El chat no sale del nodo.
- **Reenvío al webhook al pasar el prometido** (`webhook_resend_on_promised`, apagado por defecto): manda `external_task.reminder`.

## 6. Entregables, parciales, tardías y extras

**Manifiesto.** En el nodo puedes listar hasta 15 entregables `{ id, label, type, required }` (`id` en minúsculas, números y `_`, hasta 40; `label` de 1 a 80; `type` es `image`, `video`, `audio`, `document` o `text`; `required` por defecto sí). Con manifiesto, la plataforma sabe qué falta y te lo dice.

**Parciales.** Entrega cada pieza cuando esté lista con `deliver_external_task_items`. Lo enviado no se repite. La tarea sigue esperando hasta que lleguen todos los requeridos.

**Extras.** Un `itemId` que no está en el manifiesto se acepta y queda marcado como extra (por ejemplo, un archivo adicional que decidas mandar).

**Tardías.** Si la tarea ya salió por «Tiempo agotado» pero el pedido está pagado e incompleto, sigues pudiendo entregar (`acceptsDelivery`). Los mensajes van directo al chat y la respuesta es `delivered_late`. Sube con `request_conversation_upload` (valen también los archivos ya subidos para la tarea). Si falla a mitad, repite la llamada con la misma lista: continúa donde quedó. Si algún mensaje queda «por confirmar», no lo repitas.

**Idempotencia.** El primer cierre gana: repetir `complete_external_task` devuelve `already_completed`; repetir un entregable ya enviado devuelve `already_delivered`. Si una respuesta dice «Inténtalo de nuevo», repite la misma llamada.

## 7. Errores y topes

- Hasta 15 archivos y 15 mensajes por llamada. Texto ≤ 4096, `caption` ≤ 1024, `filename` ≤ 200. Hasta 20 `vars` (nombre `^[a-z][a-z0-9_]{0,39}$`, valor ≤ 1000). `errorNote` ≤ 500.
- Imagen jpeg, png o webp: 10 MB. Video mp4: 50 MB (16 MB en un bot de Meta Cloud). Audio mpeg, ogg o mp4: 16 MB. Documento pdf: 50 MB. El contenido real se comprueba contra su `mimeType`.
- Los archivos subidos duran 5 días.
- Si la conversación ya avanzó (la tomó una persona, cambió de flujo), la respuesta es `discarded`: usa `send_message` si aún quieres escribirle.
- Si no puedes producir el pedido, cierra con `outcome: "error"` y una `errorNote` clara: el flujo sale por «Error».
- Si falla el envío de lo que entregaste, el chat queda con entrega fallida: reintenta con `retry_external_task_delivery` (revisa antes `can_send` del bot) y no lo regeneres ni lo mandes a mano. Un entregable `doubtful` lo decide una persona.
- Reenvío al webhook: máximo 3 por tarea; después responde `not_allowed`. Un reenvío puede responder `failed` si tu servidor no contesta 2xx.

## 8. «Continuar» automático tras una entrega tardía

Cuando una entrega tardía queda COMPLETA (todos los requeridos enviados; sin manifiesto, todos los mensajes), la plataforma intenta continuar el flujo sola: recorre la salida «Listo» una vez, con las variables de esa tarea. Así el flujo sigue como si hubiera llegado a tiempo.

- Se intenta si el nodo tiene `continue_on_late_delivery` activo (por defecto sí) y no mandaste `continue: "never"`. `continue: "auto"` (por defecto) significa «lo que diga el nodo».
- Solo continúa cuando es seguro. Si no, la respuesta trae `continuation: { status: "skipped", reason }` y no se envía nada.
- Continúa una sola vez por tarea: llamar dos veces devuelve el estado guardado, nunca duplica.

Respuesta `continuation.status`: `continued` (ya se envió lo que sigue), `queued` (la continuación está en curso), `skipped` (no era seguro, con motivo) y `failed` (falló).

Motivos de `skipped`:

| `reason` | Qué pasó | Qué hacer |
|----------|----------|-----------|
| `not_ready` | La entrega no está completa | Entrega lo que falta y vuelve a llamar |
| `client_moved_on` | La tarea fue reemplazada por una más nueva, o el chat tiene otra pregunta, espera o tarea pendiente | No hace falta continuar; si aún corresponde, una persona lo decide |
| `human_attention` | El chat está en revisión o lo atiende una persona | Espera a que termine y vuelve a llamar con `continue: "auto"` |
| `window_expired` | Pasó la ventana de 24 h para escribir al cliente | Una persona decide cómo contactarlo |
| `channel_blocked` / `bot_muted` | El bot no puede enviar ahora | Corrige el bot y vuelve a llamar |
| `already_continued` | Ya continuó antes | Nada |

Un `skipped` deja una nota y el chat en «Te toca» con el motivo (`continuation_skipped`). Cuando cambie el estado, vuelve a llamar con `continue: "auto"` o usa `continue_flow` (consulta antes `get_resume_options`).

Si falla ANTES de enviar algo, la plataforma reintenta sola 3 veces (a 1, 5 y 15 minutos). Si se agotan, o si falla DESPUÉS de enviar algo (nunca se repite), queda `continuation.status = "failed"` y una persona recibe «Te toca» con el motivo `continuation_failed`. `get_external_task` devuelve `continuation` en cualquier momento.

## 9. Pedidos múltiples: siempre EN ORDEN

Un chat tiene como mucho una tarea pendiente y espera en el nodo hasta que se entrega el pedido actual (o llega al límite). Solo entonces se pide o procesa el siguiente. Dos casos:

- **Un pago para varios pedidos**: el cliente paga una vez y pide uno por uno; cada pedido es su propia tarea.
- **Pedidos que se pagan uno por uno**: paga el primero, después manda el segundo, y así.

Cada tarea guarda su copia de variables al crearse (`vars` en el webhook). La entrega y «Continuar» usan esa copia, no las variables vivas del chat, así un pedido no pisa los datos del anterior. Mientras una tarea está pendiente ninguna ruta automática escribe variables del chat. La plataforma nunca promete el pedido siguiente antes de entregar el anterior.

### Conteo con el nodo Variables

La plataforma no cuenta pedidos: lo hace el flujo con el nodo Variables (`set_vars`). Patrón recomendado (precios de ejemplo: primer pedido 10, cada adicional 8, moneda USD):

1. Tras validar el pago: `cupos = MAX(1; 1 + ENTERO((pago.total_validado.USD - 10) / 8))`. Cuenta todo lo validado, sirve para uno o varios pagos. Después, `clear` de las variables del pedido.
2. Tras confirmar los datos: `pedidos = 0` con `only_if_empty`, y `n_pedido = var.pedidos + 1`.
3. Nodo «Tarea externa» → salida `ok` (con o sin pausa) → Variables: `pedidos = MAX(var.pedidos; var.n_pedido)`. Cuenta solo lo entregado; repetirlo no cuenta dos veces.
4. Condición `var.pedidos < {{var.cupos}}`: si se cumple, `clear` de las variables del pedido, aviso «tu pago también cubre otro pedido» y vuelta a pedir los datos (ciclo). Si no (`fallback`), ofrece otro pago: al validarse sube `cupos`.
5. `error` y `timeout`, y los errores de Variables, van a un traspaso a una persona.

Para que `pedidos` avance, la salida «Listo» debe recorrerse una vez por pedido. Por eso una entrega tardía completa continúa sola (sección 8): sin eso `pedidos` no avanzaría y el ciclo se detendría.

## 10. Cambios para nodos existentes

Los campos nuevos son opcionales: un nodo sin tocar sigue funcionando. Dos comportamientos cambian aun así:

1. **Salen por «Tiempo agotado» a las 24 h, no a los `timeout_minutes`.** Pasado el tiempo prometido el chat sigue esperando; el cliente recibe un aviso una vez y el equipo ve «Te toca». Para otro límite, fija `hard_limit_hours`.
2. **Una entrega tardía completa continúa sola** por «Listo» cuando es seguro. Para desactivarlo, apaga `continue_on_late_delivery` en el nodo (o manda `continue: "never"` en la llamada); entonces solo continúa una persona con «Continuar flujo» o `continue_flow`.

Revisa que tu flujo tolere ambos antes de publicar cambios.

## 11. Qué implementar

- **Mínimo**: verificar la firma, responder 2xx, subir archivos y llamar `complete_external_task`.
- **Recomendado**: declarar entregables en el nodo, entregar por pieza con `deliver_external_task_items` y revisar `list_external_tasks` con `filter: "late"` o `"undelivered"` para encontrar lo que falta.
- **Opcional**: tratar `external_task.reminder`, leer `notes` para saber qué preguntó el cliente, y dejar que la continuación automática avance el flujo.
