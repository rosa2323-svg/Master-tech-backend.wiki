## Flujo de compra
1. **Cotizar** (`POST /api/v1/pedidos/cotizar`): devuelve sede, costo y fechas de entrega ([[Envíos y cotización]]).
2. **Checkout** (`POST /api/v1/pedidos/checkout`): el front manda las líneas del carrito (`productoId` + `cantidad`) y la entrega. El backend toma **precios y stock de la BD**, valida el stock, calcula el envío y crea una sesión de **Stripe Checkout incrustado**. Devuelve `clientSecret`, `publishableKey` y `expiraEn`. Las líneas viajan en la *metadata* de la sesión: no se guarda nada en la BD hasta que se paga.
3. **Pago** en el formulario incrustado de Stripe. El cliente tiene `STRIPE_CHECKOUT_EXPIRACION_MINUTOS` (por defecto 30; Stripe exige entre 30 y 1440).
4. **Registro de la venta**, por el primero de estos caminos que ocurra (ambos son idempotentes):
   - `POST /api/v1/pedidos/confirmar` cuando el cliente vuelve a la tienda, o
   - el **webhook** `POST /api/stripe/webhook` (`checkout.session.completed`), que asegura el registro aunque el cliente cierre la pestaña.
5. Al registrar: se crea la venta con su `numeroOrden`, se **descuenta el stock** y se anota el primer evento del historial (`Pagado`, "Pago confirmado").

## Garantías
- **Stock:** si algún producto no alcanza, se revierte la transacción completa (no se descuenta nada). El mensaje indica cuántas unidades quedan.
- **Idempotencia:** registrar dos veces el mismo pago devuelve la venta existente sin volver a descontar stock (clave: `numeroOrden` y `stripe_payment_intent_id` únicos).
- Los datos de entrega (dirección, coordenadas, costo, sede, fecha estimada) se **copian a la venta**: cambios posteriores en el perfil o en las tarifas no la alteran.
- `stripePaymentIntentId` se guarda para poder reembolsar y **no se expone** en los DTO.

## Estados del pedido
| Tipo de entrega | Flujo |
|---|---|
| `DOMICILIO` | `Pagado` → `Preparando` → `En ruta` → `Entregado` |
| `RECOJO` | `Pagado` → `Preparando` → `Listo para recoger` → `Entregado` |
| Reembolsado | `ANULADA` |

Reglas de `PATCH /api/v1/despacho/pedidos/{id}/estado`:
- Solo se avanza **un paso a la vez** (no se salta ni se retrocede). Si no corresponde: *"Desde X solo se puede pasar a Y"*.
- Pedir el estado en que ya está no hace nada (doble clic, dos despachadores a la vez) y no duplica el historial.
- Cada cambio queda en `envio_eventos` con quién lo hizo y una nota opcional.
- `Despachado` es el nombre antiguo de `En ruta`; se normaliza automáticamente.
- Al pasar a `Entregado` se guarda `fecha_entrega_real`.
