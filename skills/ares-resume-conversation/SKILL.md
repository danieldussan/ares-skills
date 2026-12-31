---
name: ares-resume-conversation
description: Usa esta skill cuando debas retomar el flujo de una conversación que quedó detenida o a la que el cliente no recibió lo que seguía (bot caído, mensaje no entregado, pago validado fuera de la plataforma). Explica cómo usar get_resume_options y continue_flow, qué mostrar a la persona antes de enviar y los casos límite.
---

# Retomar el flujo de una conversación

`continue_flow` envía mensajes REALES al cliente desde un nodo del flujo. Es una tool crítica: no tiene bloqueos por cobro abierto, tarea pendiente ni pago en revisión, igual que el botón del dashboard. A veces el bot falla o el pago se validó en otro lado, y reenviar desde un nodo es el arreglo. Por eso la responsabilidad es de la persona: tu trabajo es MOSTRARLE qué se envió y qué no, y dejar que decida.

## Procedimiento

1. Llama SIEMPRE `get_resume_options` y `get_conversation_messages` (últimos primero; ambas aceptan `compact: true`). Evalúa solo los chats que de verdad vas a retomar: para filtrar muchos usa `get_conversations` con `compact: true` (`progress` y `pendings`). Lo que el cliente REALMENTE recibió manda sobre el recorrido: el recorrido puede faltar o no anotar el primer nodo de un arranque manual.
2. Muestra a la persona, en pocas líneas: dónde está el cliente, qué mensajes ya recibió, qué enviaría cada opción (`sends.texts`, cuántos mensajes, pausas, pasos automáticos y dónde se detiene), qué repetiría (`repeats`) y los avisos de la situación: `pendingTasks`, `paymentsToReview`, `pendingDeliveries` y la pregunta o espera abierta (`open`). Di claramente qué NO se enviará.
3. Si el cliente dejó una pregunta sin atender, respóndela antes con `send_message`.
4. Si `humanAttending` es verdadero: no retomes. Solo si corresponde, `close_conversation` (equivale a «Reanudar bot»; NO continúa el flujo) y vuelve al paso 1.
5. Prefiere la opción recomendada (`recommendedId`). La recomendación es conservadora: nunca sale de un nodo que espera al cliente o algo externo. Si no hay recomendada, hay repetidos, el recorrido es desconocido o la persona quiere otra opción: pídele confirmación ANTES y usa `allowRepeat: true` con un `reason` claro de 10 a 300 caracteres.
6. Llama `continue_flow` con el `stateToken` recién leído, el `optionId` elegido y, si aplica, `allowRepeat` y `reason`. Si responde `state_changed`, vuelve al paso 1: no reintentes a ciegas.
7. Informa siempre qué hiciste: la opción, cuántos mensajes, y que `started` NO significa entregado (revisa después con `get_conversation_messages`). `queued` es una tarea externa en cola.

## Continuación automática tras una entrega tardía

**Corregir un dato guardado:** `set_conversation_vars` cambia variables `var.*` de un chat (un nombre mal escrito, una respuesta que no era el dato). Solo cambia el dato: no reenvía preguntas ni rehace muestras, y una tarea en curso conserva los datos con los que empezó. Muestra el valor actual y el nuevo, pide el sí y manda `expected` con el actual: si responde `expected_mismatch`, alguien lo cambió, vuelve a preguntar. Solo propietario o administrador.

Cuando una tarea externa vencida recibe su entrega completa, la plataforma continúa el flujo sola por «ok» si es seguro (el nodo la desactiva con `continue_on_late_delivery`; el agente que entrega puede mandar `continue: "never"`). Si lo que bloquea al cliente es un pago en revisión (`get_payments` con `pending_manual_review`, o validado sin continuar), no uses `continue_flow`: usa `preview_payment` y, si trae `force` disponible, `set_payment_state` con `forceContinue: true` y `forceFingerprint` tras la confirmación de la persona (ver `ares-atencion`); ese camino va por el candado del contacto y deja el pago marcado como continuado. Antes de usar `continue_flow` en un chat así, mira `get_external_task`: su `continuation` dice `continued`, `queued`, `skipped` (con `reason`) o `failed`.

