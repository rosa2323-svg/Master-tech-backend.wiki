## Cómo se cotiza un envío a domicilio
`POST /api/v1/pedidos/cotizar` (`EnvioCotizacionService`):

1. **Sede:** la sede activa más cercana al cliente, por distancia en línea recta (Haversine).
2. **Distancia que se cobra:** la **ruta real en auto** de Google (Routes API) si hay clave de servidor; si no hay clave o Google falla, se usa la línea recta. Cotizar nunca se rompe por Google. Los resultados se guardan en memoria (ubicaciones redondeadas a ~11 m) para gastar menos cuota.
3. **Tarifa:** el tramo de distancia `[desde, hasta)` que contiene el kilometraje. Si ningún tramo lo cubre, la respuesta trae `cubierto = false` y un mensaje.
4. **Envío gratis:** si el subtotal de productos alcanza `envio_gratis_desde` del tramo.
5. **Fechas estimadas:** rango de entrega (más temprana y más tardía) en **días hábiles, de lunes a sábado y sin feriados**, usando los días del tramo y la configuración de abajo.

**Recojo en tienda:** se elige una sede con `permite_recojo` (`GET /api/v1/pedidos/puntos-recojo`); no tiene costo de envío.

## Configuración (solo ADMIN)
| Qué | Dónde | Notas |
|---|---|---|
| **Sedes** (`puntos_reparto`) | `/api/v1/envios/puntos-reparto` | Nombre, dirección, coordenadas, si permiten recojo, activa. Se **desactivan**, no se borran |
| **Tarifas** (`tarifas_envio`) | `/api/v1/envios/tarifas` | Tramo `desde`–`hasta` km, costo, envío gratis desde, días de entrega mín./máx., activa |
| **Huecos** | `GET /api/v1/envios/tarifas/huecos` | Rangos desde 0 km hasta el último tramo activo que ninguna tarifa cubre |
| **Hora de corte y preparación** (`config_envio`, fila única `id = 1`) | `/api/v1/envios/configuracion` | Hora de corte (por defecto 12:00), días de preparación (0) y zona horaria (`America/Lima`) |
| **Feriados** (`dias_no_laborables`) | `/api/v1/envios/feriados` | Fecha + descripción; es lo único que se borra de verdad |

Reglas de un tramo: el límite superior debe ser mayor que el inferior; los días máximos no pueden ser menores que los mínimos; y un tramo **activo** no puede superponerse con otro activo (0–5 y 5–10 son contiguos, no se superponen). Activar un tramo vuelve a validar esto.

## Direcciones (Google)
`GET /api/v1/pedidos/direcciones/{disponible,sugerencias,inversa,detalle}` alimentan el buscador y el pin del mapa del front. `disponible` indica si el backend tiene configurada la clave de Google.

## Variable
`GOOGLE_MAPS_SERVER_KEY`: clave de **servidor** (Routes API y direcciones). Vacía = distancia en línea recta y sin autocompletado de direcciones. No confundir con la clave de navegador del front.
