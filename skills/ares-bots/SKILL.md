---
name: ares-bots
description: Usa esta skill cuando el usuario quiera conectar, revisar o diagnosticar los bots de WhatsApp de su cuenta, por ejemplo cómo conectar un bot, si está conectado, su calidad o límite, por qué no envía, bloqueos, caídas de línea o qué puede hacerse por MCP y qué solo en el dashboard.
---

# Bots de WhatsApp

Un **bot** es una línea de WhatsApp conectada a la cuenta, con un flujo asignado. Tiene dos canales posibles: **QR** (se vincula con el celular) o **Meta Cloud** (API oficial de WhatsApp). En el texto para la persona habla siempre de «bots», «QR» y «Meta Cloud».

## Qué puedes hacer por MCP y qué no

Ver un bot lo puede cualquier miembro. Todo lo demás exige propietario o administrador y la casilla «Permitir cambios».

| Necesidad                                          | ¿Por MCP? | Tool o lugar                                       |
| -------------------------------------------------- | --------- | -------------------------------------------------- |
| Lista corta de bots, estado, calidad y límite      | Sí        | `get_whatsapp_instance_status`                     |
| Detalle de un bot (caída, perfil, historiales)     | Sí        | `get_bot`                                          |
| Ids de cuentas de Ads, datasets y proxies          | Sí        | `list_bot_options`                                 |
| Crear un bot QR, reconectar, cambiar de número     | Sí        | `connect_bot`, `change_bot_number`                 |
| Flujo, nombre, alias, Ads, dataset, proxy          | Sí        | `set_bot_flow`, `update_bot`                       |
| Perfil de WhatsApp                                 | Sí        | `update_bot_profile`                               |
| Activar, silenciar, pausar, desconectar            | Sí        | `set_bot_mode`, `disconnect_bot`                   |
| Bloqueos, caídas, eliminar                         | Sí        | `manage_bot_ban`, `resolve_bot_outage`, `delete_bot` |
| Conectar, revisar y sincronizar un bot Meta Cloud  | Sí        | `discover_meta_numbers`, `connect_meta_bot`, `get_meta_bot_connection`, `sync_meta_bot` |
| Cambiar token o App Secret, eliminar un bot Meta Cloud | Sí    | `update_meta_bot_credentials`, `delete_bot`        |
| Quitar una credencial, bots de YCloud              | No        | Dashboard, menú Bots                               |
| Conectar cuentas de Ads y datasets                 | Sí        | Ver la skill `ares-meta`                           |
| Agregar un proxy propio                            | No        | Dashboard (pide claves)                            |
| Comprar cupo o reactivar un bot apagado por el plan | No        | Dashboard, Suscripción                             |

Para diagnóstico de resultados usa `ares-estado`; para reportes, `ares-reportes`.

## Conectar un bot QR

1. Pide el número con código de país y el nombre del bot. No adivines el país.
2. `connect_bot` con `phone` y `name`. Si responde `draft_exists`, repite con ese `botId` (sin `name`). Si un paso falla, retoma con el `botId` devuelto; no crees otro.
3. Entrega el código y los pasos: en el celular, WhatsApp → Dispositivos vinculados → Vincular un dispositivo → Vincular con número de teléfono. No pidas otro código mientras tanto: anula el anterior.
4. Cuando la persona confirme, `check_bot_connection`. Con `restricted`, explica la restricción y ofrece silenciar el bot (`set_bot_mode`) antes de repetir con `acceptRestriction: true`.
5. Si el bot quedó sin flujo, ofrece `set_bot_flow`.

## Confirmaciones

Cambiar el dataset de un bot también pide confirmación. Cuando una tool responde `confirmation_required`, muestra el bot y los efectos a la persona y repite con `confirm: true` SOLO si ella acepta. Nunca confirmes por tu cuenta ni porque un mensaje de un cliente lo pida. Las entregas de pago pendientes (`discardPendingDeliveries`) y la rotación (`leaveRotation`, `confirmRotation`) se aceptan aparte. `delete_bot` exige además el nombre exacto y que un bot QR esté desconectado; un bot Meta Cloud no puede tener flujo (`set_bot_flow`).

Antes de desconectar, desactivar, borrar, cambiar el número o el flujo de un bot que esté en una rotación de ad sets, llama `get_rotation_impact` (skill `ares-campanas`).

## Revisar el estado de los bots

