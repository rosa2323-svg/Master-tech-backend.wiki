# Master Tech — Backend

API REST de la tienda Master Tech: catálogo, usuarios con roles, cotización de envíos, pago con Stripe, despacho de pedidos, reembolsos y dashboard de ventas.

**Stack:** Java 17 · Spring Boot 4 · Gradle · Spring Security + JWT · Spring Data JPA · PostgreSQL (Supabase) · Stripe · Supabase Storage · Google Maps (opcional)

## Servicios
| Servicio | Local | Producción |
|---|---|---|
| [Frontend](https://github.com/rosa2323-svg/Master-tech-frontend) ([wiki](https://github.com/rosa2323-svg/Master-tech-frontend/wiki)) | http://localhost:5173 | https://herramientas01.onrender.com |
| Backend Spring Boot (este repo) | http://localhost:8089 | https://master-tech-backend.onrender.com |
| [Asistente IA](https://github.com/MaelXDD/Bot_Asitente.git) (repo aparte) | http://localhost:8090/mastertech | https://bot-asitente.onrender.com/mastertech |

El bot valida el **mismo JWT** que emite este backend y comparte la base de datos de Supabase (esquema `bot`).

## Índice
- [[Arquitectura]]
- [[API REST]]
- [[Seguridad y roles]]
- [[Pedidos y pagos]]
- [[Envíos y cotización]]
- [[Reembolsos]]
- [[Base de datos]]
- [[Configuración y ejecución local]]
- [[Despliegue]]
- [[Pruebas y CI]]
- [[Guía de contribución]]
