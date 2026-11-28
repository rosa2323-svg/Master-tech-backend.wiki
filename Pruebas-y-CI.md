## Ejecutar
```bash
./gradlew test
```
Reporte HTML en `build/reports/tests/test/index.html`.

## Qué se prueba (JUnit 5 + Spring Boot Test)
| Carpeta (`src/test/java/...`) | Cubre |
|---|---|
| `controller/` | Cada controlador REST: respuestas, permisos por rol y errores |
| `service/` | Reglas de negocio: ventas, stock, pedidos, cotización de envíos, reembolsos, webhook de Stripe, Supabase Storage, dashboard, usuarios |
| `mapper/` | Conversión entidad ⇄ DTO |
| `dto/` | Validaciones de entrada (registro, checkout, producto) |
| `security/` | `JwtUtil` y `JwtAuthenticationFilter` |
| `config/` | `SecurityConfigAutorizacionTest`: qué rol puede entrar a qué ruta |
| `exception/` | Formato único de errores |
| `integration/` | `VentaServiceConPostgresTest`: bloqueo de stock y concurrencia contra un **PostgreSQL real** |

## Pruebas de integración con PostgreSQL
Solo corren si existe la variable `TEST_DB_URL` (junto con `TEST_DB_USERNAME` y `TEST_DB_PASSWORD`); sin ella se omiten, así que `./gradlew test` funciona en cualquier máquina. **Apunta siempre a una base desechable, nunca a la de Supabase.**

```bash
docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=mastertech_test postgres:16
export TEST_DB_URL=jdbc:postgresql://localhost:5432/mastertech_test
export TEST_DB_USERNAME=postgres TEST_DB_PASSWORD=postgres
./gradlew test
```

## Integración continua (GitHub Actions)
| Workflow | Cuándo | Qué hace |
|---|---|---|
| `backend-tests.yml` | PR y push a `develop` y `main` | Java 17, levanta un PostgreSQL 16 vacío (se destruye al terminar) y ejecuta `./gradlew test`; sube el reporte como artefacto (7 días) |
| `supabase-backup.yml` | Diario 00:00 UTC y manual | Vuelca el esquema de Supabase a `supabase/migrations/esquema_actualizado.sql` y hace commit |

Un PR con el CI en rojo no se fusiona.
