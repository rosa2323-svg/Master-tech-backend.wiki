## Autenticación
- `POST /api/auth/login` valida el correo y la contraseña (BCrypt) y devuelve la sesión con un **JWT** (vigencia 24 h: `app.jwt.expiration-ms=86400000`).
- Cada petición protegida envía `Authorization: Bearer <token>`; `JwtAuthenticationFilter` lo valida antes de Spring Security.
- `JWT_SECRET` (mínimo 32 caracteres) **no se versiona** y el bot debe usar el mismo.

## Registro (validaciones)
| Campo | Regla |
|---|---|
| Nombre | 2 a 100 caracteres |
| Contraseña | Mínimo 8, con una mayúscula, un número y un símbolo |
| DNI | Exactamente 8 dígitos |
| Teléfono | Exactamente 9 dígitos |
| Dirección | Hasta 255 caracteres |

Quien se registra es `USER`.

## Roles y rutas (`SecurityConfig`)
| Rol | Acceso |
|---|---|
| (público) | Login, registro, `/`, `/api/health`, webhook de Stripe y **lectura** de productos y categorías |
| `USER` | `/api/auth/me`, `/api/v1/me/**`, `/api/v1/pedidos/**` |
| `DESPACHADOR` | Lo de `USER` + `/api/v1/despacho/**` y `/api/v1/reembolsos/**` |
| `ADMIN` | Todo, incluido el resto de `/api/v1/**` |

Cualquier ruta no listada se **deniega** (`anyRequest().denyAll()`).

## CORS
Orígenes permitidos: variable `CORS_ALLOWED_ORIGINS` (lista separada por comas) o, si no existe, `FRONTEND_URL`. Métodos `GET, POST, PUT, PATCH, DELETE, OPTIONS`; cabeceras `Authorization` y `Content-Type`. Si el front muestra errores CORS, revisa esta variable.

## Webhook de Stripe
Es público (Stripe no envía JWT) pero se protege con la **firma** del encabezado `Stripe-Signature` y el secreto `STRIPE_WEBHOOK_SECRET`. Firma ausente o inválida → se rechaza. Si el secreto está vacío, el webhook queda desactivado.

## Secretos
Todos van en variables de entorno (nunca en el repositorio): `JWT_SECRET`, claves de Stripe, `SUPABASE_SERVICE_KEY` (la `service_role` solo vive en el servidor) y `GOOGLE_MAPS_SERVER_KEY`.
