Todas las rutas cuelgan de `/api`. Los permisos se explican en [[Seguridad y roles]].

## Salud
| Método | Ruta | Acceso |
|---|---|---|
| GET | `/`, `/api/health` | Público (lo usa Render para comprobar el servicio) |

## Auth
| Método | Ruta | Acceso |
|---|---|---|
| POST | `/api/auth/login` | Público |
| POST | `/api/auth/registro` | Público |
| GET | `/api/auth/me` | Sesión |

## Catálogo
| Método | Ruta | Acceso |
|---|---|---|
| GET | `/api/v1/productos`, `/api/v1/productos/{id}`, `/api/v1/productos/keywords?term=` | Público |
| GET | `/api/v1/categorias`, `/api/v1/categorias/{id}` | Público |
| POST / PUT | `/api/v1/productos`, `/api/v1/productos/{id}` | ADMIN |
| POST | `/api/v1/productos/{id}/imagen` (multipart, campo `imagen`) | ADMIN |
| PATCH | `/api/v1/productos/{id}/activo` (habilitar/inhabilitar) | ADMIN |
| POST / PUT / DELETE | `/api/v1/categorias`, `/api/v1/categorias/{id}` | ADMIN |
| POST / DELETE | `/api/v1/categorias/{id}/imagen` | ADMIN |

## Cliente (sesión)
| Método | Ruta | Uso |
|---|---|---|
| GET / PUT | `/api/v1/me` | Ver y editar su perfil |
| PUT | `/api/v1/me/password` | Cambiar contraseña |
| GET | `/api/v1/me/pedidos` | Sus pedidos |
| GET | `/api/v1/me/pedidos/{id}/seguimiento` | Historial de estados |
| POST | `/api/v1/me/pedidos/{id}/reembolso` | Solicitar reembolso |
| GET | `/api/v1/me/reembolsos` | Sus solicitudes |

## Pedidos y pago (sesión)
| Método | Ruta | Uso |
|---|---|---|
| GET | `/api/v1/pedidos/puntos-recojo` | Sedes que permiten recojo |
| GET | `/api/v1/pedidos/direcciones/{disponible,sugerencias,inversa,detalle}` | Autocompletado y geocodificación |
| POST | `/api/v1/pedidos/cotizar` | Cotiza envío (ver [[Envíos y cotización]]) |
| POST | `/api/v1/pedidos/checkout` | Crea el pago incrustado de Stripe |
| POST | `/api/v1/pedidos/confirmar` | Registra la venta al volver del pago |
| POST | `/api/stripe/webhook` | Avisos de Stripe (público, firmado) |

Detalle del flujo en [[Pedidos y pagos]].

## Despacho y reembolsos (DESPACHADOR o ADMIN)
| Método | Ruta | Uso |
|---|---|---|
| GET | `/api/v1/despacho/pedidos` | Pedidos del panel de despacho |
| PATCH | `/api/v1/despacho/pedidos/{id}/estado` | Avanza al siguiente estado |
| GET | `/api/v1/despacho/pedidos/{id}/eventos` | Historial del pedido |
| GET | `/api/v1/reembolsos` | Solicitudes (filtro por estado) |
| POST | `/api/v1/reembolsos/{id}/aprobar`, `/rechazar` | Resolver (ver [[Reembolsos]]) |

## Administración (ADMIN)
| Área | Rutas |
|---|---|
| Usuarios | `GET/POST /api/v1/usuarios`, `GET/PUT/PATCH/DELETE /api/v1/usuarios/{id}` (`PATCH` cambia el rol) |
| Ventas | `GET /api/v1/ventas`, `GET /api/v1/ventas/{id}` |
| Dashboard | `GET /api/v1/dashboard/{tendencias,productos-vendidos,ingreso-diario,ingreso-promedio,concentracion-ingresos}` |
| Sedes | `GET/POST /api/v1/envios/puntos-reparto`, `PUT /{id}`, `PATCH /{id}/activo` |
| Tarifas | `GET/POST /api/v1/envios/tarifas`, `GET /tarifas/huecos`, `PUT /{id}`, `PATCH /{id}/activo` |
| Configuración | `GET/PUT /api/v1/envios/configuracion` |
| Feriados | `GET/POST /api/v1/envios/feriados`, `DELETE /feriados/{fecha}` |

## Formato de errores
Todos los errores devuelven el mismo JSON (`ErrorResponse`):
```json
{
  "timestamp": "2026-11-28T10:15:30",
  "status": 400,
  "error": "Bad Request",
  "message": "Solo hay 2 unidades disponibles de \"Mouse\".",
  "path": "/api/v1/pedidos/checkout",
  "fieldErrors": { "email": "..." },
  "referencia": "..."
}
```
`fieldErrors` solo aparece en errores de validación (campo → mensaje) y `referencia` solo en errores inesperados (500), para ubicarlos en los logs. 401 = "Debes iniciar sesión"; 403 = "No tienes permisos para esta acción".
