## Requisitos
- Java 17
- Una base PostgreSQL con el esquema ya creado (ver [[Base de datos]]); lo más simple es usar la de Supabase del equipo
- Cuenta de Stripe en modo de prueba

## Pasos
```bash
git clone https://github.com/rosa2323-svg/Master-tech-backend.git
cd Master-tech-backend
cp .env.example .env     # valores de ejemplo; ver abajo cómo cargarlos
./gradlew bootRun        # http://localhost:8089
./gradlew test           # pruebas
```
Spring Boot **no lee `.env` por sí solo**: define las variables en IntelliJ (*Run → Edit Configurations → Environment variables*) o expórtalas en tu terminal antes de `bootRun`. Si falta una obligatoria, la app no arranca.

## Variables de entorno
**Obligatorias**
| Variable | Descripción |
|---|---|
| `JWT_SECRET` | Secreto del JWT, mínimo 32 caracteres. El bot debe usar el mismo |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | Conexión a PostgreSQL (`jdbc:postgresql://...`) |
| `STRIPE_SECRET_KEY` | Clave secreta de Stripe (modo de prueba) |
| `SUPABASE_URL`, `SUPABASE_SERVICE_KEY` | Supabase Storage para las imágenes (la `service_role` solo va en el servidor) |

**Opcionales**
| Variable | Por defecto | Descripción |
|---|---|---|
| `FRONTEND_URL` | `http://localhost:5173` | URL del front (CORS y regreso desde Stripe) |
| `CORS_ALLOWED_ORIGINS` | = `FRONTEND_URL` | Varios orígenes separados por coma |
| `STRIPE_PUBLISHABLE_KEY` | vacío | Clave pública que el backend entrega al front para el pago incrustado |
| `STRIPE_WEBHOOK_SECRET` | vacío (webhook desactivado) | Secreto de firma del webhook |
| `STRIPE_CHECKOUT_EXPIRACION_MINUTOS` | `30` | Tiempo para pagar (Stripe exige entre 30 y 1440) |
| `SUPABASE_BUCKET_PRODUCTOS` | `Productos` | Bucket de imágenes |
| `GOOGLE_MAPS_SERVER_KEY` | vacío | Clave de **servidor**: distancia por ruta y autocompletado de direcciones |
| `PORT` | `8089` | Puerto del servidor |

**Nunca subas secretos al repositorio.**

## Probar que funciona
- `GET http://localhost:8089/api/health` responde sin autenticación.
- `GET http://localhost:8089/api/v1/productos` lista el catálogo.
- Con Stripe CLI puedes probar el webhook en local: `stripe listen --forward-to localhost:8089/api/stripe/webhook` y usar el secreto que imprime como `STRIPE_WEBHOOK_SECRET`.
