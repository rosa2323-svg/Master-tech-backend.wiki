## Capas
Paquete base: `utp.mastertech.mastertech`.

```
controller/   Endpoints REST (sin lógica de negocio)
service/      Reglas de negocio y transacciones
repository/   Spring Data JPA (consultas y proyecciones del dashboard)
model/        Entidades JPA
dto/          Objetos de entrada/salida (con validaciones de Jakarta)
mapper/       Entidad ⇄ DTO
security/     JwtUtil · JwtAuthenticationFilter
config/       SecurityConfig (CORS, rutas protegidas, BCrypt)
exception/    Excepciones propias + ApiExceptionHandler (formato único de errores)
```

## Servicios principales
| Servicio | Responsabilidad |
|---|---|
| `PedidoService` | Checkout con Stripe: valida precios y stock desde la BD y crea la sesión de pago |
| `VentaService` | Registra la venta y descuenta stock (idempotente), cambia el estado del pedido, historial |
| `StripeWebhookService` | Procesa los avisos de Stripe (`checkout.session.completed` / `expired`) |
| `ReembolsoService` / `StripeReembolsoClient` | Solicitudes de reembolso y devolución del dinero en Stripe |
| `EnvioCotizacionService` | Sede más cercana, tarifa por tramo, envío gratis y fechas estimadas |
| `EnvioAdminService` | Sedes, tarifas, hora de corte y feriados |
| `DistanciaRutaService` | Distancia por ruta con la Routes API de Google (con caché y respaldo) |
| `DireccionService` | Autocompletado y geocodificación de direcciones (Google) |
| `ProductoService`, `UsuarioService` | Catálogo y usuarios |
| `SupabaseStorageService` | Sube y borra imágenes de productos y categorías en Supabase Storage |
| `DashboardService` | Indicadores de ventas para el panel de administración |

## Decisiones de diseño
- **API sin estado:** JWT en la cabecera `Authorization`; no hay sesión de servidor ni cookies (por eso CSRF está desactivado).
- **El servidor manda:** el front envía solo ids y cantidades; precios, stock, costo de envío y fechas los calcula el backend.
- **Idempotencia:** registrar una venta y cambiar de estado se pueden repetir sin duplicar efectos (doble clic, reintentos, webhook + confirmación).
- **Esquema validado, no generado:** `spring.jpa.hibernate.ddl-auto=validate`. Las tablas se crean fuera de la app (ver [[Base de datos]]).
- **Errores con un solo formato:** ver [[API REST]].
- **Google es opcional:** sin claves, cotizar sigue funcionando con distancia en línea recta.
