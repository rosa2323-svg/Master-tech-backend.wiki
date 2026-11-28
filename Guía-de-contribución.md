## Flujo
1. Toma o crea un **issue** y muévelo a *In progress* en el tablero de GitHub Projects.
2. Crea la rama desde `develop`: `feature/<nombre>-pr<N>-<tema>`. Para errores usa `bugfix/` y para urgencias `hotfix/`.
3. Haz commits pequeños con prefijo: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`.
4. Abre el PR hacia `develop` con la plantilla y enlaza el issue: `Closes #N`.
5. Mueve el issue a *In review*. Al hacer merge se cierra solo y pasa a *Done*.

## Antes de pedir revisión
- `./gradlew test` en verde (el CI lo vuelve a correr)
- Un cambio de comportamiento lleva su prueba
- Si cambias la forma de un DTO, avisa al front: su `src/api/types.ts` debe reflejarlo
- Si agregas una variable de entorno, documéntala en [[Configuración y ejecución local]], en `.env.example` y en `render.yaml`
- Sin secretos en el código

## Ramas y versiones
- `main`: versión estable publicada.
- `develop`: integración; aquí se fusionan los Pull Requests.
