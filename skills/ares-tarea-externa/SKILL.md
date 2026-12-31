---
name: ares-tarea-externa
description: Usa esta skill cuando tu servidor o agente reciba un webhook «external_task.created» de la plataforma y deba producir archivos (video, PDF, imagen, audio) para una conversación. Explica cómo verificar la firma, cómo subir los archivos y cómo cerrar la tarea por MCP, con topes y casos de error.
---

# Tarea externa: lo que debes hacer cuando llega el webhook

El nodo «Tarea externa» de un flujo llama a tu servidor y deja la conversación esperando. Tú produces lo pedido (por ejemplo un video), lo subes y cierras la tarea por MCP. La plataforma envía lo subido a la persona y el flujo sigue.

Esta skill es el resumen operativo. La guía completa (plazos, avisos, entregables por pieza, tardías, pedidos en orden, «Continuar» automático) está en la skill `ares-tarea-externa-guia`.

## 1. Qué llega

`POST` a la URL del nodo, `Content-Type: application/json`, con las cabeceras `X-Ares-Task-Id` y `X-Ares-Signature: t=<unix>,v1=<hex>`.

Cuerpo: `event` (`external_task.created`), `task_id`, `created_at`, `expires_at`, `flow {id,name}`, `node_id`, `conversation_id`, `bot_id`, `contact {phone}`, `vars` (variables con valor: de «Capturar datos», «Opciones» con respuesta guardada y «Generar con IA»; las vacías no se envían) y `payment {id,amount,currency,validated_at}` o `null`.

La URL de una foto capturada es pública (no pide sesión) y deja de funcionar unos 3 días después de que la persona la envió: descárgala al recibir el webhook.

Responde **2xx de inmediato** y trabaja después. Cualquier otra respuesta (o un error de red tras un reintento) marca la tarea como fallida y el flujo sale por «error». Si ya recibiste ese `task_id`, ignóralo.

## 2. Verifica la firma

`v1 = HMAC_SHA256(secreto, "<t>.<cuerpo crudo>")` en hex. Usa el cuerpo **crudo**, sin volver a serializarlo. Rechaza si `t` difiere más de 300 s de tu reloj. El secreto se genera en Ajustes → Integraciones (se muestra una sola vez).

```ts
import { createHmac, timingSafeEqual } from "node:crypto";
export function verify(raw: string, header: string, secret: string): boolean {
  const [t, v1] = header.split(",").map((p) => p.split("=")[1] ?? "");
  const want = createHmac("sha256", secret).update(`${t}.${raw}`).digest("hex");
  const ok = v1.length === want.length && timingSafeEqual(Buffer.from(v1), Buffer.from(want));
  return ok && Math.abs(Date.now() / 1000 - Number(t)) < 300;
}
```

```python
import hmac, hashlib, time
def verify(raw: bytes, header: str, secret: str) -> bool:
    parts = dict(p.split("=", 1) for p in header.split(","))
    t, v1 = parts.get("t", ""), parts.get("v1", "")
    want = hmac.new(secret.encode(), t.encode() + b"." + raw, hashlib.sha256).hexdigest()
    return hmac.compare_digest(v1, want) and abs(time.time() - int(t)) < 300
```

## 3. Orden de llamadas (tools MCP, rol `agent`)

1. Por **cada archivo**: `request_task_upload` con `{ taskId, filename, mimeType, sizeBytes }`. Devuelve `{ key, uploadUrl, headers, expiresInSeconds }`. Con varios archivos usa `request_task_uploads` y pide hasta 15 de una vez.
2. `PUT` de los bytes a `uploadUrl` con el **mismo** `Content-Type` que declaraste. La URL dura 10 minutos.
3. Una sola vez: `complete_external_task` con `{ taskId, outcome, messages?, vars?, errorNote? }`.

`outcome` es `ok` o `error`. Cada elemento de `messages` es `{ type: "text", text }` o `{ type: "image" | "video" | "audio" | "document", key, caption?, filename? }`, donde `key` es la recibida al pedir la subida. `messages` solo se acepta con `ok`.

Ejemplo de cierre correcto: sube un mp4, luego `complete_external_task` con `outcome: "ok"`, un mensaje de video con su `key` y `caption`, y `vars` si el flujo debe usar un dato nuevo.

## 4. Topes

