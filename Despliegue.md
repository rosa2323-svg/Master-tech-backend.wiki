# Despliegue (Render)

El backend corre como **Web Service con Docker** en Render (`render.yaml`: servicio `mastertech-api`, plan gratuito, región Oregon).

URL: https://master-tech-backend.onrender.com

## Imagen (`Dockerfile`)
1. Etapa de compilación: `eclipse-temurin:17-jdk` y `./gradlew bootJar -x test` (las pruebas corren en el CI, no en el build de Render).
2. Etapa de ejecución: `eclipse-temurin:17-jre` con el `app.jar`.

## Variables en Render
Se definen en el panel (*Environment*); `render.yaml` las declara con `sync: false` para que **nunca** queden en el repositorio.

| Variable | Valor |
|---|---|
| `JWT_SECRET` | Mismo valor que usa el bot |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | Base de Supabase |
| `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY` | Claves de Stripe |
| `STRIPE_WEBHOOK_SECRET` | Secreto del endpoint del webhook (ver abajo) |
| `SUPABASE_URL`, `SUPABASE_SERVICE_KEY` | Supabase Storage |
| `FRONTEND_URL` | `https://herramientas01.onrender.com` |
| `GOOGLE_MAPS_SERVER_KEY` | Clave de servidor (opcional) |

Opcionales que no están en `render.yaml` y se agregan a mano si hacen falta: `CORS_ALLOWED_ORIGINS`, `STRIPE_CHECKOUT_EXPIRACION_MINUTOS`, `SUPABASE_BUCKET_PRODUCTOS`.

## Webhook de Stripe
1. En Stripe → *Developers → Webhooks* crea un endpoint en `https://master-tech-backend.onrender.com/api/stripe/webhook`.
2. Suscríbelo a `checkout.session.completed` y `checkout.session.expired`.
3. Copia el *signing secret* (`whsec_...`) a `STRIPE_WEBHOOK_SECRET` en Render y redespliega.

Sin esto, las ventas se registran solo si el cliente vuelve a la tienda tras pagar.

## Verificación tras desplegar
1. `https://master-tech-backend.onrender.com/api/health` responde.
2. `GET /api/v1/productos` devuelve el catálogo.
3. Desde el front, iniciar sesión y cotizar un envío (sin errores CORS).
4. Un pago de prueba con la tarjeta de Stripe `4242 4242 4242 4242` termina en una venta `Pagado`.

## Notas del plan gratuito
El servicio se **duerme** tras un rato sin tráfico y la primera petición tarda ~30-60 s en despertarlo; el front reintenta las lecturas en el servidor de respaldo si se configuró. Los cambios de variables requieren un redespliegue.
