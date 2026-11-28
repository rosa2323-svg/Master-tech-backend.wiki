PostgreSQL alojado en **Supabase**. La app **no crea ni modifica tablas**: Hibernate solo las valida (`ddl-auto=validate`), así que el esquema debe existir antes de arrancar.

## Tablas de la tienda (esquema `public`)
| Tabla | Entidad | Contenido |
|---|---|---|
| `usuarios` | `Usuario` | Nombre, email, contraseña (BCrypt), rol (`USER` por defecto), DNI, dirección, teléfono, fecha de registro |
| `categorias` | `Categoria` | Código único (abreviatura de 2 a 4 letras del nombre, p. ej. `LAP`; se genera solo y no se edita), nombre, descripción, imagen |
| `productos` | `Producto` | Código único (`<código de la categoría>-NNNN`, p. ej. `LAP-0007`; `PRD-NNNN` si no tiene categoría; el número sale de la secuencia `productos_codigo_seq`; se genera solo y no se edita), nombre, marca, precio, stock, categoría, imagen, `activo` |
| `ventas` | `Venta` | Número de orden único, total, estado, usuario, datos de entrega copiados, referencias de Stripe, datos de anulación |
| `detalle_ventas` | `DetalleVenta` | Líneas de cada venta: producto, cantidad, precio unitario y subtotal |
| `envio_eventos` | `EnvioEvento` | Historial de estados de cada pedido (quién, cuándo, nota) |
| `solicitudes_reembolso` | `SolicitudReembolso` | Solicitud del cliente, estado, quién la resolvió, fecha y nota |
| `puntos_reparto` | `PuntoReparto` | Sedes: coordenadas, si permiten recojo, activa |
| `tarifas_envio` | `TarifaEnvio` | Tramos de distancia con costo, envío gratis desde y días de entrega |
| `config_envio` | `ConfigEnvio` | Fila única (`id = 1`): hora de corte, días de preparación, zona horaria |
| `dias_no_laborables` | `DiaNoLaborable` | Feriados |

Una venta guarda su propia **copia** de los datos de entrega y los precios: editar el perfil, un producto o una tarifa después no cambia pedidos ya hechos.

## Otros esquemas en la misma base
- `bot`: conversaciones, mensajes y datos del **asistente IA** (los usa el otro repositorio).
- `auth`, `storage`, `realtime`: propios de Supabase.

## Copia automática del esquema
El workflow `supabase-backup.yml` vuelca **solo el esquema** (sin datos) con `pg_dump` todos los días a las 00:00 UTC (y a demanda con *Run workflow*) y lo guarda en `supabase/migrations/esquema_actualizado.sql`. Necesita los secretos `SUPABASE_DB_URL` y `PAT_TOKEN`. Es una **referencia/respaldo**, no un sistema de migraciones: si cambias el modelo, aplica el cambio en Supabase y vuelve a ejecutar el workflow para actualizar el archivo.

## Imágenes
Las imágenes de productos y categorías **no van en la BD**: se suben a **Supabase Storage** (bucket `Productos` por defecto, variable `SUPABASE_BUCKET_PRODUCTOS`) y la tabla guarda solo la URL pública.
- Nombres: `prod_{uuid}.{ext}` y `cat_{uuid}.{ext}`.
- Tamaño máximo: 5 MB por archivo (6 MB por petición).
- El borrado solo actúa sobre URLs de **nuestro** bucket; las rutas estáticas del front se ignoran.
- La `service_role` key vive únicamente en el servidor.

## Conexiones
El pool de Hikari es pequeño a propósito (máximo 3 conexiones, mínimo 1), porque la base también la usa el bot. Si ves esperas por conexión, revisa cuántas está tomando cada servicio.