- Hasta 15 archivos distintos y 15 mensajes por cierre. Texto ≤ 4096, `caption` ≤ 1024, `filename` ≤ 200.
- Hasta 20 `vars`: nombre `^[a-z][a-z0-9_]{0,39}$`, valor ≤ 1000. `errorNote` ≤ 500.
- Imagen jpeg, png o webp: 10 MB. Video mp4 (no QuickTime): 50 MB. Audio mpeg, ogg o mp4: 16 MB. Documento pdf: 50 MB.
- En un bot de Meta Cloud el video no puede pasar de 16 MB.
- El tipo y el contenido real se comprueban: un archivo con firma distinta a su `mimeType` se rechaza.

Si un archivo falla en `complete_external_task`, la respuesta indica el índice del mensaje; se borra solo ese archivo y la tarea sigue pendiente: súbelo de nuevo y cierra otra vez.

## 5. Vencimiento y errores

- La tarea tiene dos plazos: el prometido (`promised_at`, por defecto 10 minutos; el nodo admite de 1 a 240) y el límite para entregar (`hard_expires_at`, por defecto 24 horas; hasta 48). Pasado el prometido el chat sigue esperando, el cliente recibe un aviso y el equipo ve «Te toca»; solo al llegar al límite el flujo sale por «timeout».
- Si vas a tardar más, antes de que venza llama a `extend_external_task` con `{ taskId, minutes }` (1 a 120 por llamada). Solo mueve el prometido: no puede pasar del límite para entregar.
- **Entrega tardía:** cuando la tarea ya salió por «timeout», `complete_external_task` con `outcome: "ok"` y `messages` los envía directo al chat, sin reanudar el flujo, quita la marca de entrega fallida y responde `delivered_late`. Sube los archivos con `request_conversation_upload` (valen también los ya subidos para la tarea). Si falla a mitad, repite la llamada con la **misma** lista: continúa donde quedó. Si responde «por confirmar» (un mensaje pudo haber salido), **no** repitas: una persona lo decide con «Reintentar». Cuenta como envío automático: no saca el chat de «Te toca». Si la entrega queda completa, la plataforma continúa el flujo sola por «ok» cuando es seguro; la respuesta trae `continuation` y puedes pasar `continue: "never"` para evitarlo. Sin mensajes, con `error`, o justo al vencer (antes de que la plataforma cierre la tarea), responde «La tarea venció».
- Si la conversación ya avanzó (la tomó una persona, cambió de flujo o se reinició), `complete_external_task` responde `discarded`: nada se entregará. Si aún quieres escribirle a la persona, usa `send_message` (funciona en cualquier etapa) y luego `clear_delivery_issue`.
- Si no puedes producir el resultado, cierra con `outcome: "error"` y una `errorNote` breve y clara: el flujo sale por «error» y la nota queda para el equipo.
- Las salidas del nodo hablan de la **creación**: «ok» es todo creado y enviado, «error» es que no se pudo crear y «timeout» que no se creó a tiempo. Si falla el **envío** de lo que entregaste, el flujo no sigue ninguna salida: el chat queda con entrega fallida (`external_task_error`), pasa a una persona y ella usa «Reintentar». No lo regeneres ni lo mandes con `send_message`.
- `complete_external_task` es **idempotente**: el primer cierre gana y repetirlo devuelve `already_completed` sin efecto; `discarded` significa que la conversación ya no espera la tarea. Si responde «Inténtalo de nuevo», repite la misma llamada sin miedo.

Si la tarea vence o cierras con error, la conversación queda marcada (`deliveryIssue` = `external_task_timeout` o `external_task_error`). Para encontrar a quién no se le entregó, usa `get_conversations` con `deliveryIssue: "any"`. Cuando ya se lo entregaste con `send_message` (o decides no hacerlo), llama a `clear_delivery_issue { conversationId }` (rol agente o superior) para quitar la marca y que la lista siga siendo una lista de pendientes.

## 6. Entregar por pieza y revisar lo pendiente

Con `deliver_external_task_items` entregas por entregable (parcial, tardía o extra) y la respuesta dice el estado de cada uno. `list_external_tasks` (`open`, `late`, `undelivered`, `all`) y `get_external_task` muestran qué llegó y qué falta, las notas del cliente y los reenvíos al webhook. Si recibes `external_task.reminder`, es la misma petición con `items`: no la dupliques. Si algo no llegó, `retry_external_task_delivery { taskId }` lo reintenta (una vez por minuto por tarea, sin duplicar ni tocar lo `doubtful`); antes mira `can_send` del bot en `get_whatsapp_instance_status`, que se cruza con el `botId` de la tarea.

## 7. Archivos

Los archivos subidos viven 5 días y solo sirven para esa tarea. No uses la galería de medios: no hace falta y no se mezcla con este flujo. Nunca guardes ni registres las URLs firmadas.
