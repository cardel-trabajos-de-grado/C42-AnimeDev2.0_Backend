# AnimeDev 2.0 Backend

API de la aplicación Android AnimeDev, construida con NestJS. Entrega el catálogo de anime y, en la rama `develop`, las cuentas, las trivias y el recomendador adaptativo.

| | |
|---|---|
| Trabajo de grado | AnimeDev: aplicación móvil para recomendación adaptativa de anime, trivias y fichas culturales |
| Autor | Daniel José Cuestas Parada |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y escuela | Universidad del Valle, sede Tuluá. Escuela de Ingeniería de Sistemas y Computación |
| Año | 2026 |
| Repositorios del trabajo | [C42-AnimeDev2.0](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev2.0) (aplicación Android), [C42-AnimeDev2.0_Backend](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev2.0_Backend) (API y recomendador), [C42-AnimeDev](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev) (primera versión de la aplicación) y [C42-AnimeDev_Backend](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev_Backend) (versión anterior de la API) |
| Repositorio original | [dancuest/AnimeDev2.0_Backend](https://github.com/dancuest/AnimeDev2.0_Backend) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C42-animedev-web/ |

## De qué trata

AnimeDev combina recomendaciones personalizadas de anime con trivias y fichas culturales. El servidor mantiene la lógica fuera del teléfono: consulta las fuentes externas, guarda las interacciones y calcula las sugerencias. El problema, el objetivo y la encuesta de usabilidad se describen en [C42-AnimeDev2.0](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev2.0).

## Qué rama mirar

| Rama | Estado |
|---|---|
| `main` | Catálogo sin base de datos, hasta febrero de 2026. Cuatro rutas que consultan Jikan v4 |
| `develop` | Versión completa, con cambios hasta agosto de 2026. Usa PostgreSQL |

## Cómo funciona

### Catálogo en `main`

| Ruta | Respuesta |
|---|---|
| `GET /health` | Estado del servicio |
| `GET /anime/top?limit=10` | Anime mejor clasificado |
| `GET /anime/search?q=naruto&limit=10` | Búsqueda por texto |
| `GET /anime/:id` | Datos de un anime |

Los datos de Jikan se convierten a un formato estable para la aplicación y se guardan en caché. Las respuestas llegan como `{ "data": ..., "meta": ... }`. No se exponen episodios, solo `totalEpisodes` cuando está disponible, y `mangaPlusUrl` apunta a una búsqueda en MangaPlus con el título.

### Recomendador en `develop`

`GET /recommendations/adaptive` elige la estrategia según la información disponible:

1. **Inicio en frío.** Con menos de tres títulos en el historial o sin perfiles parecidos, ordena un grupo de animes populares por género preferido (0,77), duración (0,20) y popularidad (0,03).
2. **Híbrida.** Representa a cada usuario como un vector de interacciones, busca perfiles parecidos con similitud coseno y ordena los candidatos con el puntaje colaborativo (0,65), el género (0,25) y la duración (0,10).
3. **Respaldo.** Devuelve títulos populares cuando faltan datos o falla la consulta.

Cada acción pesa distinto: un favorito suma 5, una vista 0,35, una trivia hasta 3 según los aciertos, un rechazo resta 3 y quitar un favorito resta 2.

La misma rama añade registro y sesión con JWT, perfil y ajustes, un banco de preguntas de trivia con moderación, y tres proveedores de catálogo que se relevan entre sí: AniList, Jikan y Kitsu.

## Tecnologías

NestJS 11, TypeScript, Axios, cache-manager y Swagger. En `develop` se suman Prisma 7, PostgreSQL 16 y Passport.

## Estructura del repositorio

- `src/anime/`: rutas, servicio y conversión de los datos de Jikan.
- `src/health/` y `src/common/`: estado del servicio e identificador de petición.
- `config/`: variables de entorno y su validación.
- `animedev-backend.postman_collection.json`: colección de Postman para las rutas básicas.
- En `develop`: `src/recommendations/`, `src/interactions/`, `src/trivia/`, `src/auth/`, `src/users/` y `prisma/`.

## Cómo ejecutarlo

Los pasos salen del código y del README original, y no se volvieron a probar. Se necesita Node.js 18 o superior y acceso a internet.

```bash
npm install
cp .env.example .env
npm run start:dev
```

| Variable | Descripción | Valor por defecto |
|---|---|---|
| `PORT` | Puerto HTTP | `3000` |
| `JIKAN_BASE_URL` | Dirección de Jikan v4 | `https://api.jikan.moe/v4` |
| `CACHE_TTL_SECONDS` | Duración de la caché, en segundos | `600` |

Swagger queda en `http://localhost:3000/docs`.

En `develop` hay que levantar además la base de datos con `docker compose up -d`, definir `DATABASE_URL` y un `JWT_SECRET` de 32 caracteres o más, y aplicar las migraciones con `npx prisma migrate deploy`. `DATABASE_URL` no aparece en `.env.example`.

## Resultados

El documento del trabajo (junio de 2026) midió la Precisión@5 con cinco perfiles sintéticos. El promedio fue 0,64.

| Preferencias del perfil | Relevantes entre los cinco primeros | Precisión@5 |
|---|---|---|
| Drama, Romance, Idols Female | 5 | 1,00 |
| Action, Adventure, Shounen | 5 | 1,00 |
| Boys Love, Comedy, Drama, Girls Love, Romance | 0 | 0,00 |
| Action, Adventure, Fantasy, Shounen | 1 | 0,20 |
| Horror, Sci-Fi, Detective, Gore | 5 | 1,00 |

En los dos perfiles con menor precisión, el servicio devolvió solo tres títulos. El documento lo relaciona con el grupo inicial de candidatos, que no siempre incluye los géneros preferidos, y con los pesos del ordenamiento.

El código de `develop` siguió cambiando hasta agosto. Entre otros ajustes, el ordenamiento ya no usa variables demográficas, que el documento sí menciona, por lo que estas cifras no describen la última versión.

## Limitaciones

- La evaluación del recomendador usó perfiles sintéticos, no usuarios reales.
- El recomendador falla más con historial corto o en las primeras respuestas híbridas, según el mismo documento.
- El proyecto no tiene pruebas automatizadas configuradas.
- En `main`, la carpeta `AnimeDev_Backend` es una referencia a otro repositorio y aparece vacía al clonar.

## Licencia

`package.json` declara licencia MIT. No hay archivo `LICENSE`.
