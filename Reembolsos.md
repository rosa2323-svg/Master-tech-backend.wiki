El cliente **solicita**; un despachador o un administrador **aprueba o rechaza**.

## Reglas
- Solo se reembolsa el **pedido completo** (productos + envío), no líneas sueltas.
- Solo mientras el pedido esté en `Pagado` o `Preparando`. Una vez que sale a reparto o queda listo para recoger, ya no.
- Un pedido ya `ANULADA` no se puede reembolsar.
- Solo puede pedirlo el **dueño** del pedido (si no lo es, responde "Venta no encontrada" para no revelar pedidos ajenos).
- No puede haber dos solicitudes **pendientes** para el mismo pedido.
- El motivo es obligatorio (el front exige mínimo 5 caracteres).

## Flujo
| Paso | Quién | Endpoint |
|---|---|---|
| Solicitar | Cliente | `POST /api/v1/me/pedidos/{id}/reembolso` |
| Ver mis solicitudes | Cliente | `GET /api/v1/me/reembolsos` |
| Listar (filtro por estado) | DESPACHADOR / ADMIN | `GET /api/v1/reembolsos` |
| Aprobar | DESPACHADOR / ADMIN | `POST /api/v1/reembolsos/{id}/aprobar` (nota opcional) |
| Rechazar | DESPACHADOR / ADMIN | `POST /api/v1/reembolsos/{id}/rechazar` (**nota obligatoria**, máx. 255) |

Estados de una solicitud: `PENDIENTE` → `APROBADA` o `RECHAZADA`. Una solicitud ya resuelta responde 409 ("Esta solicitud ya fue resuelta").

## Qué pasa al aprobar
1. Se devuelve el dinero en Stripe (`StripeReembolsoClient`) sobre el `payment_intent` guardado.
2. Vuelve el stock de los productos.
3. El pedido pasa a `ANULADA`, con la fecha y el motivo que dio el cliente.
4. Se anota en el historial del pedido.

Si Stripe falla, **no cambia nada**. Si la BD fallara después del reembolso, reintentar es seguro: se usa una **clave de idempotencia** para que Stripe no devuelva dos veces.