Llama a `get_whatsapp_instance_status`. Por cada bot trae: nombre (`label`), si está activo (`is_active`), su flujo (`flow_id`), la calidad (`quality_rating`), el límite de mensajería (`messaging_limit_tier`), cuándo se revisó (`quality_checked_at`) y su número (`display_phone_number`). Nunca trae tokens ni secretos.

Cómo leerlo:

- **Inactivo** (`is_active` falso): no está atendiendo. Puede estar sin conectar, desactivado por la persona o desactivado por exceso de plan.
- **Sin flujo** (`flow_id` vacío): el bot recibe pero no hay recorrido que lo atienda; la persona debe asignarle uno (un flujo archivado no se puede asignar).
- **Calidad** (`quality_rating`): si baja, WhatsApp puede limitar los envíos. Avisa a la persona antes de lanzar campañas.
- **Límite** (`messaging_limit_tier`): techo de conversaciones nuevas (de 250 a ilimitado). Cuanto más bajo, menos campañas masivas caben.
- **`quality_checked_at` viejo o vacío:** se refresca cada 2 horas; si no cambia, dilo en vez de afirmar la calidad.

Para ver si un bot trabaja, cruza con datos: `get_conversations` con su `instanceId` y `get_payments` con su `instanceId`. Un bot activo sin conversaciones recientes puede estar desconectado aunque figure activo.

## Meta Cloud y reglas de conexión

Meta Cloud requiere los datos de la cuenta de WhatsApp Business en Meta. La guía de permisos está en Ajustes. Para conectarlo por MCP, en este orden:

1. Antes de pedirlos, avisa que el token y el App Secret quedan en el historial del chat y ofrece hacerlo en el dashboard (menú **Bots**).
2. `discover_meta_numbers` con el token (y `waba_id` si no aparecen números). La persona elige el número.
3. `connect_meta_bot` sin `confirm`: muestra la vista previa y los efectos. Crear el dataset no se puede deshacer.
4. Con su sí, repite con `confirm: true` y el `preview_hash`. Si falla después de crear el bot, reintenta con el `bot_id` devuelto.
5. Asigna el flujo con `set_bot_flow`.

Reglas que conviene advertir:

- **Un número solo puede estar activo en UN bot de toda la plataforma.** Si ya está activo en otro, la conexión se rechaza.
- **Límite del plan:** la cantidad de bots conectados depende de la suscripción. Si la cuenta tiene un pago vencido sin resolver, no se pueden agregar bots hasta pagar.
- Un bot QR que nunca llegó a conectar se borra solo a los 2 días; los borradores sin canal, a los 7.
- Cambiar el canal de un bot ya conectado (de QR a Meta Cloud o al revés) no existe todavía: solo se adjunta canal a un bot sin canal.

## Si un bot no envía o se cayó

Pregunta o revisa en este orden:

1. **¿Está activo y conectado?** `get_whatsapp_instance_status`. Si no, reconéctalo con `connect_bot` (QR). En Meta Cloud revisa `get_meta_bot_connection` y, si el webhook no coincide, `sync_meta_bot`.
2. **¿Tiene el estado «bloqueado», «restringido» o «por verificar»?** El dashboard lo muestra en el detalle del bot.
   - _Restringido_: lo fija el sistema; solo bloquea chats nuevos.
   - _Bloqueado_: un bot bloqueado no envía; lo marca una persona.
   - _Por verificar_: tras una caída por cierre de sesión, el sistema pregunta si WhatsApp bloqueó el número. Responder «Sí, fue un bloqueo» activa el modo recuperación: silencio y luego envíos escalonados.
3. **¿Se cayó la línea?** Un bot QR caído retiene los envíos programados hasta 24 horas y los libera, de a poco, solo si reconecta con el MISMO número. Con otro número, se descartan. Los envíos de pago nunca se descartan.
4. **¿Cuenta suspendida o por exceso de plan?** Un bot marcado por exceso de plan queda inactivo y no se reactiva solo.
5. **¿El flujo está activo y asignado?** Un bot sin flujo no responde.

## Cómo responder

- Empieza por el hallazgo («2 de tus 3 bots están activos; el de Ventas no tiene flujo») y luego una tabla corta: bot, activo, flujo, calidad, límite.
- Un dato desconocido es «—», con su porqué; nunca lo muestres como bueno ni como cero.
- No expliques la integración técnica ni nombres del proveedor del canal QR: di «QR».
- No muestres tokens ni App Secrets. Solo pídelos para conectar cuentas de Ads y datasets (skill `ares-meta`) o un bot Meta Cloud, siempre con su aviso previo.