- `continued` o `queued`: no uses `continue_flow`, ya está hecho o en curso.
- `skipped`: no continuó porque no era seguro (`not_ready`, `client_moved_on`, `human_attention`, `window_expired`, `channel_blocked`, `bot_muted`). Resuelve la causa y vuelve a llamar a la entrega con `continue: "auto"`, o usa `continue_flow` si la persona lo confirma.
- `failed`: se agotaron los reintentos o falló tras enviar algo. Revisa con `get_conversation_messages` qué recibió el cliente antes de continuar a mano.

## Dejar esperando sin repetir

Usa la opción `wait:<nodeId>` cuando el bot se rindió en una espera o la conversación está en revisión y debe volver a esperar: un dato (`capture` agotado), la respuesta de un botón, la IA o el comprobante (devolver a «esperando pago»).

- NO envía el texto del nodo; reinicia intentos, agenda su recordatorio y saca la conversación de revisión y a la persona que la atiende (avísale antes a quien te lo pide).
- `warnings`: `validated_payment` (el próximo comprobante distinto será una venta nueva), `payment_in_review`, `person_attending`. Muéstralos antes.
- `lastSentAt: null` = el cliente nunca vio ese paso: manda `message` con lo que debe leer.
- `scheduled_pending`: ANTES de armar muestra a la persona `situation.scheduled` (qué es y, si trae `label`, a qué paso va). Armar solo reemplaza los de tipo `timer` (recordatorio, rendirse, vencimientos); `payment_delivery` (entrega de un pago), `delivery`, `advance` y `other` saldrán igual después, y ella decide si arma ahora. `scheduledKnown: false` = no se pudo leer todo: dilo, puede haber más de lo que ves.
- `status: "armed_partially"`: la espera quedó, pero `warning` dice qué revisar. Muéstraselo; no vuelvas a armar sin leer de nuevo las opciones.
- `message` es opcional y sale después de armar. Con la ventana vencida solo falla ese mensaje (`blocked:window_expired`).
- No se arman `confirm_vars`, `remarketing_template`, `external_task`, `ai_generate` ni el cobro por Xpag: no son una espera simple del cliente.

## Errores

`state_changed` (la conversación cambió: relee), `human_attending` (no aplica a `wait:`), `blocked:<motivo>` (bot silenciado, pausado, bloqueado o caído, ventana vencida, flujo archivado o inactivo, sin flujo, organización suspendida, sin destinatario, `node_not_armable`), `task:<motivo>` (la tarea externa no se puede continuar), `arm_failed` (no se armó; nada cambió, reintenta), `armed_partially` como error (salió de revisión pero el paso no quedó guardado: relee y vuelve a dejarla esperando ahí), `repeats_need_reason`, `busy` (el bot está respondiendo a esa persona: reintenta en unos segundos), `invalid_message` (`message` vacío, de más de 4096 caracteres o sin `wait:`), `rate_limited` (una retomada por conversación cada 5 minutos: espera, no insistas), `not_found`, `forbidden` (solo propietario o administrador).

## Casos límite

- Ventana de envío vencida: 24 horas en Meta, 7 días en QR. Dilo a la persona; no hay forma de enviar.
- Varias tareas externas entregadas: hay una opción por tarea; muestra cuál es cada una antes de elegir.
- Si el bot está caído, silenciado o pausado, corrige eso primero y vuelve a evaluar.

## No hacer

- Retomar sin leer el chat.
- Elegir un nodo a ojo cuando hay una recomendada.
- Usar `allowRepeat` sin que la persona lo haya confirmado.
- Retomar con una persona atendiendo.
- Confundir `close_conversation` con continuar el flujo.
- Reintentar en bucle ante un error.
- Ocultar un aviso (cobro abierto, tarea pendiente, pago en revisión) para que la retomada parezca segura.
