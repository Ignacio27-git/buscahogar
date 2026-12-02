# Hoja de ruta

Secuencia de pasos para desarrollar el proyecto desde cero con Claude Code, con el prompt
exacto de cada uno, qué revisar antes de continuar y espacio para anotar lo ocurrido.

Es un documento vivo. Los pasos se reordenan, se parten o se descartan según avance el
desarrollo. Cuando eso pase, se anota el motivo en la propia entrada: esas desviaciones son
material para el capítulo de proceso de la memoria.

**Cómo usarlo.** Un paso por sesión de Claude Code, salvo que sean triviales. Revisar el
resultado antes de pasar al siguiente.

**Registro.** El agente actualiza la documentación al terminar cada tarea, según la sección
de registro obligatorio de `CLAUDE.md`. Eso cubre lo que el agente puede observar: sus
decisiones, sus errores corregidos y los prompts recibidos. Lo que el agente no puede
registrar es lo que hizo mal sin darse cuenta, así que las anotaciones que salgan de tu
revisión las añades tú.

Si al terminar un paso el agente no informa de qué documentación ha actualizado, pídeselo:
es señal de que la instrucción se ha perdido en el contexto.

**Estados:** `[ ]` pendiente · `[~]` en curso · `[x]` hecho · `[-]` descartado

**Diseño de la web.** El plan de diseño de `apps/web` (pasos `D.n`) está en `docs/DESIGN-ROADMAP.md`,
con su propio registro de desviaciones (decisión 126).

---

# Fase 0 — Arranque

## [ ] 0.1 · Verificar que el contexto se ha cargado

**Objetivo.** Confirmar que Claude Code está leyendo la documentación antes de escribir nada.

```text
Antes de generar código, lee CLAUDE.md y docs/ARCHITECTURE.md y respóndeme sin
escribir ningún fichero:

1. Las reglas que consideras no negociables en este proyecto.
2. La diferencia entre las tablas listings y properties, y por qué están separadas.
3. Qué código puede llamar a las APIs externas y cuál no.

Si algo no está claro en la documentación, dímelo en lugar de suponerlo.
```

**Revisar.** Que las respuestas coinciden con lo escrito. Si algo falla aquí, el problema
está en la documentación y conviene corregirla antes de seguir.

**Notas:**

---

# Fase 1 — Sistema funcional de extremo a extremo

## [x] 1.1 · Esqueleto del monorepo

**Objetivo.** Estructura de carpetas, gestor de paquetes y TypeScript. Sin lógica.

```text
Monta el esqueleto del monorepo descrito en docs/ARCHITECTURE.md usando pnpm
workspaces. Necesito:

- apps/web (Next.js con App Router y TypeScript), apps/ingestion (proyecto Node
  con TypeScript), packages/core, packages/db, packages/config.
- TypeScript en modo estricto, con la configuración base compartida en
  packages/config y extendida por el resto.
- ESLint y Prettier configurados en packages/config y aplicados a todo el monorepo.
- Scripts en la raíz para dev, build, lint y test.
- .gitignore y .env.example con las variables previstas, sin valores reales.

No implementes lógica de negocio todavía: solo la estructura, la configuración y
los ficheros vacíos o con exports mínimos. Fija las versiones exactas en los
package.json y dime cuáles has elegido.
```

**Revisar.** Que la estructura coincide con `ARCHITECTURE.md`. Que `packages/core` no
depende de Next ni del ORM. Que `apps/web` y `apps/ingestion` no se importan entre sí.

**Después.** Anotar en `CLAUDE.md` la versión exacta de Next fijada, para reducir el riesgo
de que se cuelen patrones del Pages Router.

**Notas:**

Primera pasada (ciclo SDD): estructura de carpetas y ficheros de configuración creados,
pero SIN instalar ni verificar nada, con `react` fijado en una RC inventada y sin
`.env.example`. Marcado `[x]` en falso. Detalle en `AI-NOTES.md` (2026-09-04).

Ronda correctiva (2026-09-04): versiones corregidas a las fijadas abajo, `.env.example`
creado, `packageManager` restaurado, Tailwind v4 y runner de tests reañadidos, apps con
scope `@buscahogar/*`, `engines.node` alineado con Next 16, `--loader tsx` sustituido por
`tsx watch`, flat config de ESLint reestructurada. **Verificado de verdad:**

- `pnpm install` → OK, `pnpm-lock.yaml` generado y versionado.
- `pnpm -r build` → OK (core, db, ingestion con `tsc`; web con `next build`).
- `pnpm -r lint` → OK (5/5).
- `pnpm -r test` → OK (smoke tests de versión, 1 por paquete).

Tercera pasada — revisión completa (2026-09-04): la revisión manual encontró 13 hallazgos
que las cuatro puertas en verde no detectaban. Los cuatro serios: `apps/web` no aplicaba la
config ESLint compartida y se lintaba más laxo que el resto (verificado con
`eslint --print-config`); `engines.node: ">=20.9.0"` era insuficiente para el
`import.meta.filename` que usaba `apps/ingestion`, que en 20.9 devuelve `undefined` en
silencio; un clonado limpio no arrancaba porque los packages resuelven a `dist/`, que no se
versiona, y ningún script construía antes; y `packages/core` heredaba tipos del DOM,
debilitando en el typechecker la frontera que `CLAUDE.md` llama no negociable.

Todos corregidos. Además: linting con información de tipos (`strictTypeChecked`, de 68 a
123 reglas activas, con `no-floating-promises`), `test/` incluido en los tsconfig mediante
un `tsconfig.build.json` aparte, ficheros de configuración ya lintados, tests tautológicos
eliminados a favor de `passWithNoTests`, `.atl/` ignorado y `db:migrate` con mensaje
honesto. Decisiones 012 y 013; detalle en `AI-NOTES.md`.

**Estado verificado tras la revisión:**

- `pnpm install` → OK; `prepare` reconstruye los packages (clonado limpio comprobado).
- `pnpm -r build` → OK (5/5).
- `pnpm -r typecheck` → OK (5/5, script nuevo).
- `pnpm -r lint` → OK (5/5), con reglas de tipo activas y comprobadas contra un fichero de prueba.
- `pnpm -r test` → OK (2 tests de cadena de herramientas en `core`; el resto sin tests, por decisión 013).
- `pnpm format:check` → OK en todo el repo.

**Versiones exactas fijadas (sin `^` ni `~`):**

| Paquete                                              | Versión                                                                |
| ---------------------------------------------------- | ---------------------------------------------------------------------- |
| next / eslint-config-next / @next/eslint-plugin-next | 16.3.4                                                                 |
| react / react-dom                                    | 19.2.8                                                                 |
| @types/react                                         | 19.2.18                                                                |
| @types/react-dom                                     | 19.2.7                                                                 |
| typescript                                           | 6.0.3 (no 7.0.2: `typescript-eslint` limita a `<6.1.0` — decisión 008) |
| typescript-eslint                                    | 8.69.0                                                                 |
| eslint                                               | 10.9.1                                                                 |
| prettier                                             | 3.9.6                                                                  |
| vitest                                               | 5.0.0                                                                  |
| vite                                                 | 8.2.2                                                                  |
| zod                                                  | 4.5.4                                                                  |
| drizzle-orm                                          | 0.45.2                                                                 |
| drizzle-kit                                          | 0.31.10                                                                |
| pg                                                   | 8.23.0                                                                 |
| @types/pg                                            | 8.23.1                                                                 |
| tsx                                                  | 4.23.13                                                                |
| tailwindcss / @tailwindcss/postcss                   | 4.3.3                                                                  |
| @types/node                                          | 22.20.1                                                                |
| pnpm (`packageManager`)                              | 11.25.0                                                                |
| engines.node                                         | >=20.9.0                                                               |

Decisiones nuevas de esta ronda: `DECISIONS.md` 008 (TypeScript 6.0.3), 009 (Vitest),
010 (Tailwind v4 retenido), 011 (config de ESLint de web sin `core-web-vitals`).

**Después (pendiente de la revisión manual):** confirmar que `packages/core` no importa
Next ni el ORM y que `apps/web` / `apps/ingestion` no se importan entre sí — a día de hoy
no hay imports cruzados porque los paquetes solo exportan una constante de versión.

---

## [x] 1.2 · Docker Compose con PostgreSQL y PostGIS

**Objetivo.** Base de datos levantada y accesible antes de definir el esquema.

```text
Crea el docker-compose.yml con el servicio de PostgreSQL con la extensión PostGIS
habilitada, con volumen persistente y las variables leídas del .env. Añade también
los servicios de web e ingestion, pero deja claro en comentarios que durante el
desarrollo se ejecutan en local y solo la base de datos se levanta con Docker.

Incluye en el README los comandos para levantar, parar y resetear la base de datos.
```

**Revisar.** Que la extensión PostGIS queda realmente habilitada al crear la base de datos,
no solo la imagen instalada.

**Notas:**

Ciclo SDD (2026-09-07): creado `docker-compose.yml` en la raíz con imagen fijada
`postgis/postgis:17-3.5`, `db` con `restart: unless-stopped`, healthcheck `pg_isready` y
volumen nombrado `buscahogar_postgres_data`. `web` e `ingestion` declarados bajo
`profiles: ['app']`, así que quedan fuera de un `docker compose up -d` por defecto.

Las variables de entorno que consume el servicio `db` — tomadas del propio
`docker-compose.yml` escrito en esta tarea, no de `.env`, que una regla de permisos impide
leer — son `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` (con guarda `:?`, sin valor
por defecto) y `POSTGRES_PORT` (con valor por defecto `5432`). No ha sido posible
contrastarlas contra `.env.example`, pero `docker compose config -q` resuelve sin error
contra el `.env` real: eso prueba que las tres con guarda existen y no están vacías, aunque
no que sus valores sean los deseados.

**Verificación estructural (fase 2): superada.** Con Docker Desktop 29.7.2 / Compose v5.5.1
y el `.env` ya creado:

- 2.1 `docker compose config -q` → código 0, sin aviso de `version` obsoleta.
- 2.2 `docker compose config --services` → `db`.
- 2.3 `docker compose --profile app config --services` → `db`, `ingestion`, `web`.

El fallback de `profiles` comentados (tarea 2.4) **no se ha disparado**, y la fase 2 prueba
que no hace falta: 2.1–2.3 salieron limpias, que es justo lo contrario de la condición que
lo habría activado.

**Verificación de tiempo de ejecución (fase 3): superada** (2026-09-08, Docker 29.7.2,
motor `linux/x86_64`). Lo que responde la base, que es lo que pedía el apartado «Revisar»
de este paso:

```
postgis_version
3.5 USE_GEOS=1 USE_PROJ=1 USE_STATS=1
```

- 3.1 `docker compose up -d` → código 0; volumen `buscahogar_postgres_data` y red creados;
  `docker compose ps --services` imprime exactamente `db`, así que `profiles: ['app']`
  cumple su función y `web`/`ingestion` no arrancan.
- 3.2 `db` alcanza `healthy` en ~10 s el primer arranque y en ~6 s los siguientes.
- 3.3 `SELECT PostGIS_Version();` devuelve la cadena de arriba con código 0. La extensión
  está **creada en la base**, no solo instalada en la imagen. El comando funciona tal y como
  está escrito en el README, sin necesidad de `-T`.
- 3.4 `down` → `up -d` conserva los datos.
- 3.5 `down -v` → `up -d` destruye el volumen y recrea PostGIS limpio, misma versión.

El criterio original de la tarea 3.4 era insuficiente y se reforzó: decía que obtener la
misma versión tras `down`/`up` probaba que los datos se conservan, y no lo prueba, porque un
volumen destruido reinicializaría Postgres y la extensión reaparecería con idéntica versión.
La comprobación real usó una tabla marcador escrita antes del `down`: sobrevivió al ciclo de
3.4 y desapareció (`relation "persistence_probe" does not exist`) tras el `down -v` de 3.5,
que es lo que distingue de verdad un volumen conservado de uno recreado.

La tarea 2.4 (fallback de `profiles` comentados) **no se ha disparado** y queda demostrado
que no hacía falta: su disparador era que 2.1–2.3 fallaran, y salieron limpias.

`pnpm format:check` falló en su primera ejecución (`docs/PROMPTS.md` y `docs/ROADMAP.md` con
estilo desalineado); tras `pnpm format`, la segunda ejecución salió con código 0 sobre todo
el repo.

**Verificación independiente (2026-09-08).** Se ejecutó la fase `verify` del ciclo SDD, que
volvió a correr todas las comprobaciones por su cuenta en lugar de aceptar lo ya informado:
`pnpm -r build`, `typecheck`, `lint` y `test` en 0, los tres `docker compose config` en 0, y
`pg_extension` confirmando `postgis 3.5.2` creado en la base `buscahogar`. Además provocó el
escenario negativo de la spec en vez de suponerlo: la misma consulta contra la base
`postgres` de mantenimiento devuelve `ERROR: function postgis_version() does not exist`,
mientras que `\dx` allí sale con código 0 — que es exactamente el falso positivo que motivó
elegir `SELECT PostGIS_Version();` como comprobación.

De sus hallazgos, tres se han resuelto:

- **Comentario del stanza `web`** (crítico). La spec exige que el comentario situado encima
  de `web` diga que en desarrollo los servicios se ejecutan en local con `pnpm dev:web` y
  `pnpm dev:ingestion`; esa frase estaba solo en la cabecera del fichero, cuarenta líneas
  más arriba. Corregido en el propio comentario. Detalle en `AI-NOTES.md`.
- **`DATABASE_URL` incoherente.** Conservaba los marcadores `USER`/`PASSWORD` del
  `.env.example` mientras `POSTGRES_USER` ya era `buscahogar`. Compose nunca lee esa
  variable —solo la aplicación—, así que ninguna comprobación de la fase 3 podía detectarlo;
  habría fallado al conectar Drizzle en el paso 1.3. Corregido el `.env` y recreado el
  volumen, porque Postgres solo aplica las credenciales sobre un `PGDATA` vacío. Conexión
  comprobada desde el host: usuario `buscahogar`, base `buscahogar`, PostGIS `3.5`.
- **Binarios ajenos en `docs/`.** Un instalador de 577 MB y un PDF, ninguno ignorado por
  git, que dejaban `pnpm format:check` en código 2 por un error de lectura y habrían entrado
  en el historial con un `git add -A`. Eliminados; el gate vuelve a 0 en todo el repo.

La tarea 2.4 sigue sin marcar por diseño: su disparador era que 2.1–2.3 fallaran.

**Ciclo cerrado (2026-09-08).** El paso entero está en el commit `d7d8f1b` («feat: docker
bbdd»): 6 ficheros, 555 inserciones y 6 supresiones. La verificación final salió en «pasa
con avisos», con cero hallazgos críticos y dos avisos que se aceptan en lugar de corregirse:
el tamaño del cambio (561 líneas, de las que 444 —el 79 %— son el registro documental que
exige `CLAUDE.md`, no código), y la ausencia de tabla de evidencia TDD, que no aplica a un
cambio de infraestructura sin lógica unitaria que probar; una aserción de vitest sobre el
YAML sería más débil que la validación del esquema de Compose y las consultas contra el
contenedor real, que es lo que se ha ejecutado.

El contenedor `buscahogar-db-1` queda levantado y sano sobre un volumen recién inicializado,
listo para el paso 1.3. A partir del momento en que existan migraciones, `docker compose
down -v` deja de ser gratuito: hoy solo cuesta un arranque, después costará rehacer el
esquema y los datos de prueba.

---

## [x] 1.3 · Esquema de base de datos

**Objetivo.** El paso más caro de corregir después. Revisar con calma.

```text
Implementa el esquema de base de datos en packages/db según docs/ARCHITECTURE.md,
con Drizzle. Tablas: sources, listings, properties, property_listings, zones,
coverage_jobs, locations y features.

Puntos que deben quedar bien resueltos:

- listings es en la práctica inmutable: un cambio de precio genera una versión
  nueva en lugar de sobrescribir. Modela el versionado de forma que se pueda
  recuperar el estado actual de un anuncio y también su histórico.
- property_listings debe guardar la puntuación, el desglose por señal y la
  estrategia que produjo la decisión, no solo el vínculo.
- listings necesita columna geográfica con índice espacial GiST, para el bloqueo
  de la deduplicación.
- zones guarda el identificador canónico, el estado y la fecha del último barrido.
- coverage_jobs es la cola: estados pending, running, done y failed.

Genera también la migración inicial y un script de seed vacío. Explícame las
decisiones de modelado que hayas tomado y que no estuvieran especificadas.
```

**Revisar.** Con detenimiento. Especialmente el versionado de `listings` y el desglose por
señal en `property_listings`: si esto se queda corto, hay que reprocesar todo más adelante.

**Notas:**

Dividido en cuatro fases encadenadas por el volumen estimado del cambio (700-850 líneas,
por encima del presupuesto de revisión de 400): fundamentos (PR 1), esquema espacial y
migración generada (PR 2), aplicación de la migración y suite de integración (PR 3,
bloqueada por Docker), documentación (PR 4).

**Fase 1 — Fundamentos (offline, PR 1): hecha y verificada.** `drizzle.config.ts`, la
inclusión de `drizzle.config.ts` en `tsconfig.json`, el enum `coverage_job_status`, el
`customType` `geographyPoint`, y las cinco tablas sin geometría (`sources`, `locations`,
`zones`, `coverage_jobs`, `features`). La migración `--custom` `0000_enable_postgis.sql`
crea la extensión antes de cualquier migración de esquema. `pnpm typecheck`, `pnpm lint`,
`pnpm format` y `pnpm format:check` pasan sin base de datos viva.

**Fase 2 — Esquema espacial, cliente y migración generada (PR 2): hecha y verificada.**
`listings` (identidad estable, con índice único natural sobre `source_id` y `external_id`),
`listing_versions` (instantáneas append-only, con índice único parcial `WHERE is_current`
que impone a nivel de base de datos una sola versión vigente por anuncio),
`listing_features`, `properties` y `property_listings` (puntuación escalar, identificación
de la estrategia, y desglose por señal en JSONB con índice GIN `jsonb_ops`). La columna
`geography` generada `STORED` lleva el índice GiST en `listings` y en `properties`, y todo
predicado de distancia pasa por `src/spatial.ts::withinMeters()`, punto único de cambio si
hubiera que recurrir a la alternativa `FB-GEOG-EXPR`. Se añaden además el barrel
`src/tables.ts` (deliberadamente fuera del glob de `drizzle-kit`, para que no recoja cada
tabla dos veces), el cliente `src/db.ts` con `createDb(connectionString)` sin lectura de
entorno, los tipos del desglose en `src/types.ts` y el seed vacío. `pnpm typecheck`,
`pnpm lint` y `pnpm format:check` pasan sin base de datos viva.

`CHK-ENUM-EMITTED`: **superada.** El SQL generado contiene
`CREATE TYPE "public"."coverage_job_status" AS ENUM('pending', 'running', 'done', 'failed');`,
así que exportar el `pgEnum` bastó para que `drizzle-kit` lo recogiera.

`CHK-SRID`: **fallida, y su alternativa aplicada.** `drizzle-kit` emitió
`"location" geometry(point)` —en minúscula y sin SRID— pese a declararse `srid: 4326` en el
esquema. Corregido con la migración `0002_fix_geometry_srid.sql`, que fija el tipo real a
`geometry(Point, 4326)` en ambas tablas. El detalle está en `docs/AI-NOTES.md`: es un caso
de esquema correcto con SQL generado incorrecto, que ninguna comprobación de TypeScript
podía detectar.

**Fase 3 — Migración aplicada e integración (PR 3): hecha y verificada.** Las cuatro
migraciones se aplican limpiamente sobre una base vacía, y la suite de integración (15
tests en 6 ficheros) pasa contra PostgreSQL 17 + PostGIS 3.5.2 real. **Los doce requisitos
marcados `[DOCKER-GATED]` quedan demostrados**, no supuestos.

`CHK-GEOG-STORED`: **superada**, pero tras diagnosticar un fallo distinto del previsto.
`pnpm db:migrate` falló con `SQLSTATE 42704` («type "geography(Point,4326)" does not
exist»), no con el `42P17` para el que estaba definida la alternativa `FB-GEOG-EXPR`, así
que la alternativa no se aplicó. La causa era un defecto de `drizzle-kit`, no del esquema:
está registrado en `docs/AI-NOTES.md` y corregido con la migración `0003`.

Estado verificado contra la base de datos: `listings.location` y `properties.location` con
SRID 4326 y tipo POINT; `location_geography` presente en ambas como `geography` generada
`ALWAYS`; índices GiST `listings_location_geography_idx` y
`properties_location_geography_idx` activos; cuatro migraciones registradas.

La prueba de metros usa dos puntos reales a 498,69 m: un radio de 400 m los excluye y uno
de 600 m los incluye, pasando por `withinMeters()`, el código de producción. La del índice
se comprobó falsable: con 3000 filas el planificador elige `Bitmap Index Scan` (11 ms), y
al desactivar `enable_indexscan` y `enable_bitmapscan` cae a `Seq Scan` (34 ms).

`CHK-POSTGIS-PRIV` (hueco G5) resuelto durante la fase.

**Fase 4 — Documentación (PR 4): esta entrada.** Se adelantó al orden de escritura del
propio prompt (que pide explicar las decisiones al terminar el esquema) porque las fases
2 y 3 dependen de trabajo aún no hecho o de un bloqueo de entorno, y el registro
obligatorio de `CLAUDE.md` exige documentar el trabajo ya completado en lugar de esperar
al cierre del paso completo.

El paso queda `[~]` en curso, no `[x]`: el modelo de datos y la migración completa aún no
existen.

---

## [x] 1.4 · Contratos y modelo de dominio en `core`

**Objetivo.** Tipos e interfaces, sin implementación.

```text
Implementa en packages/core el modelo de dominio y los contratos de
docs/ARCHITECTURE.md:

- El tipo Listing normalizado y los tipos auxiliares (Location, Feature,
  PropertyType, OperationType, AreaQuery, SourcePage, SimilarityResult).
- Las interfaces PropertySource, ListingNormalizer y DedupStrategy.
- Los esquemas Zod correspondientes a los tipos que cruzan una frontera externa.

SimilarityResult debe incluir la puntuación total y el desglose por señal.

Sin implementaciones concretas y sin importar Next ni el ORM: solo tipos,
interfaces y esquemas.
```

**Revisar.** Que no hay ningún import de `apps/` ni del ORM. Que los tipos no arrastran
particularidades de ninguna fuente concreta.

**Notas:**

Paso **ejecutado** el 2026-09-10, tras el ciclo SDD completo (propose → spec → design →
tasks → apply), retomado sobre la base dejada por el paso 1.5 (sonda de la API). El checkbox
se deja sin marcar hasta que `sdd-verify` confirme el resultado.

**Lo que se implementó.** Solo tipos, interfaces y esquemas Zod — sin implementación
concreta, como pedía el paso:

- `packages/core/src/types/`: `PropertyType`/`OperationType` (const tuples cerradas),
  `Coordinates`, `Location`, `Feature`/`AppliedFeature`, `SignalScore`/`SignalBreakdown`/
  `SimilarityResult`, `SourcePage<T>`.
- `packages/core/src/schemas/`: `listingSchema`/`Listing` (derivado con `z.infer`, objeto no
  estricto que elimina claves desconocidas) y `areaQuerySchema`/`AreaQuery` (derivado con
  `z.infer`, `z.strictObject()`, geográfica y sin `propertyType`).
- `packages/core/src/contracts/`: `PropertySource<T = unknown>`, `ListingNormalizer<T>` y
  `DedupStrategy` (con `readonly version: string`, añadido sobre lo que declaraba
  `docs/ARCHITECTURE.md` — ver decisión 028).
- Frontera de dependencias mecánica: `@typescript-eslint/no-restricted-imports` en
  `packages/core/eslint.config.mjs`, que hace fallar `pnpm lint` si el paquete importa
  `next`, `react`, `drizzle-orm`, `@buscahogar/db` o cualquier ruta de `apps/`.
- `packages/db/src/types.ts`: renombrada la familia de tipos de fila con sufijo `Row`
  (colisión de nombre con el `Listing` de dominio) y sustituidas las declaraciones a mano de
  `SignalScore`/`SignalBreakdown` por una reexportación de tipo desde `@buscahogar/core`.
- Documentación: `docs/ARCHITECTURE.md` (snippet de Contratos corregido), `docs/DECISIONS.md`
  (entradas 028–031), este mismo registro y `packages/core/README.md`.

**Verificación real ejecutada** (no solo reportada): `pnpm --filter @buscahogar/core test`,
`lint`, `typecheck` y `build`; `pnpm --filter @buscahogar/db typecheck`, `test` y `build`;
`pnpm -r typecheck` desde la raíz. Detalle completo en Engram
`sdd/core-domain-contracts/apply-progress`.

**Entrega en bloque único con excepción de tamaño.** La estimación de diseño (~1680 líneas,
tope 1900) supera varias veces el presupuesto de revisión por defecto. Se decidió en la
puerta de tareas (`sdd/core-domain-contracts/gate-decisions`) no encadenar PRs: los tipos se
referencian entre sí y trocear obligaría a revisar definiciones sin sus consumidores. No se
añade una fila nueva a la tabla de desviaciones solo por esto — la excepción de tamaño fue
una decisión explícita en la puerta, no una desviación silenciosa de cómo estaba escrito el
paso.

**Lo que queda pendiente para pasos posteriores, deliberadamente**: el rango de `score`
(0–1 / 0–100 / sin acotar) se difiere a ROADMAP 1.9; 8 de los 11 miembros de `PropertyType`
siguen sin confirmar contra datos reales (la sonda solo cubrió dos filtros y una zona,
`other` es la válvula).

**Nota corregida al cerrar el paso 1.13** (2026-09-22): este párrafo decía que ROADMAP 1.13
heredaba dos obligaciones sobre `AreaQuery` — seleccionar las claves relevantes de los search
params antes de parsear, y convertir string→number él mismo. Es incorrecto: ambas quedaron
cerradas por la **decisión 057**, durante el propio paso 1.11, no por 1.13. Verificado contra
`packages/core/src/schemas/search-query.schema.ts:50-94`: el `z.object()` no estricto de
`searchQuerySchema` selecciona las claves relevantes y `intParam`/`decimalParam` hacen la
conversión string→number. Se corrige la nota en vez de borrarla, como constancia de que
estaba equivocada — no queda ninguna obligación de `AreaQuery` pendiente para 1.13 por este
motivo.

**Cierre del reordenamiento 1.4 ↔ 1.5.** El paso 1.4 se detuvo deliberadamente a las puertas
de la propuesta para adelantar el 1.5 (sonda de la API), documentado más abajo. Con el 1.4
ya implementado sobre la evidencia de esa sonda, el reordenamiento se cierra: no queda
ningún trabajo de 1.4 pendiente de la investigación de 1.5, y el orden de la hoja de ruta
puede continuar como estaba fijado a partir de aquí.

---

## [x] 1.5 · Sonda de la API de la fuente

**Objetivo.** Conocer la forma real de los datos y el coste en cuota antes de construir nada
encima. Este paso gasta cuota: acotar mucho.

```text
Escribe un script aislado en apps/ingestion que haga una única llamada a la API de
Idealista sobre una zona muy pequeña, con el mínimo de resultados posible, y
guarde la respuesta cruda en un fichero de fixtures.

Requisitos:

- Nunca más de una petición por ejecución, sin bucle de paginación.
- Que registre por consola cuántas peticiones ha consumido.
- Credenciales desde variables de entorno.

Después de ejecutarlo, analiza la respuesta guardada y dime: qué campos trae, con
qué tipos, si las coordenadas parecen exactas u ofuscadas, cuántos resultados
devuelve por página y cómo se pagina.
```

**Revisar.** El punto crítico son las coordenadas. Si están ofuscadas, el radio de bloqueo
de la deduplicación tendrá que ser mucho más amplio. Anotarlo en `DECISIONS.md`.

**Notas:**

Paso **ejecutado** el 2026-09-10, adelantado por delante del 1.4, que quedó parado esperando
esta evidencia. Las 13 fases están hechas: el script, las dos llamadas reales, los fixtures y
el análisis. **Coste: exactamente dos peticiones de búsqueda facturables**, las presupuestadas.
Pendiente solo el cierre formal del ciclo SDD (`verify` y `archive`).

Estado de la implementación, comprobado ejecutando, no por autoinforme del agente:

- `pnpm --filter @buscahogar/ingestion test` → **43/43**, exit 0.
- `typecheck` y `lint` → exit 0.
- `build` → `dist/` contiene solo `index.*`. El script de sonda queda fuera del artefacto.
- No existe ningún fichero de fixtures, que es la prueba de que no se ha llamado a la API.

Decisiones de implementación que conviene retener:

- **El script vive en `apps/ingestion/scripts/`, hermano de `src/`, no dentro.** El `exclude`
  de TypeScript solo filtra el glob de `include`: no impide que un fichero entre por el grafo
  de imports. Desde `src/scripts/`, un import desde `src/index.ts` habría emitido la sonda
  dentro de `dist/` en silencio. Fuera de `src/`, el `rootDir` ya existente convierte esa
  inclusión accidental en un TS6059 y el build falla. Verificado: el `dist/` emitido solo
  contiene `index.*`.
- **Simulación por defecto.** Sin `--execute` explícito no se abre ninguna conexión. No hay
  entrada `:execute` en `package.json`: hay que teclearlo. Aplica la decisión 016.
- **El contador incrementa antes del `fetch`, no después** (líneas 156 y 201), de modo que una
  llamada que falle reporte una petición consumida y no cero. Cuenta peticiones de token y de
  búsqueda por separado, porque no está documentado si la llamada al endpoint de token
  consume cuota de búsqueda.
- **Ausencia de bucles impuesta con una regla AST de ESLint**, no con una búsqueda de texto:
  un grep no distingue código de comentarios ni de literales de cadena.
- **`maxItems=50`, no el mínimo** que pide la letra del paso. La cuota se cobra por petición,
  no por resultado, así que pedir uno o cincuenta cuesta lo mismo, y detectar ofuscación de
  coordenadas exige comparar varios puntos entre sí. Ver la tabla de desviaciones.

Pendiente antes de la fase 10: añadir a mano `IDEALISTA_API_KEY` e `IDEALISTA_API_SECRET` a
`.env.example`. Ese fichero está denegado para lectura y escritura en el entorno del agente,
así que es una acción del desarrollador.

### Resultado de la sonda

Dos respuestas de 50 elementos cada una, ambas HTTP 200. Token OAuth con `expiresIn` de 43200
segundos, es decir 12 horas.

**Coordenadas** (criterio de revisión del paso). Perfil `homes`, radio 300 m: 50 coordenadas
distintas de 50, distancia máxima al centro 299,6 m, precisión de 7 decimales en 92 de 100
valores. Perfil `premises`, radio 2000 m: 49 distintas de 50, máxima 1964,8 m. **No hay encaje
al centroide ni redondeo**, pero eso es una cota inferior y no prueba exactitud: un
desplazamiento aleatorio por anuncio conservaría unicidad y decimales. Registrado en la
decisión **026**, junto con un negativo útil: `showAddress` no sirve para poblar
`listings.coordinates_obfuscated`, porque ocultar la dirección no degrada la coordenada.

De paso queda **confirmada por observación directa** la unidad de `distance`: metros. Con radio
solicitado de 300 el elemento más lejano cae a 299,6 m, y con 2000 a 1964,8 m.

**Taxonomía.** El `propertyType` de la respuesta no es el vocabulario del filtro de petición:
enviando `homes` se reciben `flat`, `duplex` y `penthouse`; enviando `premises`, `premise` en
singular. La investigación documental previa había tomado el parámetro de petición por el campo
de respuesta. Registrado en la decisión **027**.

**Optatividad de campos**, que es lo que tenía parado el 1.4: `rooms`, `hasLift`,
`parkingSpace` y `luxuryVisibility` solo aparecen en `homes`; `ubicationInfo` solo en
`premises`; `externalReference` está en 40 de 50 elementos. El cruce de los dos perfiles es
justamente lo que permite distinguir un campo opcional de uno ausente por casualidad.

**Paginación.** `homes`: total 124 en 3 páginas. `premises`: total 358 en 8 páginas.
`itemsPerPage=50` aceptado, `paginable=true`, `hiddenResults` **ausente como clave** (no
`null`; ver la corrección de contradicción interna más abajo). La paginación es por número de
página, no por cursor opaco: el `cursor` de `SourcePage` será una envoltura de `numPage`.

**Datos personales.** `contactInfo` **no aparece como clave** en la respuesta, tampoco en la
cruda: esta API no lo devuelve en absoluto. Lo mismo con `hiddenResults`. La distinción no es
cosmética — para el normalizador del paso 1.6, una clave ausente se tipa `.optional()` y un
valor nulo `.nullable()`, y no son lo mismo. El barrido de texto libre reescribió 3 teléfonos dentro de `description` y no queda
ninguno residual. Los 8 valores de `externalReference` marcados para revisión resultaron ser
referencias internas de agencia con forma de teléfono (`RP1852026154742`): el anonimizador
acertó al marcarlos sin reescribirlos. Los ficheros crudos quedan fuera de git.

Sigue sin poder determinarse la **cuota mensual** ni si la llamada al endpoint de token
consume cuota de búsqueda. Solo lo cerraría el contador del panel de socio.

Artefactos del ciclo en Engram: `sdd/source-api-probe/{explore,proposal,spec,design,tasks,apply-progress}`.

---

## [x] 1.6 · Adaptador y normalizador de la primera fuente

```text
Implementa en apps/ingestion el adaptador de Idealista contra la interfaz
PropertySource de packages/core, y su ListingNormalizer.

Requisitos:

- La paginación debe tener corte explícito y un tope máximo de peticiones por
  barrido, configurable. Un bucle sin corte agota la cuota del mes.
- SourcePage devuelve el cursor siguiente para poder reanudar un barrido
  interrumpido sin repetir peticiones.
- El normalizador es una función pura sobre la respuesta cruda: sin red, sin
  base de datos.
- Tests del normalizador contra el fixture grabado en el paso anterior. Los tests
  no llaman nunca a la API real.
```

**Revisar.** Que el tope de peticiones existe y funciona. Que los tests pasan sin red.

**Notas:**

Paso **ejecutado** el 2026-09-14, tras el ciclo SDD completo (explore → research → propose →
spec → design → tasks → apply), sobre la base dejada por el paso 1.5 (sonda de la API) y el
1.4 (contratos y modelo de dominio en `core`). El checkbox se deja sin marcar hasta que
`sdd-verify` confirme el resultado.

**Lo que se implementó**, en `apps/ingestion/src/sources/idealista/`:

- Núcleo puro, sin I/O: `filters.ts` (tupla congelada de los cinco filtros de barrido),
  `raw-element.schema.ts` y `raw-envelope.schema.ts` (esquemas Zod `looseObject`,
  `.optional()` salvo evidencia de fixture de `null`), `property-type-map.ts` (mapa
  fuente→dominio, incluido el sintético `chalet→house`), `normalizer.ts`
  (`IdealistaListingNormalizer`, total salvo `price` inválido), `cursor.ts` (codec
  `"<filtro>:<numPage>"`, rechaza en vez de caer en un valor por defecto), `budget.ts`
  (contador de `search`/`token` separados, tope duro configurable), `sweep-planner.ts`
  (`planNext`, las cinco condiciones de terminación) y `errors.ts` (taxonomía uniforme,
  todo fallo lanza).
- Shell de I/O: `search-request.ts` (construcción de la petición), `scrub-credentials.ts`
  (reimplementación deliberada, ver decisión 033), `ports.ts` (interfaces inyectadas),
  `http-client.ts` (el único `fetch()` del adaptador) e `idealista-source.ts`
  (`createIdealistaSource`, orquestación, `PropertySource<IdealistaElement>` +
  `diagnostics()`).
- Barrido y reexport: `index.ts` del adaptador y barril de `apps/ingestion/src/index.ts`.
- Frontera de bucles: `eslint.config.mjs` extendido a los dos ficheros del adaptador que
  pueden emitir una petición (`http-client.ts`, `idealista-source.ts`), verificado en
  positivo y en negativo (bucle inyectado a propósito, confirmado el fallo, revertido).
- Documentación: este mismo registro, `docs/DECISIONS.md` (entradas 032–035),
  `docs/AI-NOTES.md` (contradicción `hiddenResults` corregida) y `docs/PROMPTS.md`.

**Verificación real ejecutada** (no solo reportada): `pnpm --filter @buscahogar/ingestion
test` (126 tests, 15 ficheros, verde), `lint`, `typecheck` y `build`, todos en verde. El
criterio de revisión del paso — que el tope de peticiones existe y funciona — se prueba con
un puerto falso que cuenta llamadas (`test/idealista-source-cap.test.ts`): con
`maxSearchRequestsPerSweep: 3` y páginas que siempre declaran más por delante, el barrido se
detiene EXACTAMENTE tras 3 peticiones y el error de tope lleva el cursor de reanudación
exacto de la 4ª. Detalle completo, incluida la tabla RED→GREEN por tarea, en Engram
`sdd/idealista-adapter-normalizer/apply-progress`.

**Tres conflictos spec↔diseño, reconciliados en la propia tarea de `sdd-tasks` (obs #106) y
no relitigados aquí**: (1) `totalPages` no fiable **lanza** `UntrustworthyEnvelopeError` con
el cursor de la MISMA página, no avanza en silencio al siguiente filtro como decía el texto
informal del spec — sigue el diseño y su propia razón anti-spin; registrado en decisión 032.
(2) `normalize()` conserva su propio throw de `price` (contrato directamente testeado) aunque
el diseño afirme que nunca lanza dentro del pipeline 1.6/1.7 — ambas cosas son ciertas en
puntos distintos: `rawElementSchema` ya filtra `price` inválido antes de que 1.7 invoque
`normalize()`, pero el tipo `IdealistaElement` no puede expresar esa garantía en compilación.
(3) La frontera del ban de bucles de ESLint se extiende a los dos ficheros del adaptador que
pueden emitir una petición: decidido "requerido", no opcional, con entrada propia en
`DECISIONS.md` (035) — el diseño lo había dejado a discreción de `sdd-tasks`.

**Deviación de ejecución dentro de la fase 2 del checklist de tareas**: `errors.ts` (tarea
2.12 en el checklist original) se escribió completo desde el principio de la fase 2, no tras
la tarea 2.11, porque `cursor.ts` (2.4), `budget.ts` (2.6) y `sweep-planner.ts` (2.11)
necesitan importar sus clases antes de esa tarea — el checklist lista las tareas en orden de
especificación, no en el orden físico de creación de ficheros posible. Ningún test ni ninguna
tarea se omitió; solo cambió el momento de creación del fichero. Ver la tabla de
desviaciones.

**Lo que queda pendiente para el paso 1.7, deliberadamente**: la llamada real a
`normalizer.normalize()` sobre los `items` de un barrido (y la decisión de si un elemento
rechazado aborta la página o se salta, explícitamente fuera de alcance del spec de este
paso); la persistencia en `listings`; el comando de CLI de barrido y su idempotencia; el
catálogo de `Feature` (D8, `features` se emite como `[]`); y el cableado de credenciales
reales en la raíz de composición (nunca dentro del adaptador, D5).

**No se ha llamado a la API real de Idealista en ningún momento de esta tarea.** Todos los
tests usan las dos fixtures commiteadas en el paso 1.5 o entradas sintéticas; el puerto
falso de la API real nunca se invoca.

---

## [x] 1.7 · Persistencia y barrido de una zona

```text
Implementa el pipeline de ingesta hasta la tabla listings: barrido de una zona,
normalización y escritura, respetando que listings no se sobrescribe sino que se
versiona.

Añade un comando de CLI en apps/ingestion para lanzar el barrido de una zona
concreta, con la zona y el tope de peticiones como parámetros.

El barrido debe ser idempotente: ejecutarlo dos veces sobre la misma zona no puede
duplicar registros ni generar versiones nuevas si nada ha cambiado.
```

**Revisar.** Lanzarlo sobre Granada con un tope bajo. Comprobar en la base de datos que los
datos están completos y que una segunda ejecución no duplica.

**Después.** Ya hay datos reales: **empezar a etiquetar pares** para el conjunto de
evaluación. No esperar al paso de deduplicación.

**Notas:**

Paso **iniciado** el 2026-09-14 con el ciclo SDD completo (explore → research → propose →
spec + design en paralelo → tasks → apply), cambio `zone-sweep-persistence`. La
planificación está terminada; la implementación se partió en cuatro fases y **solo la fase 1
está ejecutada**. El paso no está completo: se queda en `[~]`.

**Hecho — fase 1, núcleo puro sin I/O**, en `apps/ingestion/src/sweep/`: `store.ts`,
`options.ts`, `area.ts`, `listing-field-policy.ts`, `version-columns.ts`, `job-cursor.ts`,
`report.ts` y `sweep-runner.ts`, más siete ficheros de test en `apps/ingestion/test/`. 72
tests nuevos, TDD estricto con RED antes de GREEN en todos ellos. Verificación independiente
del orquestador: `pnpm --filter @buscahogar/ingestion test` → **198/198 en verde**, 22
ficheros, código de salida 0. Cero llamadas de red y cero accesos a base de datos. **Nada
commiteado**: los cambios están en el árbol de trabajo.

**Pendiente — fases 2, 3 y 4 (33 tareas)**, bloqueadas por el entorno, no por el diseño:
Docker Desktop no está arrancado en esta máquina, así que no hay contenedor PostgreSQL +
PostGIS contra el que probar la escritura, el versionado ni la idempotencia, que es
precisamente lo que esas tres fases verifican. Mismo tipo de bloqueo que ya partió el paso
1.2 y la fase 3 del 1.3.

**Actualización — fases 2, 3 y 4 completas**, una vez disponible el contenedor PostgreSQL +
PostGIS, en sesiones posteriores encadenadas (batches 2 a 4 de `sdd-apply`):

- **Fase 2** (dependencias declaradas, arnés de test respaldado por base de datos,
  `coverage-store.ts`, `reference-store.ts`): completa. La sesión que la ejecutó se
  interrumpió por el límite de tasa de una API externa antes de dejar su propio registro de
  progreso; el estado final se verificó de forma independiente en la sesión siguiente —
  ver tabla de desviaciones.
- **Fase 3** (`listing-writer.ts`: upsert de identidad, detección de cambio en espacio de
  columna, versionado con demote-antes-de-insertar): completa, con ciclo TDD de primera
  mano — 11 escenarios contra PostgreSQL real, incluida la trampa de redondeo de superficie
  fraccional (78.5→79, decisión 036) y la garantía de que el orden de escritura nunca
  dispara el índice único parcial de cabeza de versión.
- **Fase 4** (`scripts/sweep-zone.ts` como raíz de composición; extensión del seed de
  `packages/db` con el código INE real de Granada —18087, suministrado y confirmado por el
  responsable del proyecto, nunca fabricado, decisión 041; script `"sweep"`; barril de
  `apps/ingestion/src/index.ts`; documentación): completa.

Verificación final independiente: suite offline `pnpm --filter @buscahogar/ingestion test` →
**198/198**; suite respaldada por PostgreSQL `run test:db` → **25/25** (más 14 tests nuevos
del seed en `packages/db`, **29/29** en ese paquete); `typecheck`, `lint` y `build` en verde
en ambos paquetes. Cero llamadas a la API real de Idealista en cualquier test — todas las
suites usan fixtures grabadas o una base de datos real con fetch bloqueado.

**Ejecución de aceptación: hecha, con 2 peticiones reales en total.** El criterio de revisión
de este paso —lanzarlo sobre Granada con un tope bajo, comprobar que los datos están completos
y que una segunda ejecución no duplica— se ejecutó con autorización expresa del responsable del
proyecto, que fijó el tope mínimo.

Comando usado. Nótese que en este entorno `pnpm run <script> -- <args>` **no** separa el `--`,
así que hay que invocar el script directamente:

```text
cd apps/ingestion
node --env-file=../../.env --import tsx scripts/sweep-zone.ts   --zone 18087 --center 37.1773,-3.5986 --radius 1000 --operation sale --max-requests 1
```

- **Comprobación previa de coste cero**: con `--radious` en lugar de `--radius`, el comando
  responde `Unknown option '--radious'` y termina **antes de tocar la red**. La estrictura de
  `parseArgs` y de Zod corta antes de gastar cuota.
- **Primera ejecución**: `requestsSpent: 1`, `created: 50`, `versioned: 0`, `unchanged: 0`,
  `rejected: 0`, cursor de reanudación `homes:2`.
- **Segunda ejecución sobre la misma página**: `created: 0`, `versioned: 0`, **`unchanged: 50`**,
  `rejected: 0`. Esta es la prueba de idempotencia que pedía el enunciado.
- Para repetir la misma página hubo que **rebobinar el cursor a mano** (`update coverage_jobs
  set cursor = null`), porque la CLI no expone bandera de reinicio: una segunda invocación sin
  rebobinar reanuda en la página 2, lo que prueba reanudación, no idempotencia. Ver la tabla de
  desviaciones.
- **Estado en base de datos tras ambas ejecuciones**: 50 `listings`, 50 `listing_versions`,
  **50 cabezas vigentes** (exactamente una por anuncio), 50 claves naturales distintas, 50 con
  geometría y 50 con superficie. Precios entre 190.000 € y 1.495.000 €. La segunda pasada no
  hizo crecer ninguna tabla.

Nada de esta sesión está commiteado: los cambios quedan en el árbol de trabajo.

**Decisiones de producto confirmadas** en esta sesión, que condicionan el resto del paso:

- **P1.** Una zona resuelve a un área de búsqueda con `--center` y `--radius` explícitos;
  `--zone` es solo la etiqueta de registro, sin geometría. Descartados el centroide sembrado
  en `locations` desde CNIG/IGN (aplazado: la granularidad del cruce con el código INE no
  está confirmada) y el `locationId` de Idealista. Decisión 036.
- **P2.** Un «cambio» que justifica una fila nueva en `listing_versions` es una diferencia
  campo a campo sobre el `Listing` normalizado, comparada **en el espacio de columnas**. Sin
  migración de esquema. Decisión 037.
- **P3.** Un elemento que el normalizador rechaza se salta, se anota con su motivo y se
  cuenta; la página continúa. Nunca aborta la página, porque la petición HTTP ya está
  pagada. Resuelve lo que el paso 1.6 dejó explícitamente fuera de alcance. Decisión 038.
- **P4.** El barrido de CLI crea y actualiza una fila de `coverage_jobs`: ahí vive el cursor
  de reanudación que el paso 1.6 dejó sin destino, y el índice único parcial de la tabla
  hace de guarda de concurrencia.
- **P5.** Los datos de referencia (`sources`, `locations`, `zones`) se siembran extendiendo
  de forma idempotente el seed de `packages/db` con datos reales del INE. Esto rompe el
  no-op deliberado de `packages/db/src/seed.ts` (REQ-MIG-03): ver la tabla de desviaciones.
- **P6.** Que un anuncio no aparezca en un barrido **nunca** cambia `listings.status`. La
  ausencia no es prueba de retirada cuando la cobertura es parcial por construcción (P1). En
  este cambio `listings.status` no tiene ningún escritor. Decisión 039.

**Decisiones de ingeniería del diseño.** Una transacción por página, con el avance de
`coverage_jobs.cursor` **dentro** de ella, para que el cursor no pueda adelantarse a lo
commiteado (decisión 040). Y `db-client.ts` se duplica en `apps/ingestion`, pero
`docker-gate.ts` deliberadamente **no**: en su lugar, un `vitest.db.config.ts` aparte cuyo
fichero de setup lanza si falta `DATABASE_URL`, porque copiar la puerta habría saltado el
100% de los tests de base de datos en verde y para siempre. Detalle en `docs/AI-NOTES.md`.

**Tres errores de fase de planificación corregidos antes de implementar** —una dependencia
de runtime no declarada, un redondeo dominio↔columna que habría roto la propia idempotencia
que este paso existe para garantizar, y la puerta de tests siempre verde—, más una deriva
tareas↔diseño detectada al implementar. Los cuatro, en `docs/AI-NOTES.md`.

Artefactos del ciclo en Engram: exploración obs #112, decisiones de producto obs #113
(revisión 4), investigación obs #114 (`partial`), propuesta obs #115, diseño obs #116, spec
obs #117, tareas obs #118 y progreso de `sdd-apply` obs #119.

---

## [x] 1.8 · Bloqueo de candidatos

```text
Implementa la fase de bloqueo de la deduplicación en packages/core y packages/db:
generación de pares candidatos mediante consulta SQL, por proximidad geográfica,
banda de precio y margen de superficie, usando el índice espacial.

Los umbrales deben ser parámetros configurables, no constantes en el código:
se van a ajustar empíricamente sobre los datos.

Añade un comando que, sobre los datos ya ingeridos, muestre cuántos pares
candidatos genera cada combinación de umbrales, para poder calibrarlos.
```

**Revisar.** El número de candidatos. Si es enorme, el bloqueo es demasiado laxo; si es cero,
demasiado estricto o las coordenadas están ofuscadas.

**Notas:**

Ciclo SDD completo (explore → preproposal → proposal → spec → design → tasks → apply) bajo
Strict TDD, `size:exception` aceptado por el responsable (obs #130). `sdd-apply` corrió en dos
batches — el primero interrumpido por un límite de tasa del proveedor a mitad de la fase 2, el
segundo lo retomó verificando el árbol de trabajo real en vez del checkpoint persistido. Ver
`docs/PROMPTS.md` para el ciclo completo.

**Corpus (R2, decisión de diseño heredada).** El corpus real de la aceptación del paso 1.7
tiene 50 anuncios, una sola zona (Granada), 0/50 con coordenadas ofuscadas. Los conteos de
calibración a este tamaño son comparaciones *relativas* entre combinaciones de umbrales, no un
radio calibrado en sentido estadístico — no hay suficiente volumen para que un umbral concreto
tenga significado por sí solo. La calibración con valores concretos frente al corpus real
queda pendiente hasta que exista un corpus mayor.

**Qué prueban de verdad los dos índices (D-T2), y qué no.** `CHK-PARTIAL-IDX` (comprobación
sobre `toSQL()`, sin planificador) demuestra que `is_current` se emite de forma que el índice
parcial de precio/superficie es *matchable* — sigue en verde y es la prueba vinculante.
`CHK-GIST-SELFJOIN` (plan real a ~2000 filas, radio estrecho/banda ancha) demuestra que el
índice GiST se usa de verdad, pero solo después de reescribir el autojoin como una subconsulta
`LATERAL` correlacionada con una barrera de optimización interna (`.limit()`) — un self-join
plano, con el predicado geográfico en el `WHERE` o en el `ON` del `JOIN`, NO basta: Postgres
reordena libremente el árbol de `INNER JOIN` y prefiere el índice de precio por una
subestimación de coste, medido dos veces contra Postgres real. Esa misma reescritura, aplicada
con `FB-GIST-NOT-CHOSEN`, deja `CHK-PRICE-IDX` (radio ancho/banda estrecha) sin poder
demostrarse con esta forma de consulta — se retiró la aserción per `FB-PARTIAL-IDX-NOT-CHOSEN`
(no se relajó, se eliminó), y **no se reclama en la memoria del TFM** que el índice parcial se
elija en ese régimen. Detalle completo en decisiones 042-045, `docs/DECISIONS.md`.

**Escrituras.** Este cambio escribe cero filas en cualquier tabla — es una consulta de
lectura, tal como especifica el diseño.

**Corpus real perdido durante la sesión.** La suite de tests de `packages/db` trunca la base
de datos apuntada por `DATABASE_URL` (mecanismo preexistente, no introducido por este paso).
Los 50 anuncios reales de la aceptación del paso 1.7 fueron sustituidos por un corpus
sintético de 2000 filas al ejecutar las pruebas de plan de consulta de este mismo paso. La
evidencia de aceptación del 1.7 sobrevive solo en Engram (obs #122), no de forma reproducible
en la base de datos. Restaurar el corpus real cuesta cuota facturable (~2 peticiones, un
barrido nuevo) — decisión del responsable del proyecto, no ejecutada en esta sesión. Registrado
como decisión 046 en `docs/DECISIONS.md` y como incidente en `docs/AI-NOTES.md`.

**Verificación: FAIL en la primera pasada, bloqueo corregido.** `sdd-verify` encontró un
hallazgo crítico: la aserción negativa de `CHK-GIST-SELFJOIN` era vacua. Comprobaba
`not.toContain('Seq Scan on listings')` sobre un `EXPLAIN (FORMAT JSON)`, y ese literal no
existe en formato JSON, así que no podía fallar nunca — ni siquiera con el plan que
`FB-GIST-NOT-CHOSEN` existe para impedir. La implementación de la consulta era correcta; lo
roto era la prueba. Corregido recorriendo el árbol del plan y comparando campos, acotado a la
propiedad que importa: el lado interno `b` entra por `listings_location_geography_idx` y nunca
se recorre secuencialmente (`a` sí, por ser la relación conductora del autojoin). La nueva
aserción se validó en rojo a propósito con `enable_indexscan=off` antes de darla por buena.
Añadida además la cobertura BT-2a a nivel de fila que el verificador echó en falta: los campos
de diagnóstico de un `CandidatePair` devuelto (`surfaceDeltaM2` nulo y lado ofuscado) solo
estaban probados de forma agregada. Suite de bloqueo: 18 tests. Incidente registrado en
`docs/AI-NOTES.md`.

**Criterio de aceptación leído contra datos reales (2026-09-15).** Con el corpus sintético
perdido, se autorizó un barrido nuevo de Idealista con corte explícito en `--max-requests 2`:
**2 peticiones facturables gastadas, 100 anuncios creados, 0 rechazados**, zona 18087 (Granada),
centro `37.1773,-3.5986`, radio 1500 m, operación `sale`. Corpus resultante: 100 anuncios,
100 con geometría, **0 con coordenadas ofuscadas**, 100 con superficie en la versión vigente.

Calibración sobre ese corpus (banda de precio 20 000 €, margen de superficie ±10 m²):

| Radio | Pares candidatos |
| ----- | ---------------- |
| 25 m | 4 |
| 50 m | 4 |
| 100 m | 7 |
| 250 m | 27 |
| 500 m | 36 |
| 1000 m | 80 |

**Ni enorme ni cero, y monótono con el radio: el bloqueo discrimina.** Con 100 anuncios hay
4950 pares posibles; a 1000 m el bloqueo deja 80, un 1,6 % del total. A 100 m deja 7. La curva
es utilizable para fijar umbrales empíricamente, que es exactamente lo que este paso tenía que
entregar. El `0` de coordenadas ofuscadas confirma por segunda vez, sobre un corpus real
distinto, la decisión de tratar `coordinates_obfuscated` como dimensión del informe y no como
rama del predicado (Q4 del pre-proposal, obs #127).

**Estado.** Implementado, verificado (`pass_with_warnings`, 0 bloqueos) y con el criterio de
aceptación leído sobre datos reales. Paso cerrado.

---

## [x] 1.9 · Estrategia de puntuación

```text
Implementa la primera DedupStrategy basada en reglas sobre datos estructurados,
según los criterios de docs/DECISIONS.md (decisión 006).

- Decisión por acumulación de señales; ninguna señal decide por sí sola.
- La dirección solo cuenta como señal fuerte si la coincidencia es exacta.
- Sin comparación de imágenes en esta fase.
- El resultado incluye siempre el desglose por señal, que se persiste en
  property_listings junto con la decisión y el nombre de la estrategia.

Añade tests con pares etiquetados, incluyendo negativos difíciles: anuncios del
mismo bloque con superficie y precio similares que son viviendas distintas.
```

**Revisar.** Los falsos positivos, que son la prioridad. Revisar a mano una muestra de los
grupos formados.

**Notas:**

Implementada `ruleBasedDedupStrategy` (`packages/core/src/strategies/rule-based/`): siete
señales estructuradas (distancia, precio, superficie, dirección en dos niveles, habitaciones,
baños) acumuladas por peso EFECTIVO —no por peso total configurado, decisión 049— más un veto
de solo rechazo sobre `propertyType`/`operation` (decisión 048). `classify` banda el resultado
en `accept`/`undecided`/`reject` sobre dos umbrales (0.45/0.82) y un piso de evidencia mínima
(≥3 señales, ≥55 de peso efectivo) que impide que una única señal maximal normalice a `accept`.

**Cifra de colisión de direcciones corregida.** La fase de exploración (`sdd-explore`) había
afirmado que la cadena `"Piso en Trafalgar, Madrid"` colisionaba en ~40% de los pares. Medido
directamente contra el fixture real (`apps/ingestion/test/fixtures/idealista/search-homes-
2026-09-10.json`): son **10 de 50 anuncios (20%)** y **4,7% de los pares (57 de 1225)** — la
cifra de exploración confundía una frecuencia por anuncio con una tasa de colisión por par,
que está ponderada por n². El riesgo en sí era real (esa cadena genera 45 pares de viviendas
distintas que una igualdad ingenua trataría como coincidencia fuerte), pero la magnitud estaba
inflada. Detalle en `docs/AI-NOTES.md`.

**El falso positivo irreducible (RDS-7).** Dos anuncios idénticos en TODOS los campos
estructurados que la estrategia evalúa normalizan a score exactamente 1.0 por construcción —
ningún umbral por debajo de 1.0 puede evitar que acepten. Documentado explícitamente en el
corpus (`hn-8-identico-en-todo-falso-positivo-irreducible`) como límite conocido de una
estrategia solo de datos estructurados, no como negativo difícil superado: distinguir ese caso
de una vivienda genuinamente distinta que comparte por casualidad cada campo evaluado exigiría
una señal de imagen, diferida por decisión 006. Detalle en `docs/AI-NOTES.md`.

**Esto prueba mecánica, no calibración.** El corpus de 24 pares etiquetados
(`packages/core/test/dedup-corpus.ts`) es construido a mano, no muestreado: demuestra que la
estrategia hace lo que dice que hace (desglose completo, normalización por peso efectivo,
piso de evidencia, veto, bandeado), nunca que los pesos y umbrales concretos (versión 1.0.0)
sean los correctos a escala real. Ningún peso ni ninguno de los dos umbrales está validado
contra evaluación real. La evaluación real —falsos positivos y falsos negativos medidos sobre
datos reales, revisados a mano— llega en ROADMAP 1.10.

---

## [x] 1.10 · Consolidación de viviendas canónicas

```text
Implementa la fase que agrupa listings en properties a partir de las decisiones
del deduplicador, y consolida los valores de la vivienda canónica.

El precio mostrado es el más económico del grupo. El resto de atributos se toman
del anuncio más completo y actualizado. Se conserva el acceso individual a cada
anuncio de origen.

Añade un comando para reprocesar la deduplicación completa sobre los datos ya
ingeridos, sin llamar a ninguna fuente externa.
```

**Revisar.** Que el reproceso funciona sin gastar cuota. Es lo que permitirá comparar
estrategias más adelante.

**Notas:**

Implementados `buildPropertyGroups`/`selectWinningListing` (`packages/core/src/consolidation/`),
la hidratación y el escritor transaccional (`packages/db/src/{hydration,consolidation}.ts`) y el
comando `reprocess` (`apps/ingestion/scripts/reprocess-dedup.ts`). **Los anuncios sin duplicado
detectado también se consolidan**: cada listing recibe exactamente una fila en
`property_listings`, singleton incluido, con un marcador `selfGroup` de peso 0 en `signals`
(decisión de diseño D6, spec revisión 2, arbitrada en obs #162 — ver el prompt de esta entrada
en `docs/PROMPTS.md` para el razonamiento completo).

**La prueba de "cero cuota" (D11+D12) es doble y ninguna mitad basta por sí sola.** D12 es un
test de integración que corre con `fetch` sustituido para lanzar y ambas credenciales de
Idealista borradas del proceso: prueba que el camino REALMENTE EJECUTADO no llama a ninguna
fuente. D11 es una regla de eslint (`no-restricted-imports` sobre `**/sources/**`) que prohíbe
el import directo de cualquier módulo de `src/sources/**` desde `scripts/reprocess-dedup.ts` y
`src/dedup/**`: prueba la superficie de imports declarada, incluido código muerto que el test
nunca alcanzaría. **Ninguna cubre lo que la otra no cubre**: D12 no detecta un import nunca
ejecutado; D11 solo detecta la especificación textual del import, no el grafo de módulos
resuelto, así que un import transitivo (un módulo intermedio que a su vez importe de
`sources/`) queda fuera de su alcance. La verificación en tiempo de `apply` (tarea 4.8) confirmó
que el glob `'**/sources/**'` SÍ coincide con la forma relativa real
(`../src/sources/idealista/idealista-source.js`) bajo el minimatch instalado — se probó con una
importación deliberadamente violatoria, se confirmó el aviso de lint exacto, y se retiró. No
hizo falta ningún fallback.

**Obligación hacia adelante para ROADMAP 1.11 (N3).** Un único ganador por grupo (decisión 053)
significa que una propiedad puede quedar con un atributo `NULL` cuando un miembro no ganador sí
tenía ese dato y el ganador no. Un valor `NULL` en `bathrooms`/`propertyType` es invisible para
los filtros de «baños»/«tipo de inmueble» que 1.11 va a construir sobre estas mismas columnas.
No se rellena desde otro miembro en este paso — coste aceptado explícitamente, no un defecto.

**Obligación hacia adelante para ROADMAP 1.12 (R4).** `properties.id` no es estable entre
reprocesos (decisión 054, Q6): cada reproceso borra y reconstruye la caché completa con uuids
nuevos. Las páginas de detalle con URL propia que 1.12 va a construir no pueden usar
`properties.id` tal cual como parte de una URL durable.

**`packages/db`'s `vitest run` por defecto no prueba nada de este paso.** La puerta de tests que
sí lo hace es `pnpm --filter @buscahogar/db run test:consolidation` — la suite por defecto usa
la puerta `describeWithDb` que se salta en silencio sin base de datos, el mismo límite ya
documentado para el paso 1.8 (obs #129, nota A6). Confirmado directamente en la tarea 3.11 de
esta misma fase: la suite por defecto siguió en verde (29/29) sin ejercer ni una sola línea de
`hydration.ts`/`consolidation.ts`.

**`apps/ingestion` consume `@buscahogar/db` por su `dist/` compilado, no por su código fuente.**
Cualquier cambio en `packages/db`/`packages/core` necesita `pnpm --filter @buscahogar/db run
build` antes de que `apps/ingestion` (y, por la misma razón, `apps/web` en pasos futuros) pueda
verlo. La unidad D de esta fase lo sufrió directamente: el primer `test:db` contra el CLI recién
escrito falló con `TypeError: hydrateListingsForDedup is not a function` hasta reconstruir el
`dist/` desactualizado. Detalle en `docs/AI-NOTES.md`.

**El corpus real de Idealista (obs #142, 50 anuncios) ya no existe en la base de datos de
desarrollo.** Verificado directamente contra el contenedor `buscahogar-db-1`: `listings`,
`listing_versions`, `properties` y `sources` están en cero filas; solo `zones` conserva una fila.
La causa, con certeza razonable y no una simple sospecha: la decisión 046 (sin base de datos de
test separada) combinada con el número de ejecuciones de suites contra base de datos real que
este cambio —el mayor del arco, con tres configuraciones fail-loud distintas en `packages/db` y
`apps/ingestion`— disparó en una sola sesión, cada una truncando la base compartida. **Esto tiene
una consecuencia directa para la honestidad de la memoria del TFM: el agrupamiento no trivial
(D2/D3, cuando un componente reúne más de un anuncio) quedó demostrado exclusivamente contra
datos sembrados a propósito** — 18 tests puros de la Unidad B y 14 tests de integración de la
Unidad C, todos con corpus construido a mano para forzar el caso multi-miembro — **nunca contra
el corpus real**, que en su estado anterior (50 códigos de anuncio distintos entre 50 anuncios,
obs #142) probablemente no formaba ningún grupo de más de un miembro de todos modos. La ejecución
manual del comando `reprocess` contra la base de datos real (tarea 4.12) solo pudo demostrar la
forma y la finalización del informe (`listingsConsidered: 0`), no una agrupación no trivial sobre
datos reales — y no puede volver a intentarse sin volver a gastar la cuota facturable que costó
obtener esos 50 anuncios originalmente. Ningún paso posterior debe presentar el agrupamiento como
validado contra datos reales a partir de esta sesión.

---

## [x] 1.11 · Búsqueda y listado en Next

```text
Implementa la búsqueda en apps/web:

- Página de resultados como Server Component que consulta packages/db
  directamente, sin capa de fetching en cliente.
- Filtros en search params: operación, ubicación, rango de precio, rango de
  superficie, habitaciones, baños, tipo de inmueble. Validados con Zod.
- Ordenación por precio, superficie y fecha de actualización.
- Cada resultado muestra los datos consolidados y en cuántas fuentes aparece.
- Imágenes remotas mediante la optimización de imágenes de Next, con los dominios
  de la fuente configurados.

Nada de TanStack Query ni Zustand. El estado de búsqueda vive en la URL.
```

**Revisar.**

- Que una búsqueda es compartible copiando la URL.
- Que no hay llamadas a la API externa desde `web`.
- **MANUAL ACCEPTANCE (sin mecanismo de test, arbitraje obs #175):** el bundle de cliente no
  contiene la credencial de base de datos (requiere inspeccionar un `next build` de producción
  real). El rol de solo lectura rechaza un intento de escritura (requiere el rol real,
  prerrequisito del mantenedor). Abrir la URL de resultados en una sesión de navegador limpia
  reproduce exactamente la misma búsqueda (filtros/orden/página visibles e idénticos).

**Notas:**

Paso **planificado, no implementado**, el 2026-09-16. Ciclo SDD detenido tras el arbitraje, a
petición del usuario por cuota, en un límite limpio: no se ha ejecutado `sdd-tasks` ni se ha
escrito código. Artefactos en Engram: `explore` (#169), `preproposal-state` (#170 rev 2),
`proposal` (#171), `design` (#173), `spec` (#174 rev 2), `arbitration` (#175).

**Tres decisiones de producto, escaladas en un único prompt agrupado y confirmadas por el
usuario antes de la propuesta:**

- **PD-1, frontera de credenciales.** `apps/web` recibe su propio `DATABASE_URL` respaldado por
  un rol de PostgreSQL de solo lectura, nunca `NEXT_PUBLIC_*`. Obliga a enmendar la decisión 015
  (ver desviaciones). Descartado: el mismo `env_file` que `ingestion` (concede escritura
  innecesaria) y mantener la prohibición literal (haría el paso inimplementable).
- **PD-2, imágenes dentro del alcance.** El `thumbnail` de Idealista se captura de extremo a
  extremo y las filas existentes se rellenan con un backfill desde `listing_versions.raw`, que
  **no gasta cuota**: `rawElementSchema` es `z.looseObject` y ya preservaba la clave.
- **PD-3, filtro de ubicación por centro + radio** sobre `properties.locationGeography`, la
  única geografía con datos reales. `locationId` está a `NULL` en el 100 % de las filas.

**Siete decisiones técnicas delegadas a la propuesta (A-1…A-7):** recuento de fuentes como
`COUNT(DISTINCT listings.source_id)` en proyección correlacionada; NULL excluido mientras su
filtro está activo, sin rama de rescate; `NULLS LAST` explícito con desempate por uuid;
paginación por offset con tope duro y `hasNextPage` en vez de total; índices **re-aplazados**
con disparador de medición registrado (cierra la delegación de la decisión 051); esquema de
frontera nuevo en `packages/core` con parseo nombrado en vez de `z.coerce`; y `thumbnailUrl`
como `identity-column`.

**A-7 es la decisión que protege el histórico.** `VERSION_COLUMN_FIELDS` se deriva de
`LISTING_FIELD_POLICY`, así que clasificar el thumbnail como `version-column` habría metido cada
recorte de imagen del portal en la detección de cambios y habría fabricado filas falsas en
`listing_versions`. Coste aceptado: el thumbnail se congela en la primera vista.

**Prerrequisito humano que bloquea `sdd-apply`:** crear el rol de PostgreSQL de solo lectura y
poner su URL en el `.env` de la raíz como `WEB_DATABASE_URL` y en `apps/web/.env.local` como
`DATABASE_URL`. El agente no puede escribir ninguno de los dos ficheros.

**Previsión de tamaño: ~1364 líneas frente al presupuesto de 800.** Con `single-pr`, la decisión
de `size:exception` queda pendiente y debe tomarse antes de aplicar. Alternativa en tres tramos,
cada uno bajo presupuesto, registrada en la propuesta: thumbnail + backfill (~345),
core + db + spatial (~515), web + docs (~500).

**Tres escenarios del spec quedan como aceptación manual**, no como test, y pertenecen a la
lista de «Revisar» de arriba: que el bundle de cliente no contiene la credencial, que el rol de
solo lectura rechaza una escritura, y que abrir la URL en una sesión limpia reproduce la
búsqueda. Los otros tres que no tenían mecanismo se re-anclaron a comprobaciones estáticas o a
una función pura, sin añadir jsdom.

**Entradas pendientes en `DECISIONS.md` (056–060), a escribir durante `sdd-apply`:** 056
frontera de credenciales (enmienda la 015), 057 propiedad del esquema y la coerción de search
params (enmienda la 030), 058 semántica de la consulta de búsqueda, 059 clasificación del
thumbnail, 060 re-aplazamiento de los índices.

**Implementación — `sdd-apply`, 2026-09-17. Código completo para las 39 tareas del checklist;
verificación honestamente parcial por dos bloqueos ajenos al código escrito, no simulados:**

1. **Docker Desktop no está disponible en este entorno de ejecución.** Ningún test respaldado
   por PostgreSQL real pudo ejecutarse — ni los nuevos (`backfill-thumbnails.db.test.ts`) ni los
   YA EXISTENTES antes de este cambio (`spatial.test.ts`, `schema.test.ts`, `seed.test.ts`,
   `listing-writer.db.test.ts`, etc. — los 25 tests fail-loud de `apps/ingestion` y los
   correspondientes de `packages/db` fallan con `ECONNREFUSED`, confirmando que el bloqueo es de
   infraestructura, no una regresión de este cambio). La migración `0006` se generó
   (`drizzle-kit generate`) y `packages/db` compila limpio contra ella, pero **no se aplicó**
   (`pnpm db:migrate` requiere la base de datos viva). Consecuencia práctica: quien reanude este
   paso debe levantar `docker compose up -d`, ejecutar `pnpm db:migrate`, y entonces sí correr
   `pnpm --filter @buscahogar/ingestion test:db` para obtener la evidencia real de
   `backfillThumbnails` contra PostgreSQL (el código y el test ya están escritos y typecheckan
   limpio).
2. **El prerrequisito humano de WU3 sigue sin resolverse**: el rol de PostgreSQL de solo lectura
   y su URL en `.env`/`apps/web/.env.local` no existen todavía. Todo el código de WU3 que NO
   depende de una credencial real está escrito y probado (el camino fail-loud de
   `apps/web/src/server/db.ts`, las dos pruebas estáticas, el helper puro de miniatura); lo que
   falta son exclusivamente las tres comprobaciones de aceptación manual ya listadas arriba.

Todos los tests que SÍ pueden correr sin Docker pasan: `pnpm --filter @buscahogar/core test`
(380/380 incl. `search-query.schema.test.ts`), `pnpm --filter @buscahogar/ingestion test`
(231/231, excluye `test:db`), `pnpm --filter @buscahogar/db test` (29/29 sobre la config por
defecto, que excluye las suites fail-loud), `pnpm --filter @buscahogar/web test` (8/8).
`typecheck` y `lint` limpios en los cuatro workspaces tocados.

---

> **Cierre del paso (2026-09-17).** Los dos puntos de arriba que declaran Docker no disponible y
> el prerrequisito humano sin resolver eran ciertos cuando se escribieron, al final del primer
> lote de `sdd-apply`, y **han quedado superados**. Se conservan porque este registro es
> append-only. Estado final:
>
> - **39/39 tareas.** Docker operativo, migración `0006` aplicada, rol `web_readonly` creado y
>   probado, `DATABASE_URL` de `apps/web` apuntando a él.
> - **720 tests en verde**: core 383 · db 54 · ingestion 231 + 29 (BD) · web 8 ·
>   consolidación 15. `typecheck` sin errores, `lint` en exit 0.
> - **Tres defectos encontrados al ejecutar la aplicación por primera vez**, no por los tests:
>   la subconsulta del recuento de fuentes era SQL inválido (Postgres 42702) y la búsqueda no
>   había funcionado nunca; `result-card.tsx` importaba con sufijo `.js` que Turbopack no
>   resuelve; y el `:?` del compose. Los tres en `AI-NOTES.md` y en la tabla de desviaciones.
> - **`sdd-verify` devolvió `fail`** con 3 bloqueantes: escenarios de la especificación sin
>   ningún test que los ejecutara (tope de página, congelación del thumbnail al re-ver, thumbnail
>   consolidado del ganador). Confirmó de forma independiente los 715 tests de entonces y rehizo
>   dos sabotajes por su cuenta. Los tres huecos se han cubierto después con tests verificados en rojo: `PERSIST-3b`, `PROP-4a` y el bloque del tope de página.
> - **Re-ejecución de `sdd-verify` hecha: 0 bloqueantes, 0 hallazgos críticos.** Rehízo por su
>   cuenta el ciclo sabotaje→rojo→revertir de `PERSIST-3b` y descartó que `PROP-4a` fuera
>   tautológico (`fetchWinnerAttributes` y `fetchGroupMinPriceCents` son caminos independientes).
>   El veredicto nativo sigue siendo `fail` por un motivo estructural, no por un defecto:
>   `gentle-ai sdd-verify-validate` exige totales al 100 % de requisitos y escenarios, y **tres de
>   los escenarios están marcados MANUAL ACCEPTANCE en la propia especificación**, así que ningún
>   test puede cubrirlos. El 100 % es inalcanzable en este paso por construcción.
> - **El riesgo de los escenarios cubiertos solo por `.toSQL()` se ha cerrado en su parte de más
>   valor**, por decisión del mantenedor, en vez de archivarse como excepción. `search.db.test.ts`
>   pasa de 4 a 7 casos ejecutados contra Postgres, los tres nuevos verificados en rojo:
>   exclusión de NULL con el filtro activo (y su inclusión con el filtro ausente, que es la otra
>   mitad de la regla A-2), `NULLS LAST` en los dos sentidos con una fila de precio NULL real —el
>   caso DESC es el que importa, porque Postgres ordena NULLS FIRST por defecto ahí— y pedir una
>   página más allá de los datos dentro del tope. Total: **723 tests**.
> - La base de datos de desarrollo tiene 2 viviendas, restos de los tests. El corpus real se
>   borró durante el ciclo 1.10 y repoblarlo gasta cuota de Idealista.

**Cambio posterior (2026-10-06, paso D.9, decisión 177):** el recuento de fuentes de A-1 solo cuenta
las fuentes con algún anuncio `active` (`AND src_l."status" = 'active'` en la subconsulta), para
coincidir con la ficha (decisión 176). «En cuántas fuentes aparece» pasa a ser «en cuántas está
disponible».

## [x] 1.12 · Detalle y redirección a las fuentes

```text
Implementa la página de detalle de una vivienda: datos consolidados, galería de
imágenes, y el listado de todos los anuncios de origen con enlace a cada uno.

Cuando una vivienda proceda de varias fuentes, debe verse con claridad cuáles son
y qué precio ofrece cada una.
```

**Revisar.**

- **MANUAL ACCEPTANCE (sin mecanismo de test, arbitraje obs #193 AR-9):** el carrusel de
  `source-gallery.tsx` se desplaza correctamente con JavaScript deshabilitado (arrastre táctil /
  rueda + clic en las anclas `#source-slide-…`). Ninguna prueba de navegador en este stack lo
  observa; `renderToStaticMarkup` produce markup estático, no una interacción de scroll real.
  **PENDIENTE — nadie lo ha comprobado.** El paso se archivó sin esta revisión, por decisión
  explícita del mantenedor (2026-09-19). Lo único verificado es estructural: la página servida
  emite las utilidades `snap-x`, `snap-mandatory` y `snap-center` de Tailwind, y ningún fichero de
  `apps/web/src` declara `'use client'`. Que el desplazamiento funcione de verdad con JavaScript
  desactivado sigue sin observarse.
- **MANUAL ACCEPTANCE (misma arbitración):** el tono/maquetación de N=1 (una sola fuente) no se
  ve como una versión degradada de N>1. La mitad estructural (ninguna rama JSX condicionada a
  `sources.length === 1`) SÍ está cubierta por un test estático
  (`apps/web/test/no-single-source-branch.test.ts`); la mitad de percepción visual no.
  **PENDIENTE — nadie lo ha mirado.** El paso se archivó sin esta revisión, por decisión explícita
  del mantenedor (2026-09-19). La percepción visual no se ha juzgado. Además, cuando se juzgue será
  contra datos sintéticos: la única fila persistida es un fixture con URL de marcador
  (`https://example.test/anuncio`), porque el corpus real de 50 anuncios se perdió en el paso 1.10 y
  recuperarlo cuesta cuota facturable.

**Notas:** El paso se completó a través de dos sesiones de `sdd-apply`:

**Sesión 1 (2026-09-18)**: WU1 (numPhotos) y WU2 (capa de consulta) completos, 28/54 tareas. Se
completó con evidencia contra Postgres real (88 tests en verde entre core, db, ingestion). Se
detectó un bloqueo de infraestructura AR-9 (Vite/Rolldown rechazando JSX en `.tsx`) pero no se
resolvió en esa sesión.

**Sesión 2 (2026-09-19)**: WU3 (23/23 tareas: página, galería, lista, header) completado. El
bloqueo AR-9 se resolvió añadiendo `oxc.jsx: { runtime: 'automatic' }` a la configuración de
vitest (la clave correcta en Vite 8, que ignora `esbuild.jsx` cuando `oxc` está presente). Se
verificó primero con una prueba de humo aislada (`<div>hello</div>`) antes de tocar componentes
reales. Docker Desktop no estuvo disponible durante esta sesión, así que las cuatro puertas
fail-loud de `packages/db` no se pudieron re-ejecutar, pero se reportó honestamente como "no
ejecutado" (no "en verde").

**Sesión 3 (2026-09-19, `sdd-verify`)**: Independientemente de `sdd-apply`, la fase de verificación
re-ejecutó la suite completa en una máquina con Docker disponible:

- `pnpm test` → 739 tests (core 394, db 62, web 40, ingestion 243)
- `pnpm --filter @buscahogar/db run test:blocking` → 18 tests
- `pnpm --filter @buscahogar/db run test:consolidation` → 15 tests
- `pnpm --filter @buscahogar/db run test:detail` → 10 tests (nuevo en 1.12)
- `pnpm --filter @buscahogar/ingestion run test:db` → 32 tests

**Total: 814 tests, 0 fallos, 0 saltados.** Build `pnpm build` exitoso (next build con Turbopack).
`pnpm -r lint` y `pnpm -r typecheck` limpios. Todos los requerimientos de la spec (19 requisitos,
29 escenarios) verificados compliant. Todas las decisiones de arbitraje (obs #193/#194) verificadas
en código contra fuente, no contra narrativa. Ambas subconsultas correlacionadas ejecutadas contra
Postgres real (no `.toSQL()` solo) — misma lección que el paso 1.11 de DEFECT-1.

**Lo que se DECIDIÓ no entregar:**

La tarea pide "galería de imágenes" (`ROADMAP.md:1175`). La `developers.idealista.com` está tras
solicitud de socio (inaccesible 2026-09-19), sin endpoint de detalle documentado, sin términos de
licencia legibles, sin cuota conocida. Obs #189 (exploración del paso 1.5) capturó dos clientes
independientes de código abierto contra el endpoint real: ambos exponen solo `thumbnail` (URL única)
+ `numPhotos` (conteo), nunca un listado de fotos. **Que eso se implementa requiere el consentimiento
del socio de Idealista y constituye su propio paso en la hoja de ruta, no una responsabilidad del
detalle de 1.12.**

Lo que SÍ se entregó: un carrusel de una imagen por fuente + recuento de fotos (fechado, porque se
capturó en la primera sighting) + enlace de redirección a cada anuncio de origen. Decisión 063
registra el alcance real vs. la expectativa del enunciado.

**Estado de tareas:** 54/54 del checklist original, más 2 pruebas estáticas añadidas como evidencia
(confirmación de `notFound()` y ausencia de rama por `sources.length === 1`) — 814 tests en verde.
Dos escenarios permanecen como MANUAL ACCEPTANCE por diseño (arriba) — genuina limitación de
interacción de navegador, no un hueco.

El paso está **ARCHIVADO y CERRADO** per obs #202 (`sdd/property-detail-source-links/archive-report`).
La entrega ordinaria (commit/push/PR) sigue siendo decisión de política de repositorio.

---

## [x] 1.13 · Cobertura bajo demanda

```text
Implementa el mecanismo de cobertura bajo demanda de docs/ARCHITECTURE.md:

- Resolución de la ubicación introducida a un identificador canónico de zona, para
  que distintas formulaciones de la misma zona no generen barridos duplicados.
- Autocompletado de ubicación en la interfaz sobre zonas canónicas, en lugar de
  texto libre.
- Si la zona no está cubierta, se registra un coverage_job y la interfaz muestra
  el estado del proceso hasta que termina.
- El worker consulta coverage_jobs periódicamente y ejecuta barrido, normalización
  y deduplicación de la zona.
- Presupuesto diario de peticiones y tope de zonas nuevas por día y por sesión,
  con degradación explícita al alcanzarlo.
```

**Revisar.** Los límites de cuota, probándolos de verdad. Es lo que impide que una demo
descontrolada agote el mes.

**Notas:**

Paso **iniciado** el 2026-09-19 con el ciclo SDD completo (`/gentle-sdd-new`, cambio
`on-demand-coverage`): explore → research → propose → `sdd-spec`/`sdd-design` en paralelo →
arbitraje del orquestador → `sdd-tasks` → `sdd-apply` en cuatro unidades de trabajo
secuenciales (A→B→C→D, orden de seguridad, no de preferencia) → cierre de documentación →
`sdd-verify` (dos pasadas) → ronda correctiva → cierre final. **Paso cerrado el 2026-09-23**:
`sdd-verify` se ejecutó dos veces (Engram `sdd/on-demand-coverage/verify-report`, obs #231).
La primera pasada devolvió `FAIL` con dos hallazgos CRÍTICOS reales, ninguno relacionado con
las tareas 10.5/10.6; ambos se corrigieron en una ronda acotada (57 líneas, 3 ficheros) y la
segunda pasada devolvió `PASS WITH WARNINGS` — 0 bloqueantes, 0 críticos, 31/31 requisitos,
46/46 escenarios, 990/990 tests en verde sin ningún salto. Detalle completo de ambos
hallazgos críticos, de las cinco advertencias abiertas (W1-W3, W5, W6) y de la única
sugerencia (S1) en la propia obs #231; ver también la tabla de desviaciones más abajo.

`sdd-spec` y `sdd-design` se ejecutaron en paralelo y produjeron cinco contradicciones reales
entre ambos artefactos, arbitradas por el orquestador antes de `sdd-tasks` a favor del diseño
en los cinco casos — el diseño había leído el código real, la especificación había razonado
desde la prosa de la propuesta. Detalle completo, con las cinco reglas y el porqué de cada
una, en Engram `sdd/on-demand-coverage/arbitration` (obs #217); ver también la tabla de
desviaciones más abajo para la más peligrosa de las cinco (CR-15).

**Unidad A — catálogo de zonas** (migración `0008`, fases 1-5). Añade `centroid`,
`sweep_radius_m` y `search_name` a `locations`, un índice único completo en `coverage_jobs`,
y los módulos puros de conversión del catálogo INE+NGMEP (`apps/ingestion/src/catalogue/`).
**El catálogo importado real (~8.100 municipios) sigue sin existir**: ningún agente puede
descargar los ficheros NGMEP/INE reales (restricción R7 de la propuesta), así que
`packages/db/src/municipality-catalogue.generated.ts` se entrega como un placeholder
honestamente vacío. La fusión (`mergeCatalogues`) con un catálogo importado vacío es un
no-op, así que Granada sigue sembrándose exactamente como antes de este cambio. El
responsable del proyecto debe ejecutar
`apps/ingestion/scripts/import-municipality-catalogue.ts` contra los ficheros reales, tras
rellenar `NGMEP_FIELD_MAP`/`INE_REGISTER_FIELD_MAP` según las cuatro comprobaciones que cita
la cabecera de `ngmep-parse.ts`, para que el catálogo deje de estar vacío. Atribución
CC-BY/IGN añadida en `apps/web/src/app/layout.tsx` y `docs/ARCHITECTURE.md` (decisión 067).

**La duda que la decisión 036 dejaba aplazada queda respondida.** Esa decisión no sabía si el
código de entidad del nomenclátor IGN/CNIG era compatible con el código INE de 5 dígitos de
`locations.ine_code` o un esquema paralelo incompatible. Fuente primaria (página de ayuda del
propio nomenclátor del INE, `https://www.ine.es/nomenclator/ayuda.htm`, obs #209 §Q3): el
código jerárquico completo es `provincia(2) + municipio(3) + EC + ES + NUC` — **el mismo
código de municipio de 5 dígitos, con hijos añadidos detrás**, no un esquema paralelo. El
hueco que quedaba abierto desde el paso 1.7 sí es resoluble; lo que queda pendiente es
exclusivamente la importación que debe ejecutar el responsable del proyecto (párrafo
anterior), no ninguna duda de compatibilidad de esquema.

**Unidad B — presupuesto diario persistente** (migraciones `0009`/`0010`, fases 6-7).
`reserveDailyBudget`/`reconcileDailyBudget` en `packages/db/src/budget-ledger.ts`, ledger
`daily_request_budget` que sobrevive a un reinicio del proceso. **Corregida tras
verificación independiente del orquestador, antes de asentar el trabajo**: la primera
versión no aplicaba el tope en la primera reserva de cada día UTC — ver
`docs/AI-NOTES.md`, entrada de esta misma fecha, para el relato completo con la causa
raíz (un hueco del propio diseño, DD-12) y la segunda corrección anidada que salió al
probar la primera contra Postgres real.

**Unidad C — worker de cobertura** (fases 8-9). `apps/ingestion/src/sweep/coverage-worker.ts`
sustituye el `main()` placeholder; reutiliza `composeStore`/`runSweep`/`buildReport` tal cual
los usa la CLI de un solo barrido, sin reescribirlos. Presupuesto comprobado antes de
reclamar el job (nunca infla `attempts` de un job nunca intentado). Deduplicación global tras
cada barrido, coalescida a lo sumo una vez por ciclo (decisión 068).

**Unidad D — disparador web** (fases 10-14). Autocompletado server-rendered sobre zonas
canónicas (sin JavaScript de cliente salvo el único componente ya permitido para el estado
del job), registro de `coverage_job` por un segundo rol de PostgreSQL `INSERT`-only
(decisión 064), degradación explícita con aviso nombrado cuando el tope de zonas nuevas del
día está agotado (decisión 065 para el estrechamiento del test de directivas de cliente).
**36/36 tareas hechas.** Las dos últimas, exclusivas del responsable del proyecto y que
ningún agente podía completar, ya están cerradas: **10.5**, aprovisionar el segundo rol de
PostgreSQL (`INSERT` solo sobre `coverage_jobs`) y escribir `WEB_COVERAGE_DATABASE_URL` en
el `.env` de la raíz — hecho por el responsable del proyecto fuera de banda; y **10.6**,
ejecutar en verde el test de privilegio negativo que lo comprueba
(`apps/web/test/db/coverage-role-privileges.test.ts`, 7 casos) — ejecutado por primera vez en
la segunda pasada de `sdd-verify`, 7/7 en verde. Esa misma pasada encontró que el rol de solo
lectura de la decisión 056, vigente desde el paso 1.11, nunca había tenido una prueba
equivalente (hallazgo W5); esta sesión de cierre añade
`apps/web/test/db/readonly-role-privileges.test.ts` (7 casos, `INSERT`/`UPDATE`/`DELETE`
rechazados con `42501` sobre `coverage_jobs` y `listings`) y versiona ambos conjuntos de
`GRANT` como un script de bootstrap committeado, `packages/db/sql/bootstrap-roles-grants.sql`
(decisión 069) — nunca crea roles ni contraseñas, sigue siendo tarea manual del responsable
del proyecto aprovisionarlos.

Registro completo de evidencia TDD, ficheros cambiados y desviaciones (todas explícitas,
ninguna oculta) por unidad en Engram: `sdd/on-demand-coverage/apply-progress` (obs #220,
unidades A y B), `apply-progress-2` (obs #223, unidad C), `apply-progress-3` (obs #226,
unidad D), `apply-progress-5` (obs #232, ronda correctiva de `sdd-verify`) y
`apply-progress-6` (cierre del hallazgo W5). Decisiones registradas: 064 a 069
(`docs/DECISIONS.md`), seis entradas consecutivas tras la 063.

**Gates finales de esta sesión de cierre** (`docker compose ps` comprobado en vivo al empezar,
no heredado de una sesión anterior — `buscahogar-db-1`, sana): `pnpm lint` limpio en los cinco
workspaces; `pnpm typecheck` limpio en los cinco; `pnpm -r test` en verde — core 416, db 112,
ingestion 294, web 74 pasados + 7 saltados (896 en total, cero llamadas reales a la API de
Idealista). Las cuatro suites respaldadas por Docker (`db` `test:blocking`/`test:consolidation`/
`test:detail`, `ingestion` `test:db`) pasaron en verde ejecutadas **una a una**, tras detectar
que ejecutarlas en paralelo contra la base de datos compartida (decisión 046: no hay base de
datos de test separada) produce un fallo de clave foránea espurio por condición de carrera entre
suites que truncan y siembran la misma base — no un defecto real. Resultado final, secuencial:
18/18 + 15/15 + 10/10 + 44/44, todo en verde.

**Gates de la sesión de cierre final (2026-09-23, cierre del hallazgo W5)**:
`docker compose ps` sana en vivo. `pnpm build` (workspace completo) en verde. `pnpm lint`/
`pnpm typecheck` limpios en los cinco workspaces. `pnpm -r test`: core 416, db 112,
ingestion 294, web 88, **cero saltos** (910 en total, sube desde 903 por los 7 casos nuevos
de `readonly-role-privileges.test.ts`). Las cuatro suites Docker, en secuencia: 18/18 + 15/15
+ 10/10 + 44/44. **Total: 997/997, cero fallos, cero saltos** — sube desde el baseline 990/990
de `sdd-verify` por esos mismos 7 casos. `packages/db/sql/bootstrap-roles-grants.sql`
(decisión 069) se aplicó contra la base viva (`GRANT`×4 + `ALTER DEFAULT PRIVILEGES`×1, sin
error) y `has_table_privilege()` confirmó que `web_coverage` conserva exactamente `INSERT`
sobre `coverage_jobs` y nada más, y que `web_readonly` conserva `SELECT` sobre
`coverage_jobs`/`listings`/`daily_request_budget` (prueba directa de que
`ALTER DEFAULT PRIVILEGES` alcanza tablas posteriores) y ninguna escritura —
`information_schema`/`\dp` vetados por este entorno, `has_table_privilege()` no.

**Continuación 2026-09-23 — catálogo importado real, deja de ser el placeholder vacío.** El
responsable del proyecto entregó los ficheros reales del NGMEP
(`docs/BD_Municipios-Entidades/MUNICIPIOS.csv` + `PROVINCIAS.csv`, 202603_NGMEP.mdb, marzo
2026; nunca commiteados, ver `.gitignore`). El conversor (`apps/ingestion/src/catalogue/`) se
adaptó a su forma real (decisión 070: se elimina la resolución de niveles ES/NUC, el radio se
deriva de `SUPERFICIE`, se activa la mitad de integridad `COD_PROV` de la puerta de provincia,
`diccionario26.xlsx` queda sin usar por redundante) y se ejecutó contra ellos:
`packages/db/src/municipality-catalogue.generated.ts` ya no es el placeholder vacío — **8132/8132
municipios, con centroide, 0 descartes de la puerta de cordura**. Detalle crítico verificado
test-first antes de tocar el parser: el fichero real usa coma decimal
(`LONGITUD_ETRS89_REGCAN95=-2,512507724`), que `Number`/`parseFloat` interpretan mal en
silencio — `apps/ingestion/src/catalogue/numeric.ts` (`parseCommaDecimal`) lo aísla y fue el
primer RED→GREEN de la sesión. Spot-checks contra coordenadas reales conocidas: Granada
(18087, -3.598691013/37.17428891), A Coruña (15030, -8.395825599/43.37149478, prueba de
codificación Latin-1 con nombre bilingüe) y Donostia/San Sebastián (20069, -1.985720943/
43.32152279). Base de datos re-sembrada desde cero (residuo de test purgado primero):
`locations`/`zones` = 8132/8132, 0 sin centroide, 0 coordenadas fuera de la caja de España.
El test real de fusión (`packages/db/test/catalogue-merge.test.ts`) confirma contra el dato
importado de verdad, no un fixture sintético, que Granada conserva su cita hand-cited Y gana
el centroide/radio reales. Gates: `pnpm build`/`lint`/`typecheck` limpios en los cinco
workspaces; `pnpm -r test` — core 416, ingestion 310, web 88 en verde; **`packages/db`
en ROJO** (4-5 de los 6 tests de `seed.test.ts`, ver tabla de desviaciones — hallazgo real,
no corregido, fuera del alcance del conversor); las cuatro suites Docker, en secuencia:
18/18 + 15/15 + 10/10 + 44/44, todas en verde (ninguna llama a `seedReferenceData()` sin
catálogo explícito). Detalle completo en `docs/PROMPTS.md`, entrada de esta fecha.

---

## [x] 1.14 · Segunda fuente

**Depende de** los accesos pendientes. Si no llegan, usar la alternativa prevista en
`DECISIONS.md`: feeds de sindicación o dataset con esquema distinto.

```text
Implementa un segundo adaptador contra la interfaz PropertySource, con un esquema
de datos claramente distinto al de la primera fuente.

El objetivo es validar que la abstracción funciona: añadir esta fuente no debe
requerir modificar packages/core, packages/db ni apps/web. Si algo del núcleo
necesita cambiar, dímelo antes de hacerlo, porque significa que la abstracción
está mal planteada.
```

**Revisar.** Qué ficheros ha tocado. Si ha modificado el núcleo, es un hallazgo relevante
para la memoria: anotarlo en `DECISIONS.md`.

**Notas:**

Los accesos pendientes no llegaron (misma situación que registra `DECISIONS.md`, "Pendientes
de decidir"): se usó la alternativa ya prevista, un feed XML de sindicación de esquema
claramente distinto al de Idealista (JSON paginado por API → XML de dump completo, filtrado
de área DENTRO del propio adaptador en vez de en el servidor de la fuente). Ciclo SDD completo
(`/gentle-sdd-new`, cambio `second-property-source`): explore → research (con huecos
documentados, G1-G5) → propose → spec + design en paralelo → `sdd-tasks` (pronóstico de
presupuesto "High", `size:exception` aceptado explícitamente por el responsable del proyecto
antes de aplicar) → `sdd-apply`, TDD estricto (RED→GREEN por módulo puro, confirmado con
ejecución real en cada ciclo, ver `docs/PROMPTS.md`, entrada de esta fecha).

**Confirmación de la garantía central de la propuesta**: `git status --porcelain --
packages/core packages/db apps/web` no produce ninguna salida — cero ficheros tocados bajo el
núcleo. `PropertySource<T>`/`ListingNormalizer<T>`/`SourcePage<T>`/`Listing`/`AreaQuery`
generalizaron sin ningún cambio.

**Ficheros tocados:**

- `apps/ingestion/package.json` — se añade `fast-xml-parser` fijado a `5.11.1` (única
  dependencia nueva); `pnpm-lock.yaml` actualizado en consecuencia.
- `apps/ingestion/eslint.config.mjs` — el glob del ban de bucles (decisión 021/diseño D6 del
  paso 1.6) se extiende a `src/sources/kyero/kyero-source.ts` y
  `src/sources/kyero/http-feed-fetcher.ts` (mismo criterio: superficies que orquestan la única
  petición del adaptador).
- `apps/ingestion/src/sources/kyero/` (nuevo, 10 ficheros): `raw-property.schema.ts` (Zod,
  helpers `numericText`/`signedNumericText`/`intText`), `feed-parser.ts` (fast-xml-parser@5,
  `XMLValidator` + `XMLParser` con `isArray`/`parseTagValue: false`), `area-filter.ts`
  (`haversineMeters`, `extractCoordinates`, `isInArea`, `mapOperation`, `isEligible`),
  `property-type-map.ts`, `normalizer.ts` (`KyeroListingNormalizer`), `cursor.ts` (codec de
  offset en memoria), `kyero-source.ts` (`createKyeroSource`, puerto `FeedFetcher` inyectado),
  `http-feed-fetcher.ts` (el único `fetch`, sin test dedicado — mismo precedente que
  `idealista/http-client.ts`), `errors.ts` (5 clases), `index.ts` (barril).
- `apps/ingestion/test/kyero-{feed,area-filter,normalizer,source}.test.ts` (nuevos, 87 tests) y
  `apps/ingestion/test/fixtures/kyero/feed-sample.{xml,meta.json}` (7 propiedades
  hand-authored, procedencia registrada — decisión 071).
- `docs/PROMPTS.md`, `docs/DECISIONS.md` (071-073), `docs/AI-NOTES.md`, este mismo paso de
  `docs/ROADMAP.md`.

**Gates:** `pnpm --filter @buscahogar/ingestion typecheck`/`lint` limpios; `pnpm --filter
@buscahogar/ingestion test` — 397/397 en verde (44 ficheros), suite completa del workspace,
sin red (`test/setup-no-network.ts` intacto). No hizo falta ejecutar ninguna suite respaldada
por Docker/PostgreSQL: este cambio no toca `packages/db`.

**Tamaño:** ~1418 líneas de código, tests y fixtures (excluyendo `pnpm-lock.yaml`) más ~256 de
documentación: ~1670 en total, frente a un pronóstico de diseño de ~790 y un presupuesto de
referencia de 800. El `size:exception` se aceptó antes de aplicar pensando en un exceso ligero;
el real duplicó el pronóstico, sobre todo por los tests (588 líneas) y el fixture comentado.
El registro nativo de intentos lo bloqueó (1728 líneas contadas frente al límite de 900 fijado)
y el responsable autorizó el reinicio para pasar a verificación. `sdd-verify`: PASS WITH
WARNINGS (11/11 requisitos, 15/15 escenarios; los dos avisos eran de esta documentación y
están corregidos).

**`docs/AI-NOTES.md`**: una entrada — se supuso una firma del callback `isArray` de
`fast-xml-parser@5.11.1` que no coincide con la real; los tests pasaban en verde y fue `tsc`
quien lo detectó. Una primera versión de estas notas afirmaba erróneamente que no había
hallazgos para `AI-NOTES.md`; la verificación lo detectó.

---

## [x] 1.15 · Seguridad y cierre de fase

```text
Repasa la aplicación contra la sección de seguridad de docs/ARCHITECTURE.md y
corrige lo que falte:

- Validación con Zod de toda entrada externa, search params incluidos.
- Ninguna credencial accesible desde apps/web ni en variables NEXT_PUBLIC_*.
- Rate limiting en los endpoints públicos.
- Cabeceras de seguridad y política de contenido.
- Secretos fuera del control de versiones.

Dime qué has encontrado antes de corregirlo.
```

**Notas:**

**Auditoría (`sdd-explore`, obs #255, corregida por obs #256).** Contra el checklist del propio
prompt:

- **Cumplido ya:** validación Zod de search params (`packages/core/src/schemas/search-query.schema.ts`);
  consultas parametrizadas vía Drizzle; `apps/web` ya usaba una credencial de PostgreSQL propia de
  solo lectura (no la de `apps/ingestion`); secretos ya fuera de control de versiones
  (`.env`/`.env.local` en `.gitignore`, `.env.example` sí presente en el repositorio —la
  exploración lo dio erróneamente por ausente en un primer pase, corregido en obs #256, ver
  `docs/AI-NOTES.md`).
- **Ausente por completo (gap real):** rate limiting — ni en PostgreSQL ni en el proxy; cabeceras
  de seguridad/CSP — ninguna presente; validación Zod de variables de entorno de `apps/web`
  (lectura manual con `if`/`throw`) y de los argumentos/filas CSV del conversor del catálogo
  municipal; guardia `server-only` — inexistente; rol de escritura acotado para el registro de
  cobertura bajo demanda por cliente — inexistente (la cobertura bajo demanda del paso 1.13 solo
  tenía el tope global, sin límite por cliente).

**Qué se construyó.** Ciclo SDD completo (explore → research → propose → `sdd-spec`/`sdd-design`
en paralelo → `sdd-tasks` → `sdd-apply`), desarrollado en tres unidades de trabajo (PR1-PR3) y
entregado en un único flujo sobre `feature-fase1` (ver la tabla de desviaciones):

- **PR1** (commits `c7d481a`-`558cb39`): política de ventana fija e identidad de cliente confiable
  puras en `packages/core`; tabla `coverage_client_quota` (clave `(key_hash, day)`, HMAC-SHA256
  de la identidad, nunca cruda) y su consumo atómico en `packages/db`; migración 0011; permisos
  del rol `web_coverage` ampliados a la nueva tabla; purga programada de ventanas cerradas
  añadida también al worker periódico de `apps/ingestion` (D9, decisión 082 — además de la purga
  perezosa en cada escritura, decisión 076).
- **PR2** (commits `48372b0`-`89f644c`): `env.ts` (Zod, `apps/web`), HMAC de la identidad de cliente,
  reordenación de `resolveCoverageForZone` (tope global de solo lectura antes que el consumo por
  cliente, decisión 079, con su propio outcome `client-cap-exhausted`), limitador de ventana fija
  en `apps/web/src/proxy.ts`, CSP estática + cabeceras OWASP en `next.config.ts`, guardia
  `server-only`, variables de entorno nuevas cableadas en `docker-compose.yml`.
- **PR3** (commits `9e9cac7`-`a37d975`): argumentos y filas CSV del conversor del
  catálogo municipal (`apps/ingestion`) validados con Zod en vez de a mano —
  `parseCatalogueImportArgs` (mismo patrón de tres pasos que `sweep/options.ts`,
  `blocking/options.ts`) y un esquema Zod por fila NGMEP con los tres campos numéricos delegados
  a `parseCommaDecimal` dentro de un `.transform()` (nunca `z.coerce.number()`, la trampa de la
  coma decimal ya documentada en `docs/AI-NOTES.md`, paso 1.13) — más el registro documental
  obligatorio de todo el paso.

**Retoques sobre lo entregado por `sdd-apply` (ninguno de producto, todos de fidelidad al
diseño ya decidido):** PR1, ajustes menores señalados por el validador (cast `::integer` en el
`DO UPDATE ... WHERE`, siembra de fecha UTC explícita en los tests, un comentario desactualizado).
PR2, dos correcciones reales del orquestador tras un FAIL del validador — la CSP se había
relajado de `frame-ancestors 'none'`/`X-Frame-Options: DENY` (diseño, decisión 080) a
`'self'`/`SAMEORIGIN` sin autorización (restaurado, decisión 084); y el limitador del proxy
indexaba por la IP cruda en vez de por su HMAC pese a que la tarea correspondiente estaba
marcada `[x]` (cableado añadido, con test de regresión nuevo). Detalle completo de ambos en
`docs/AI-NOTES.md`.

**Estado real.** 51/51 tareas completas. La 3.12 (`.env.example`) la aplicó el responsable del
proyecto, porque ningún agente tiene permiso sobre ficheros `.env*` (mismo bloqueo que las
tareas 10.5/10.6 del paso 1.13); se comprobó solo por `git status`, sin leer el contenido.
Al copiar el mismo bloque también en `.env`, una línea vacía duplicada anuló
`WEB_COVERAGE_DATABASE_URL` y destapó una prueba que fallaba en vez de omitirse (ver
`docs/AI-NOTES.md`); corregida. `sdd-verify` independiente: PASS, 11/11 requisitos, 25/25
escenarios, `pnpm test` 1104/1104 contra PostgreSQL real, typecheck, lint y `next build` limpios.

---

# Fase 2 — Profundización

## [ ] 2.1 · Ampliar el conjunto etiquetado

Trabajo manual, no de Claude Code. Objetivo: volumen suficiente de pares, con negativos
difíciles bien representados.

**Notas:**

---

## [x] 2.2 · Comparación de estrategias de deduplicación

```text
Implementa una segunda DedupStrategy con un enfoque distinto a la basada en
reglas, y un comando que ejecute varias estrategias sobre el mismo conjunto
etiquetado y reporte precisión, recall y F1 de cada una, además del efecto de
mover los umbrales.

La salida debe ser exportable para incluirla en la memoria.
```

**Notas:**

**Qué se construyó.** Ciclo SDD completo (explore → research → propose → `sdd-spec`/`sdd-design`
→ `sdd-tasks` → `sdd-apply` en dos lotes) entregado en 6 commits sobre `feature-fase2`:

1. Corpus etiquetado reubicado a `packages/core/src/evaluation/dedup-corpus.ts` (decisión 090),
   con un campo `truth: 'duplicate' | 'distinct'` de verdad terreno en sus 24 entradas —
   INDEPENDIENTE de `expected` (la banda diseñada de rule-based; decisión 089). Etiquetas
   confirmadas por el responsable del proyecto: **10 duplicate, 14 distinct** (obs #284).
2. `classify()` (rule-based) gana un segundo parámetro opcional `thresholds`, usado solo por la
   evaluación offline; `isVetoed`/`relativeDifference` extraídas para compartirse entre
   estrategias (decisión 088).
3. Segunda `DedupStrategy` — Fellegi-Sunter con niveles graduados y m/u fijados a priori
   (`probabilistic-fellegi-sunter`, decisiones 085-087).
4. Métricas de evaluación puras (`wilsonInterval`, `computeMetrics`) y `evaluateStrategy` con una
   rejilla de sweep por defecto de 20 combinaciones de umbrales (decisión 089/091).
5. CLI de comparación en `apps/ingestion`, sin base de datos ni red (`pnpm --filter
   @buscahogar/ingestion compare-strategies`), exportable en Markdown, JSON o CSV, con caveat de
   muestra pequeña en los tres formatos (decisión 091).
6. Este registro documental.

**Resultado real de la comparación** (corpus de 24 pares, ejecución real de la CLI a fecha de
cierre de este paso): a los umbrales por defecto de cada estrategia —

| Estrategia | Umbrales | Precisión | Recall | F1 | Tasa indecisos |
|---|---|---|---|---|---|
| rule-based-structured | high=0.82, low=0.45 | 0.8889 | 0.8000 | 0.8421 | 0.3333 |
| probabilistic-fellegi-sunter | high=0.95, low=0.50 | 0.8000 | 0.4000 | 0.5333 | 0.2917 |

Sobre este corpus de 24 pares, rule-based domina en recall y F1: la exigencia implícita de FS de
al menos tres campos fuertes de acuerdo (decisión 087, sin piso de evidencia explícito pero con el
mismo efecto por aritmética de `M`) deja 6 de los 10 duplicados reales como `undecided`, frente a
solo 2 de rule-based. Ambas estrategias comparten el mismo falso positivo irreducible (`hn-8`,
RDS-7) y el mismo falso negativo por evidencia insuficiente (`md-4`). El caveat de muestra pequeña
(n=24, parámetros fijados a priori, sin calibrar) se reproduce en los tres formatos de salida.

**Workload/tamaño.** `sdd-tasks` pronosticó `400-line budget risk: High` (~1900-2100 líneas
estimadas). El responsable del proyecto aceptó `size:exception` en una sola PR de 6 commits de
trabajo (sin ramas nuevas), en vez de PRs encadenadas. Tamaño real, `git diff --shortstat
c247b8e..HEAD`: ver la entrada de `AI-NOTES.md`/Engram de este paso para la cifra exacta.

**Verificación final.** `pnpm test`/`pnpm typecheck`/`pnpm lint`/`pnpm build` en la raíz, en
verde. La CLI se ejecutó realmente en los tres formatos sin `.env` ni base de datos configurada
(`DATABASE_URL` desactivada explícitamente en una de las ejecuciones), exit 0. `git diff --stat
c247b8e -- apps/ingestion/src/dedup/reprocess-core.ts` confirmó cero cambios: producción sigue
usando rule-based con los umbrales por defecto, sin excepción (decisión 088). Ningún módulo nuevo
importa `fetch`/`http`/`pg`/`drizzle`/`@buscahogar/db`.

**Corrección post-verify (WARNING-1, decisión 092).** `sdd-verify` detectó que el FN/TN expuesto en
los tres formatos no reconciliaba con el recall/precisión mostrados en la misma fila: por ejemplo,
la fila por defecto de rule-based mostraba `false_negative=0` con `recall=0.8000`, un resultado
irreconstruible sin sumar a mano la columna `undecided_duplicate`. Corregido solo en la capa de
render (`apps/ingestion/src/strategy-comparison/render.ts`), sin tocar `packages/core` ni ningún
valor de P/R/F1/tasa de indecisos/Wilson. Cifras reales expuestas tras la corrección, mismos
umbrales por defecto que la tabla de arriba:

| Estrategia | TP | FP | FN (incl. indecisos) | TN (incl. indecisos) | Suma |
|---|---|---|---|---|---|
| rule-based-structured | 8 | 1 | 2 | 13 | 24 |
| probabilistic-fellegi-sunter | 4 | 1 | 6 | 13 | 24 |

`recall=TP/(TP+FN)` y `precision=TP/(TP+FP)` ahora se reconstruyen directamente desde estas cuatro
columnas visibles, en los tres formatos.

---

## [x] 2.3 · Comparación de imágenes

```text
Añade la comparación de imágenes como señal adicional mediante perceptual hashing,
teniendo en cuenta que cada portal reescala y recomprime, por lo que la comparación
exacta no sirve.

Mide su aportación real frente a la deduplicación basada solo en datos
estructurados, sobre el mismo conjunto etiquetado.
```

**Notas:**

**Qué se construyó.** Ciclo SDD completo (explore → research → preproposal en dos rondas de
decisiones de producto → spec/design corregidos tras una ronda de validación → `sdd-tasks` →
`sdd-apply` en varios lotes con una puerta de revisión fotográfica del responsable del proyecto)
entregado en 5 slices de commit sobre `feature-fase2` (decisiones 093-099):

1. `packages/core/src/strategies/image/`: comparador de Hamming puro, mapeo de nivel/razón
   solo-positivo, formato/parseo determinista del desglose, decorador `withImageSignal`,
   exclusión del piso de evidencia de rule-based — cero dependencias nativas ni de I/O.
2. `apps/ingestion/src/image-hash/`: pipeline sharp + DCT pHash 64-bit propio (recorte 5%,
   escala de grises, 32×32, umbral de entropía), `sharp` fijado en `0.34.2` como única
   dependencia de producción nueva.
3. 18 fotos CC0-1.0/PDM-1.0 de Wikimedia Commons (12 evaluación, 6 calibración, procedencia en
   `provenance.json`), asignación pareja↔imagen congelada antes de generar ningún hash de
   evaluación, calibración real del umbral sobre el conjunto de calibración por separado.
4. Ablación en el CLI de comparación (ROADMAP 2.2): 4 filas (estructurado y +imagen, por
   estrategia), columnas CSV/JSON nuevas, tabla de cambios de banda, test de determinismo del
   hash contra los fixtures comitados.
5. Este registro documental.

**Umbral calibrado.** `T = min(10, dNegMin − 2)` sobre el conjunto de calibración separado (6
fotos base, 48 pares positivos, 15 negativos) — nunca sobre las 24 parejas de evaluación (D8).
Resultado real: `dNegMin = 20`, así que `T = 10` (rama fija, no `dNegMin − 2`). Recall positivo a
`T`: **41/48 = 85,4%**. Procedencia: decisión 097.

**Resultado real de la ablación** (ejecución real del CLI, corpus de 24 pares, umbrales por
defecto de cada estrategia): la señal de imagen **no cambia ninguna banda** — `bandChanges` vacío
para ambas estrategias, y las matrices de confusión con y sin imagen son idénticas:

| Estrategia | TP | FP | FN (incl. indecisos) | TN (incl. indecisos) |
|---|---|---|---|---|
| rule-based (con y sin imagen) | 8 | 1 | 2 | 13 |
| Fellegi-Sunter (con y sin imagen) | 4 | 1 | 6 | 13 |

La aportación de la imagen SÍ es visible en la rejilla de sweep, a umbrales más bajos que el
umbral por defecto de cada estrategia. Con `high=0.75`: rule-based pasa de P/R/F1
0,8889/0,8000/0,8421 a 0,9000/0,9000/0,9000; Fellegi-Sunter pasa de 0,7778/0,7000/0,7368 a
0,8333/1,0000/0,9091 — pero ninguno de los dos cambios cruza el umbral por defecto de su propia
estrategia.

Seis duplicados reales obtuvieron coincidencia fuerte de imagen (`tp-1` d=0, `tp-3` d=6, `tp-4`
d=4, `tp-5` d=0, `md-1` d=6, `md-2` d=0). Dos duplicados reales NO la obtuvieron pese a serlo
(`tp-2` d=16, `tp-6` d=24: combinaciones de transformación con distancia perceptual mayor).
`md-4` sigue `undecided` bajo rule-based+imagen: distancia real 18, por encima de `T=10`, ni
siquiera llega a coincidencia fuerte. El caso difícil a propósito `hn-1`/`hn-7` (misma fachada,
`portalA` vs `portalB`, decisión 098) midió distancia real **14**, justo por encima de `T=10` —
el margen de recorte del 5% del pipeline no cancela del todo la franja de chrome de portal
simulada del 8%: un caso límite real, cerca de convertirse en coincidencia fuerte pero sin
llegar. Ningún `hn-*` se convirtió en falso positivo nuevo. No se ajustó ningún peso, umbral ni la
asignación del manifiesto para cambiar este resultado.

**Advertencia de evidencia.** Toda la evidencia de imagen de este paso es **simulada**:
transformaciones controladas (reescalado, recompresión, recorte, superposición de logo, chrome de
portal sintético) sobre 18 fotos CC0/dominio público, **no** miniaturas reales de portales
inmobiliarios. El CLI declara este caveat en los tres formatos exportados (Markdown, JSON, CSV).

**Verificación final (Fase 6).** `pnpm test`/`pnpm typecheck`/`pnpm lint`/`pnpm build` en la raíz,
con el contenedor de PostgreSQL levantado y sano: **5/5 workspaces en verde en las cuatro
puertas** — `test` 1404 tests en 157 ficheros (`core` 615/615, `db` 123/123, `ingestion` 532/532,
`web` 134/134), `typecheck` y `lint` 5/5, `build` 5/5 incluido `next build` (Turbopack) de
`apps/web`. Sin contenedor levantado, los paquetes respaldados por PostgreSQL (`packages/db`,
partes de `apps/web`) fallarían con `ECONNREFUSED 127.0.0.1:5432` — bloqueo de entorno ya
documentado en pasos anteriores (1.2, 1.3, 1.7, 1.11), no una condición de este paso. El CLI se
ejecutó realmente en los tres
formatos (`--format markdown|json|csv`), exit 0, cero llamadas de red/base de datos en las tres.
`apps/ingestion/src/dedup/reprocess-core.ts` y `packages/core/src/strategies/rule-based/
classify.ts` (ambos de solo lectura para este cambio) confirmados con cero diferencias frente al
commit previo al cambio (`aea93fe`). `sharp` es la única dependencia de producción nueva
(`apps/ingestion/package.json`, fijada `0.34.2`). Ningún módulo nuevo de `image-hash`/`image`/
`evaluation`/`strategy-comparison` importa `fetch`/`http`/`pg`/`drizzle-orm`/`@buscahogar/db`.

---

## [x] 2.4 · Indexación y medición de rendimiento

```text
Genera un volumen de datos suficiente para que la indexación importe y mide el
rendimiento de las consultas de búsqueda:

- Analiza los planes de ejecución de las consultas principales.
- Propón los índices necesarios y aplícalos.
- Vuelve a medir y dame los tiempos antes y después.

Objetivo: búsqueda sobre datos indexados por debajo de 500 ms.
```

**Notas:**

**Resultado.** Las 12 combinaciones de la matriz de búsqueda cumplen el objetivo de 500 ms sobre
1M de viviendas sintéticas; el peor p95 final es 199 ms (`all-filters`). Antes, `deep-filtered`
estaba en 510 ms y otras cinco entre 230 y 425 ms. Tabla completa, método y planes en
`docs/SEARCH-PERFORMANCE.md`.

| id | p95 antes (ms) | p95 después (ms) |
|---|---|---|
| default | 357,3 | 3,4 |
| op-type | 239,0 | 2,3 |
| price-desc | 334,3 | 2,5 |
| rooms-baths | 232,0 | 2,0 |
| geo-25km-price | 422,8 | 29,0 |
| deep-default | 395,7 | 27,9 |
| deep-filtered | 510,1 | 27,7 |
| all-filters | 206,5 | 199,2 |

**Qué se construyó.** Tres commits sobre `feature-fase2` (decisiones 100 y 101):

1. Generador de corpus sintético con SQL masivo (`gen-corpus`) y guardián que solo acepta bases de
   datos cuyo nombre termina en `_bench` y distintas de la de desarrollo.
2. CLI de medición (`bench-search`: frío, calentamiento, 20 en caliente, p50/p95, `EXPLAIN (ANALYZE,
   BUFFERS, FORMAT JSON)` de la consulta de producción) y CLI de informe antes/después
   (`bench-report`).
3. Migración `0012` con cinco índices de orden sobre `properties`, test de que cada uno aparece en
   el plan de su combinación, `jit = off` para `web_readonly` y este registro.

**Índices.** Se probaron siete candidatos uno a uno sobre la base de banco. Se entregan cinco
`(updated_at DESC NULLS LAST, id)`, `(operation, property_type, updated_at DESC NULLS LAST, id)`,
`(operation, property_type, min_price_cents, id)`, `(min_price_cents DESC NULLS LAST, id)` y
`(surface_m2, id)`. Se descartan `(rooms)` y `(bathrooms)`, que empeoraban `rooms-baths`. El
problema no era filtrar sino ordenar 1M de filas para devolver 25.

**JIT.** Con solo los índices, `geo-25km-price` empeoró a 651 ms: el planificador estima 100 filas
dentro de un radio donde caen ~600.000, el coste estimado activa el JIT y la compilación consume
557 ms. Ningún índice lo arregla; se desactivó el JIT solo para el rol de la búsqueda
(decisión 101), y bajó a 29 ms.

**Entorno.** PostgreSQL 17 + PostGIS 3.5 en Docker Desktop (WSL2), `shared_buffers` 128 MB. Corpus
de 1.000.000 de viviendas y 1.350.358 anuncios (1,9 GB) generado en 228 s. Base de desarrollo
intacta durante el procedimiento de banco (conteos iguales antes y después: 1/1/0/0).

**Seguimientos.** Estimación de cardinalidad geográfica; índice de la decisión 051 redundante; base
de test separada para `packages/db` (decisión 046). Los tres en "Pendientes de decidir".

---

## [x] 2.5 · Refresco y retención

```text
Implementa la política de refresco y retención de docs/ARCHITECTURE.md:
refresco semanal para zonas con consultas recientes y menor para las inactivas,
marcado de anuncios desaparecidos como inactivos, y purga separada de anuncios
inactivos y de zonas sin consultas.
```

**Notas:**

**Estado: completo (2026-09-30).** La sonda de `adIds` se ejecutó con autorización del responsable.
Para elegir el anuncio dado de baja se hizo antes una búsqueda completa de un círculo de 170 m
(42 anuncios, una página): `111037729`, grabado el 10 de septiembre a 86 m del centro, ya no aparecía.
La sonda confirmó `delistedIdBehaviour: omitted`: la API devuelve el vivo `111715742` y omite el dado de
baja pedido en la misma lista. También confirmó que `propertyType` restringe `adIds` y que la lista va
separada por comas. Coste: 4 búsquedas facturables y 2 tokens. `DELISTED_OMISSION_CONFIRMED` pasa a
`true` junto con la fixture `adids-2026-09-30`, así que la verificación ya retira los anuncios
confirmados (decisión 105) en cuanto `REFRESH_BUDGET_FRACTION` sea mayor que 0. La purga de zonas sí retira ya
(`zone_purged`) los anuncios de zonas con 180 días sin consultas, y el tombstone los redacta 180 días
después. No gasta cuota y no depende de `REFRESH_BUDGET_FRACTION`, así que funciona desde el
despliegue.

**Qué se construyó.** Cuatro commits sobre `feature-fase2`, uno por unidad de trabajo (decisiones
102-111, migraciones 0013-0016):

| Unidad | Contenido | Migración |
|---|---|---|
| S1 | señal de demanda, política de cadencia en `core`, carril de refresco con techo de gasto, `runIsolatedStep` | 0013 |
| S2 | ciclo de vida del anuncio y visibilidad en la búsqueda solo con anuncios activos | 0014 |
| S3 | cola de candidatos, verificación por `adIds`, sonda operada y constante de evidencia | 0015 |
| S4 | purga de zonas (reinicio), tombstone a 180 días, reaparición, documentación | 0016 |

**Números.** Refresco semanal hasta 30 días sin consultas, mensual hasta 90, en espera hasta 179, purga
de zona a los 180. Tombstone de anuncios a los 180 días inactivos. Señales caducan a los 180 días.

**Pruebas al cerrar S4** (bases de datos desechables, nunca la de desarrollo): core 649, db 233,
ingestion 811, `test:db` 107, web 160, consolidación 19, bloqueo 18, detalle 11; typecheck y lint
limpios. Ninguna llamada real a Idealista.

**Pendiente del responsable.** (1) Hecho el 2026-09-30: sonda ejecutada, fixture commiteada y
constante en `true`. (2) Hecho: base de desarrollo en la 0016. (3) Hecho el 2026-09-30: base de
banco en la 0016, corpus regenerado y matriz repetida. Las 12 combinaciones cumplen, sin coste
medible del filtro de visibilidad (`SEARCH-PERFORMANCE.md`). (4) Valores operativos del refresco por
entorno: el responsable fija `REFRESH_BUDGET_FRACTION=0.3` en `.env`, y el resto se deja en sus
valores por defecto. (5) Hecho: `CLAUDE.md` actualizado (precio de los anuncios activos, `INSERT`
en `zone_query_signals`, excepción del tombstone).

**Riesgo abierto.** Ninguna fuente fija plazo de retención en lo comprobado (decisión 111).

---

## [x] 2.6 · Vista de mapa

```text
Añade la vista de mapa con las viviendas resultantes de la búsqueda y búsqueda
por zona dibujada sobre el mapa.
```

**Notas:**

**Estado: hecho (2026-10-01).** El código, los tests offline y la documentación se hicieron el
2026-09-30. Docker estaba parado ese día, así que las comprobaciones que lo necesitan (suite de base de
datos, banco y prueba de plan) y la aceptación en el navegador se hicieron el 2026-10-01. La
verificación final da PASS con avisos: 31 requisitos y 101 escenarios, sin críticos.

| Unidad | Contenido | Commit |
|---|---|---|
| U1 | códec del polígono, validación y esquemas en `core` | `cbe5b7a` |
| U2 | filtro compartido, `ST_Covers` y consulta de puntos en `db` | `3d39da6` |
| U3 | siete escenarios de banco y prueba de plan | `f25d9cd` |
| U4a | precio compartido, enlaces, reductor de dibujo, CSP y guardas | `df6b480` |
| U4b | Leaflet, control de dibujo y `page.tsx` | `7c95664` |
| U5 | documentación (decisiones 112-119) | `7d77846` |

**Qué hace.** `view=map` sustituye la lista por un mapa con hasta 500 puntos agrupados, y
`polygon=lat,lng;...` filtra por una zona dibujada, tanto en el mapa como en la lista. Ninguna de las
dos toca fuentes externas, `coverage_jobs` ni `zone_query_signals` (decisión 118). Sin migración.
Decisiones 112-119; enmiendan la 080 (CSP) y la 065 (allowlist de `'use client'`).

**Pruebas al cerrar U4b** (sin base de datos): typecheck y lint limpios; ficheros de `apps/web` que no
necesitan base de datos, 161 tests en verde; `pnpm --filter @buscahogar/web build` compila.

**Comprobaciones con Docker (2026-10-01).**

1. Hecho: suite de base de datos `packages/db/test/search/search-map.db.test.ts`, 11 de 11, contra una
   base nueva `buscahogar_test` (PostGIS y migraciones 0000-0016), nunca la de desarrollo (decisión
   046). La primera ejecución dio 2 fallos del propio test: las siembras masivas caían en mitad del
   borde sur del cuadrado, y el borde geodésico de `geography` las deja fuera. Es justo lo que DAS-9 no
   garantiza; se movieron al interior (`AI-NOTES.md`).
2. Hecho: tareas de banco 3.3-3.5 sobre `buscahogar_bench` (0016, 1.000.000 de viviendas, `jit = off`
   durante la medición y restaurado). G1 cumple, con una suma máxima de 368,7 ms en el polígono
   grande; G2 cumple, con un máximo de 30 ms en la lista. La prueba de plan da 12 de 12 en
   `buscahogar_test_bench`, migrada a la 0016. Las doce combinaciones anteriores no cambian. Detalle en
   `docs/SEARCH-PERFORMANCE.md`.

3. Hecho: aceptación manual en el navegador (tarea 5.4), por el responsable el 2026-10-01. La base
   de desarrollo estaba vacía, así que la web se arrancó contra `buscahogar_bench` con el rol
   `web_readonly`. Se le dieron permisos temporales de solo lectura sobre esa base, retirados al
   terminar. Se comprobó:
   - Sin JavaScript, lista y mapa: recuento y enlace a la lista.
   - Dibujar, cerrar y volver atrás; redibujar; quitar la zona.
   - Agrupación con unos 300 puntos.
   - Teselas cargadas bajo la CSP sin violaciones en la consola.
   - Atribución visible; etiquetas de precio y enlace «Ver vivienda» del popup.
   - Sin zoom por doble clic mientras se dibuja; los clics de la barra no añaden vértices.
   - Forma inválida (lazo, vértice 51): mensaje y URL sin cambios.

**Avisos de la verificación, aceptados.**

- M se muestra sin separador de miles.
- Se aceptan ceros a la izquierda en `polygon`.
- Las dependencias del efecto de `map-draw-control.tsx` son frágiles si un día se activa la regla
  `exhaustive-deps`.
- La exclusividad entre criterios geográficos solo se detecta si los demás parámetros son válidos.
- Un polígono que cruce el antimeridiano cerca del polo puede eludir el tope de área.
- La evidencia TDD de `apply-progress` está en prosa, no en tabla.
- `CLAUDE.md` no distinguía las teselas que carga el navegador de las llamadas externas desde el
  servidor. Corregido el 2026-10-01 a petición del responsable: la regla prohíbe que el servidor de
  `apps/web` consulte fuentes externas y admite solo las teselas de OSM en el navegador (decisión 112).

**Riesgos abiertos.** El UMD de `leaflet.markercluster` depende del `L` global que fija importar
`leaflet` antes (orden de imports en `map-cluster-layer.tsx`). La aceptación en el navegador lo confirmó, pero cambiar ese orden lo rompería en silencio. El
peso del bundle de cliente, que importa el barril de `core`, no se ha medido.

---

# Fase 3 — Si el tiempo lo permite

## [x] 3.1 · Búsqueda mediante lenguaje natural

```text
Implementa la interpretación de consultas en lenguaje natural: transformar una
frase del usuario en los criterios estructurados del motor de búsqueda, validados
con el mismo esquema Zod que los filtros.

La consulta interpretada debe mostrarse al usuario de forma editable, para que
pueda corregir la interpretación antes de buscar.
```

**Notas:**

**Estado: hecho (2026-10-01).** Cinco unidades más una de corrección (U2b), un commit por unidad en
`feature-fase2`. Sin migración. Decisiones 120-124. Sin ejecución en navegador: la rama `?q=` se
comprobó renderizando la función de la página en los tests (`/?q=piso en alquiler en Getafe` rellena
el panel y no hace ninguna llamada de búsqueda, cobertura ni señal).

| Unidad | Contenido | Commit | Líneas (previstas / reales) |
|---|---|---|---|
| U1 | `minPrice`/`maxPrice` en euros en `searchQuerySchema` | `bc4b9a8` | 100-200 / 77 |
| U2 | intérprete determinista en `core` (`nl-search/`), `nlQuerySchema` | `ed06b58` | 1000-1400 / 1529 |
| U3 | corpus etiquetado y evaluador | `210158a` | 500-700 / 784 |
| U2b | correcciones del intérprete halladas por el corpus | `e294517` | sin previsión / 52 |
| U4 | rama `?q=`, formularios de servidor, resolución del lugar | `ca121ef` | 800-1100 / 720 |
| U5 | documentación | este commit | 200-300 |

**Qué hace.** `interpretSearchText` (en `core`, sin red ni LLM, decisión 120) convierte una frase en
criterios que se validan con el mismo `searchQuerySchema`. `/?q=...` es una rama aparte que solo
interpreta: muestra la interpretación en un formulario de servidor editable (`GET`, con
`form=criteria`, decisión 123) y no busca. El lugar se resuelve contra nuestra base de datos y solo
una coincidencia exacta selecciona la zona; el resto se ofrece como radios con «Sin zona» marcado
(decisión 122, `PLACE_SUGGESTION_LIMIT` 25).

**Medición sobre el corpus** (42 frases, 28 de desarrollo y 14 de reserva, decisión 124; intervalo de
Wilson al 95 %):

| Conjunto | Aciertos | Tasa | Intervalo |
|---|---|---|---|
| Reserva (cifra sin sesgo) | 13/14 | 92,9 % | [68,5; 98,7] |
| Desarrollo, antes de ajustar | 24/28 | 85,7 % | |
| Desarrollo, tras ajustar sobre él (optimista) | 26/28 | 92,9 % | [77,4; 98,0] |
| Total | 39/42 | 92,9 % | [81,0; 97,5] |

Criterios falsos en los negativos difíciles de desarrollo: de 2 a 0 (en reserva, 0). Fallos que
quedan: `ho-10`, `dev-15` («entre 2 y 3 habitaciones», fijado como no reconocido: no es un mínimo) y
`dev-23`.

**Riesgos abiertos.**

- ~~La CI debe construir `dist/` de `core` antes de `web`.~~ Resuelto tras el cierre: no hay CI,
  así que los scripts raíz `test`, `typecheck` y `lint` compilan ahora los paquetes antes de
  ejecutarse (decisión 125).
- Con 14 frases de reserva el intervalo es ancho (límite inferior 68,5 %); `dev-15` queda fuera del
  alcance del intérprete.
- El intérprete se ajustó solo sobre desarrollo; la cifra de reserva se queda sin sesgo solo hasta
  el primer ajuste que la use.
- La rama `?q=` ignora `view` y los demás parámetros de la URL al interpretar, por diseño.

---

## [x] 3.2 · Corrección: búsqueda vacía en una zona cubierta y suites que vaciaban la base de desarrollo

Paso no previsto en la hoja de ruta, nacido de un fallo reportado por el responsable
(`/?operation=rent&propertyType=flat&maxPrice=600&minRooms=3&zone=18009` devolvía una lista vacía). Ciclo SDD
`fix-search-empty-results`, tres commits en `feature-fase3`.

**Notas:**

**Estado: hecho (2026-10-20).** Decisiones 245 y 246. Sin migración.

**Causa.** El código de búsqueda era correcto. Las suites con base de datos vaciaban la base de desarrollo
(decisión 046) y la única ubicación que quedaba era una fila de prueba `18009 Granada`
(`apps/web/test/db/coverage-registration.test.ts`; el código INE real de Granada es 18087), sin anuncios.

| Commit | Contenido | Hash |
|---|---|---|
| 1 | bases `_test` derivadas, `globalSetup`, guardián de `truncateAll`, `GRANT` agnóstico a la base (decisión 245) | `cdd4de0` |
| 2 | aviso de zona cubierta sin resultados, 6 capturas nuevas, caso e2e y axe (decisión 246) | `fdd1d71` |
| 3 | documentación | este commit |

**Datos reales (operativa, 2026-10-20).** Se purgaron los residuos (fila de `coverage_client_quota`, zona y
ubicación 18009; con guarda de `listings`/`properties` vacías), `pnpm db:migrate` y `pnpm db:seed` (8132
ubicaciones; 18087 presente, 18009 ausente). Barrido `--zone 18087 --operation rent --max-requests 2`:
2 peticiones, 100 anuncios creados, `resumeCursor homes:3`, aviso «studio» sin mapeo. Reprocesado con los
umbrales de la suite (`--radius 300 --price-band 2500000 --surface-tolerance 10`, elegidos por el responsable;
`BLOCKING_*` no existe en `.env`, ver abajo): 39 pares candidatos (2 aceptados, 5 indecisos, 32 rechazados), 98
viviendas, 2 grupos multi-miembro; 100 filas de `property_listings`, todas con desglose. Granada, alquiler:
98 visibles, 83 pisos, 3 pisos ≤600 €, 51 con ≥3 habitaciones, **0 con ambos**: los filtros exactos del
responsable son legítimamente vacíos (el más barato cuesta 450 €). La zona 18087 sigue `uncovered` (barrido
parcial por CLI).

**Seguimiento (2026-10-20, tras el cierre).**

- Resuelto: el responsable repuntó `BENCH_DATABASE_URL` a `buscahogar_test_bench`; `test:db` de `apps/ingestion`
  pasa entero (11 ficheros, 108 tests).
- Resuelto: se borró la base antigua `buscahogar_test` (17 tablas, 0 filas, sin conexiones), sin uso desde la
  decisión 245.
- OPS-0 comprobado sin leer valores (solo presencia): en `.env` faltan `OPERATION`, `DAILY_SEARCH_CAP` y los tres
  `BLOCKING_*`. El worker de cobertura (`scripts/coverage-worker.ts`) se niega a arrancar sin ellos, así que **la
  cobertura bajo demanda no funciona hoy en desarrollo**: los `coverage_jobs` que registre la web no se procesan.
  Resuelto después por el responsable: `OPERATION=rent` (no rechaza el cursor de alquiler de 18087, D6),
  `BLOCKING_*` iguales a los del reprocesado (300, 2500000, 10) y `DAILY_SEARCH_CAP` entero positivo.
  `readEnv` del worker acepta la configuración. No se arrancó el bucle real, porque refresco y verificación
  de presencia pueden gastar cuota.
- Pendiente: `.env.example` sin actualizar (acceso denegado a los agentes); el README ya documenta las bases
  derivadas y las variables del worker.
- Fallo destapado al arrancar el worker: completó el barrido de Granada (36 peticiones, 1 751 anuncios, zona
  `covered`) y cayó en el reprocesado. `writeConsolidation` insertaba toda la evidencia por pares en un único
  INSERT (~99 880 parámetros, por encima del tope de 65 535 del protocolo: error 08P01). La transacción se
  revirtió sin dejar nada a medias. Corregido en `936ad7b` (decisión 247): inserciones e `inArray` del corpus
  por lotes de como mucho 30 000 parámetros, en la misma transacción. Tests nuevos con 12 720 pares y con
  70 000 ids. Reprocesado relanzado sobre la base de desarrollo (300 / 2500000 / 10, sin cuota): 1751 anuncios,
  12 485 pares (90 aceptados, 1101 indecisos, 11 294 rechazados), 1697 viviendas y 1751 filas de
  `property_listings`, todas con desglose. Granada en alquiler: 1697 visibles, 939 pisos, 19 pisos de 600 € o
  menos, 670 con 3 o más habitaciones y 0 con ambas cosas. La búsqueda original, con `zone=18087`, ya muestra el
  aviso de la decisión 246 con datos reales.
- `DAILY_SEARCH_CAP` del `.env` vale 1000, muy por encima de la cuota mensual estimada (unas 100 peticiones,
  cifra no oficial de la decisión 033). Recomendación al responsable: bajarlo antes del 3.3.

**Riesgos abiertos.** El mapeo de `studio` en el normalizador de Idealista sigue sin existir (los estudios
no entran en el corpus).

---

## [x] 3.3 · Datos reales más allá de Granada: pre-barrido de las ciudades más pobladas

Decisión de producto del responsable (2026-10-20): los datos reales deben cubrir más que Granada.

```text
Pre-barre las ciudades más pobladas (venta y alquiler) con un tope explícito de peticiones fijado por el
responsable a partir de la cuota mensual restante, y deja reserva para la cobertura bajo demanda de los
municipios pequeños (coverage_jobs con prioridad de zone_query_signals).
```

**Notas:**

**Estado: hecho en código (2026-10-20); el pre-barrido real queda en manos del responsable.** Ciclo SDD
`prescan-top-cities` (ritmo automático, almacén Engram), cinco commits de trabajo en `feature-fase3`, entregados
como una sola PR con `size:exception`. Migraciones 0017-0019. Decisiones 248-253. El adaptador de Kyero sigue
sin feed real (decisión 071), así que la única fuente del pre-barrido es Idealista.

| Lote | Contenido | Decisión | Commit |
|---|---|---|---|
| PR1 | población municipal en el catálogo (columna nulable, parseo estricto, guarda de deriva), migración 0017 | 249 | `5c7da44` |
| PR2 | `coverage_jobs` por operación (relleno con `rent`, claves únicas con la operación) y un único worker para venta y alquiler, migración 0018 | 250, 252 | `02ebf24` |
| PR3 | la web registra cobertura por operación; el worker prioriza el carril a demanda por días con señal | 251 | `5313540` |
| PR4a | registro mensual de cuota con reserva por carril, CLI `set-monthly-quota`, `REVOKE` a los roles de `web`, migración 0019 | 248 | `16ca832` |
| PR4b | CLI `presweep` (pre-barrido de las N ciudades más pobladas) y promoción de parciales con demanda | 253 | `62be3c8` |
| — | documentación | — | este commit |

**Decisiones de producto del responsable (PD1-PD12, tres rondas).**

- El tope de peticiones del pre-barrido es obligatorio y no tiene valor por defecto; también el tope por barrido
  (`--max-requests`, `--max-requests-per-sweep`, `--top`).
- Registro mensual persistido con reserva (`set-monthly-quota --total N --reserve M`); el total y la reserva no son
  flags del pre-barrido, salen solo del registro.
- Las ciudades se eligen por población (top-N, empate por código INE); población desconocida no entra.
- `operation` en `coverage_jobs`, con estado de cobertura por (zona, operación). Un único worker atiende ambas
  operaciones; `OPERATION` se rechaza al arrancar.
- Prioridad del carril a demanda por número de días con señal en los últimos 30 días.
- Una búsqueda sin operación cuenta como cubierta solo si lo están venta y alquiler.
- Un mes sin cuota registrada hereda la del anterior; sin ninguna previa no se gasta nada (fallo cerrado).
- Los parciales del lote que tienen demanda se promueven al carril a demanda (PD11).
- El refresco comparte con el lote el saldo `total − reserva`; la reserva queda para la cobertura a demanda.

**Verificación.** `sdd-verify`: **PASS WITH WARNINGS**, 0 críticos, 20/20 requisitos y 49/49 escenarios. Lint y
typecheck limpios. Recuentos: `core` 964; `db` 442 + bloqueo 18 + consolidación 22 + detalle 24; `ingestion` 938 +
`test:db` 172; `web` 1633; e2e en Docker 1026 superados y 0 fallos. Los avisos: documentación pendiente (este
commit), `OPERATION` en `.env`/`.env.example` y el tamaño de la PR.

**Coste de referencia.** El barrido completo de Granada en alquiler costó unas 36 peticiones (paso 3.2). Cada
ciudad son dos unidades (venta y alquiler), y el tope de la ejecución las cuenta por separado.

**Pendiente del responsable.**

- Hecho el 2026-10-20: el responsable quitó `OPERATION` de `.env`; `.env.example` se confirmó el 2026-10-21 (ver
  abajo).
- Hecho el 2026-10-20: migraciones 0017-0019 aplicadas en la base de desarrollo (20/20) y `pnpm db:seed`, con
  población en los 8 132 municipios. El job de Granada quedó como `rent`, `done`, con `last_completed_at`; ni
  `web_readonly` ni `web_coverage` tienen privilegios sobre `monthly_request_budget`. El bootstrap de roles no hace
  falta relanzarlo.
- Hecho el 2026-10-20: cuota de octubre registrada con `set-monthly-quota --total 62 --reserve 31`, es decir, la
  cifra no oficial de 100 al mes menos las 38 búsquedas ya gastadas en octubre (2 del CLI y 36 del worker, Granada)
  y la reserva del 50 % de lo restante que fijó el responsable. Ninguno de los dos PDF de `docs/api_idealista`
  documenta una cuota mensual; la cifra real solo está en el panel de socio. **En noviembre hay que fijar de nuevo
  la cuota completa**: por la decisión 248 se heredaría 62/31.
- Hecho el 2026-10-20: simulación `presweep --top 3 --max-requests 31 --max-requests-per-sweep 31 --dry-run`, con
  6 unidades (Madrid, Barcelona y Valencia, en venta y alquiler) y 0 peticiones gastadas.
- Hecho el 2026-10-21: barrido real de Madrid (28079) en venta y alquiler con
  `presweep --top 1 --max-requests 31 --max-requests-per-sweep 15`. Consumió 30 búsquedas (15 por operación, motivo
  `per-sweep-cap`) y creó 750 + 750 anuncios, 0 rechazados. Las dos operaciones quedan pendientes, marcadas como
  pre-barrido y reanudables en `homes:16`. El registro mensual cuadra: 30 en el carril del lote y 2 de token, así
  que queda 1 búsqueda para el lote y la reserva de 31 intacta para la cobertura bajo demanda.
- Hecho el 2026-10-21: reprocesado de la deduplicación con los umbrales de Granada
  (`reprocess --radius 300 --price-band 2500000 --surface-tolerance 10`). Quedan 3 251 anuncios en 3 180 viviendas
  (2 437 de alquiler y 743 de venta), con 53 grupos de varios miembros y el desglose por señal en todas las filas de
  `property_listings`. Ninguna vivienda mezcla anuncios de venta y alquiler.
- Hecho el 2026-10-21, confirmado por el responsable y sin verificar desde la herramienta, que no puede leer
  `.env*`: `DAILY_SEARCH_CAP` bajado en `.env` y `OPERATION` ausente también de `.env.example`.
- Confirmado por el responsable el 2026-10-21: la cuota de Idealista se reinicia por mes natural UTC, así que la
  suposición del registro mensual (decisión 248) queda validada. El responsable fijará de nuevo la cuota completa
  en noviembre.
- Hecho el 2026-10-26 en la base de desarrollo: migraciones 0020-0022 aplicadas (23/23). Faltaba
  `coverage_jobs.lease_renewed_at` y por eso fallaba con 500 cualquier búsqueda con zona sin cubrir. Cuota de noviembre
  registrada con `set-monthly-quota --total 100 --reserve 50 --month 2026-11` (techo del lote: 50).
- Decidido por el responsable el 2026-10-26: en noviembre se prima la anchura, con 12 ciudades y 2 páginas por ciudad y
  operación (unos 100 anuncios de cada). La simulación
  `presweep --top 12 --max-requests 48 --max-requests-per-sweep 2 --dry-run` planifica 24 unidades sin gastar nada:
  Madrid, Barcelona, Valencia, Zaragoza, Sevilla, Málaga, Murcia, Palma, Las Palmas, Alicante, Bilbao y Córdoba. Madrid
  se reanuda desde su cursor.
- Hecho el 2026-10-26, a petición del responsable, para no perder la cuota de octubre que caducaba: reserva de octubre
  liberada (`set-monthly-quota --total 62 --reserve 0 --month 2026-10`) y pre-barrido real
  `presweep --top 12 --max-requests 24 --max-requests-per-sweep 1`. Gastó 24 búsquedas (1 por ciudad y operación, motivo
  `run-cap`) y no hubo rechazos. Se pasó de 3 251 a 4 413 anuncios, que tras `reprocess` con los umbrales de Granada quedan en
  4 328 viviendas. Registro de octubre: 54 de 62 búsquedas y 26 peticiones de token.
- **Hallazgo (2026-10-26):** el pre-barrido pidió un token OAuth nuevo por unidad (24 tokens para 24 búsquedas) en vez de
  reutilizarlo. El registro cuenta los tokens aparte del tope de búsquedas. Si Idealista los computa en su cuota, el gasto real
  es mayor del que refleja el tope. **Corregido el 2026-10-26** (commit `7039b15`, decisión 272): el token se reutiliza en toda la
  ejecución mientras no caduca (`expires_in` menos 5 min), un 401 lo invalida y el registro anota solo las adquisiciones reales.
  El worker tenía el mismo patrón (un token por barrido y por verificación de presencia) y se corrigió igual. `sweep-zone` no estaba
  afectado: hace un solo barrido por proceso.
- **Pendiente del responsable desde el 2026-11-01 (UTC):** lanzar `presweep --top 12 --max-requests 48 --max-requests-per-sweep 2`
  (cada unidad sigue desde su cursor) y, después,
  `reprocess` con los umbrales de Granada. En la misma fecha hay que arrancar el worker para el job bajo demanda de
  Barcelona (alquiler), que va contra la reserva. Si la producción tiene su propia base, hay que repetir allí
  `set-monthly-quota` y el pre-barrido.

**Estado del paso: cerrado.** No queda nada pendiente del responsable. Madrid queda a medias en venta y alquiler y se
reanuda desde su cursor cuando haya cuota.

**Riesgos abiertos.** Las ciudades grandes superan el radio máximo de búsqueda de 15 km, así que un único barrido
por ciudad puede no cubrir todo el término municipal. El mapeo de `studio` sigue sin existir (paso 3.2).

---

## [x] 3.4 · Puesta en producción

Decisión de producto del responsable (2026-10-21): Buscahogar es un TFM y también una web real que se desplegará y
usarán personas reales, así que tiene que funcionar a nivel profesional. La cuota de Idealista se puede ampliar
según la demanda.

```text
Deja la aplicación desplegable y operable en producción: imágenes de web y del worker de cobertura (siempre activo,
con reinicio automático), destino de despliegue con HTTPS y dominio, secretos fuera del repositorio, migraciones y
bootstrap de roles como parte del despliegue, avisos ante caída del worker, trabajos fallidos o cuota agotada,
copias de seguridad de PostgreSQL y gestión de la cuota de cada mes sin intervención manual.
```

**Notas:**

**Estado: hecho en código (2026-10-23); el despliegue real queda en el paso 3.5, tras la aprobación del TFM.** Ciclo SDD
`production-deployment` (ritmo automático, almacén Engram, Strict TDD), 12 commits de trabajo en `feature-fase3`,
entregados como una sola PR con `size:exception` (~21 000 líneas autoradas frente a las ~5 600 previstas). Migraciones 0020-0022.
Decisiones 254-265. Decisión del responsable (2026-10-21): el despliegue real no ocurre hasta que el TFM esté aprobado, así que este paso
entrega **código listo para desplegar y comprobado en local** (Docker, MinIO y dobles; ninguna cuenta, ningún gasto). Arquitectura A (decisión
254): `apps/web` en Vercel (Pro), PostgreSQL 17 con PostGIS en Neon (Frankfurt) y el worker en un host aparte.

| Lote | Contenido | Decisión | Commit |
|---|---|---|---|
| S1 | limitador de peticiones compartido en PostgreSQL (fallo abierto, 200 ms), pools acotados para el pooler, migración 0020 y `REVOKE` a `web_readonly` | 255, 256 | `35a8b57` |
| S2 | `GET /api/health`, teselas configurables (plantilla, host de la CSP, atribución), interruptor de indexación | 261, 262, 263 A | `e34a8aa` |
| S3 | páginas legales (privacidad, cookies, aviso legal), pie de página, identidad del titular desde la configuración, lista permitida de cookies | 263 B | `5f2565d` |
| corrección | credencial acotada del limitador para el servidor e2e «limitado» (regresión de S1 vista en el e2e de S3) | 265 | `bd456f5` |
| S4a | roles, privilegios y comprobaciones del despliegue (SCRAM, migrador, aprovisionamiento, huella de ACL, `jit`) | 257, 264 | `7277549` |
| S4b | `deploy` de extremo a extremo, semillas idempotentes, servicio de Compose | 257 | `b7e8919` |
| S5a | worker en modo producción: JavaScript compilado, imagen propia, supervisor, parada ordenada, registro JSON, latido | 258 | `6eb0ef8` |
| S5b | arrendamiento de jobs (migración 0021) y recuperación de `running` abandonados | 258 (parte 2) | `04fb276` |
| S6 | avisos por Telegram con deduplicación duradera (migración 0022) y tope de salidas por tick | 259 | `2b70b82` |
| S7 | copias cifradas con `age`, retención 7/4/3, simulacro de restauración con matriz de privilegios | 260 | `f408bfe` |
| S8 | clasificador de entorno, `env:check`, `check:public-env`, CI, `docs/DEPLOYMENT.md`, README | 254, 263 C | `d53bb4d` |
| — | documentación de cierre (decisiones, ARCHITECTURE, ROADMAP, PROMPTS, AI-NOTES) y nuevo paso 3.5 | — | este commit |

**Qué queda comprobado y cómo.**

- **Suites** (tras S8): core 995, db 556 (más bloqueo 18, consolidación 22, detalle 24), ingestion 1287 + 214 con base de datos,
  web 1880; `pnpm lint` y `pnpm typecheck` limpios en los cuatro paquetes. e2e visual y de accesibilidad: 1117 pasadas, 0 fallos, 1007 omitidas.
- **Despliegue idempotente**: contra un PostGIS desechable, la primera ejecución aplica 23 migraciones, crea los roles y siembra el catálogo;
  la segunda informa `0 migrations, roles unchanged, privileges unchanged, seeds skipped` (la CI lo exige).
- **Worker**: imagen `node:22.23.4-bookworm-slim` con usuario no root, sin `tsx` ni fuentes; con el entorno vacío sale con 2 y nombra lo que
  falta. Recuperación de `running` abandonados y su SQL manual verificados contra la base (`docs/DEPLOYMENT.md`, «Jobs `running` atascados»).
- **Copias de seguridad**: `bash ops/backup/test/e2e.sh` contra MinIO y dos PostGIS (78 comprobaciones), y `retention.test.sh` (16). No queda
  texto plano en disco ni tras un fallo forzado.
- **CI**: GitHub Actions no se puede ejecutar desde aquí. Se comprobó de forma estática (`ci-workflow.test.ts`) y se reprodujeron en local los
  tres jobs: `checks` en una copia limpia sin ningún `.env*`, `db` contra un PostGIS desechable (despliegue doble y las seis suites con base de
  datos) y `backup` (el e2e de copias). La primera ejecución real ocurre al subir la rama.

**Qué NO se hizo (y pasa al 3.5).** Crear las cuentas (Vercel, Neon, host del worker, almacenamiento, Telegram, monitor de latido), el
dominio y los secretos, el primer despliegue real, las comprobaciones que solo se pueden hacer contra Neon (verificador SCRAM, `jit` por rol,
`attachDatabasePool`, latencia del proxy, agregación de IPv6), el proveedor de teselas con acuerdo, las condiciones de Idealista antes de indexar
y la revisión de los textos legales. Tampoco hay imagen de la web (va a Vercel). La gestión de la cuota de cada mes sigue en manos del
responsable (`set-monthly-quota`; la cuota se hereda mes a mes, decisión 248) con el aviso por Telegram al 80 % y al 100 %.

**Pendientes del responsable.** `.env.example` no se pudo revisar (ninguna herramienta lo puede leer ni editar): hay que comprobar que
recoge las variables nuevas, que están en `docs/DEPLOYMENT.md`. `OPERATION` ya no figura en él (confirmado el 2026-10-21). El servicio `web` de `docker-compose.yml` apunta a un
`apps/web/Dockerfile` que no existe.

**Riesgos abiertos.** Los precios y límites de los proveedores son la instantánea del 2026-10-21 y hay que repetirlos en el 3.5. Neon puede no
aceptar verificadores SCRAM ya calculados ni `ALTER ROLE … SET jit`: ambos casos fallan en voz alta (salida 4) y están en la lista del 3.5. Con un
único worker (decisión 252), un job reclamado a un dueño lento pero vivo podría terminarse dos veces; es benigno.

---

## [~] 3.4b · Despliegue de demostración para la defensa del TFM

Petición del responsable (2026-10-27): una URL pública y gratuita para la presentación del TFM, sin adelantar el paso 3.5.

```text
¿La aplicación podemos desplegarla sin pagar? Únicamente para pasar una URL a la que acceder para la presentación del TFM.
```

**Notas:**

**Estado: demo desplegada y al día (2026-11-09); quedan el vídeo y la entrega, en manos del responsable.** Procedimiento en `docs/DEMO-DEPLOYMENT.md`,
decisión 273: Vercel Hobby, Neon Free en Frankfurt y ningún worker. Los datos son una foto fija de la base de desarrollo restaurada con
`pg_restore --no-owner --no-privileges` y aprovisionada con `deploy`, la misma ruta que el simulacro de restauración.

- Medido el 2026-10-29: la base de desarrollo ocupa 129 MB (`dedup_pair_evidence` 57 MB, `properties` 22 MB, `listing_versions` 19 MB),
  con 4 413 anuncios y 4 328 viviendas. Cabe en el límite de 0,5 GB de Neon Free sin recortar nada.
- Hallazgo: `packages/core` y `packages/db` exportan `dist/`, que no está versionado. En Vercel, `next build` por sí solo fallaría. El
  Build Command es `pnpm --filter "@buscahogar/web..." build`, que compila primero las dependencias del espacio de trabajo. Se comprobó
  en local con salida correcta.
- Recomendación: volcar la foto después del pre-barrido de noviembre y de su `reprocess` (paso 3.3).
- Hecho el 2026-10-29 (Neon: proyecto en Frankfurt, PostgreSQL 17.11 y PostGIS 3.5.7): volcado restaurado sin errores. Los recuentos
  coinciden con la base local (4 413 anuncios, 4 328 viviendas, 38 438 pares de evidencia, 23 migraciones) y la base ocupa 104 MB.
- **Hallazgo (2026-10-29): Neon no acepta el verificador SCRAM ya calculado.** `deploy` falla en el paso `roles` con
  `Neon only supports being given plaintext passwords` y salida 1, no 4 como decía `docs/DEPLOYMENT.md` (véase AI-NOTES). Antes de fallar
  no había cambiado nada: 0 migraciones y ningún rol. En la demo, los dos roles se crearon a mano con contraseña en texto plano y los
  mismos atributos que usa `deploy`. Después, `deploy` dos veces: `0 migrations, roles unchanged, privileges changed, seeds skipped` y
  luego `… privileges unchanged …`, las dos con salida 0. **`jit off` por rol sí funciona en Neon.**
- Comprobado el 2026-10-29: la web compilada y arrancada en local contra el pooler de Neon, con los roles de la web, responde bien en
  `/api/health`, en una búsqueda en Granada (24 resultados) y en el detalle de una vivienda. El limitador falló abierto (`store-unavailable`)
  porque conectar desde España al pooler de Frankfurt cuesta unos 300 ms, frente a los 150 ms que da su pool. La consulta tarda unos 50 ms
  y los permisos están bien. Queda por confirmar desde Vercel `fra1`.
- Las URL del pooler para Vercel y los secretos están en ficheros fuera del repositorio, en el perfil del responsable.

- Hecho el 2026-10-29 por el responsable: proyecto de Vercel creado y desplegado en **https://buscahogar.vercel.app/**. Revisado desde la
  herramienta: `/api/health` responde ok, la búsqueda en Granada devuelve 24 resultados, el detalle carga, la CSP y HSTS están presentes,
  `robots.txt` bloquea el rastreo y `/sitemap.xml` está vacío. **El limitador escribe** en `proxy_rate_limit` (1 fila y 8 peticiones).
- **Hallazgo: la región quedó en `iad1` (Washington)** (`X-Vercel-Id: cdg1::iad1`), no en `fra1`. Cada consulta a Neon cruza el
  Atlántico y la página tarda unos 0,9 s. Hay que cambiarla en Settings → Functions y volver a desplegar.
- **Hallazgo: las fotos no cargan en Vercel.** El optimizador recibe un 404 del CDN de Idealista (`X-Vercel-Error: NOT_FOUND` tras validar
  la petición), mientras que desde un equipo doméstico la misma URL da 200. Lo más probable es que el CDN bloquee las peticiones desde
  centros de datos. Se veía el icono de imagen rota. Corregido con un marcador ante `onError` (decisión 274, commit `4a5dc7e`, TDD). Se
  comprobó en un navegador real forzando el 404: las 24 filas muestran «Sin foto» y la galería muestra «Foto no disponible».
- Vercel también detecta `apps/ingestion` como «Container project» por su `Dockerfile`. **No se despliega**: es el worker, que lleva
  credenciales de la fuente y gasta cuota (decisión 273).

- Hecho el 2026-10-29 por el responsable: región cambiada a `fra1` y marcador desplegado desde `master`. Comprobado: `X-Vercel-Id:
  cdg1::fra1` en tres peticiones; la portada tarda unos 0,42 s y una búsqueda de alquiler unos 0,41 s (antes, unos 0,9 s). **Las fotos
  siguen dando 404**: `/_next/image` responde desde el punto de entrada (`X-Vercel-Id: cdg1::…`, sin región de función), así que cambiar
  la región no afecta al optimizador. En un navegador real, las 24 filas de alquiler terminan en «Sin foto» y ninguna muestra el icono de
  imagen rota.

- 2026-10-29: se estudia una solución definitiva para las fotos: la ingesta copia cada miniatura a un almacenamiento propio, se
  registra en una tabla aparte sin tocar `listings`, y la demo ejecuta esa copia una vez desde casa. Técnicamente cabe en un plan gratuito
  (muestra de 30 fotos: unos 28,7 KB de media, unos 126 MB para las 4.396 miniaturas). **Queda bloqueada por la licencia**: no hay
  condiciones legibles de la API sobre guardar imágenes (obs #189 del paso 1.12, sin cambios hoy). Se redacta una consulta a Idealista.

**Pendiente del responsable:** actualizar los datos tras el barrido de noviembre (sección «Actualizar los datos» de la guía), y esperar la
respuesta de Idealista a la petición de acuerdo.

- 2026-11-04: **Idealista responde por escrito que el uso de imágenes no está autorizado** y que su API comercial de anuncios no devuelve
  imágenes. Quedan descartadas la copia en almacenamiento propio y la carga directa desde su CDN. El responsable decide contestar pidiendo
  un acuerdo o un permiso. Sin resolver: si la negativa alcanza también a los datos en un servicio público, y qué producto es el acceso
  actual, que sí devuelve `thumbnail`.
  El responsable decide no cambiar el código hasta tener respuesta: **la web sigue pidiendo esas fotos**, también en local.
- 2026-11-05: **fotos retiradas de la web** (decisión 276), también en local. Sigue sin confirmarse el permiso para mostrar los datos en la demo
  pública (decisión 275). **Pendiente del responsable:** subir y desplegar este cambio.
- 2026-11-05: Idealista ofrece la **API Testigos Lite** para mostrar datos en una plataforma: 350 €/mes hasta 600 peticiones, hasta 8.000 por
  2.000 €/mes, 50 anuncios por petición. Devuelve identificador, estado, precio, coordenadas, superficie, habitaciones y URL. **No devuelve fotos,
  dirección, baños, planta, título, descripción ni fechas**, y exige tipología, operación, punto y rango de superficie. Sin contratar: faltan las
  condiciones por escrito y medir el efecto en la deduplicación. Siguen sin respuesta las dos aclaraciones sobre el acceso actual.

- 2026-11-05: **README rehecho para la entrega** según los requisitos del TFM: descripción, funcionalidades, stack, estructura, enlaces y límites de la
  demo. Las instrucciones de instalación se probaron contra una base desechable (despliegue, compilación y arranque: `/api/health` ok y portada 200,
  con 0 anuncios), sin `pnpm install` desde un clon limpio. **Pendiente del responsable:** añadir al README las URL de la presentación y del vídeo.

- 2026-11-05: **Presentación del TFM creada** (12 diapositivas con notas del orador y capturas de la demo): https://claude.ai/artifact/R4Vvt7wcGyVr636BqaPvHC. Es privada hasta que el responsable la comparta. **Pendiente del responsable:** compartirla, añadir su URL al README y grabar el vídeo.

- 2026-11-05: guion del vídeo redactado. **Corregidos los grupos con falsos positivos** que destapó (decisión 277, `rule-based` 1.1.0): de 66 a 38 viviendas con varios anuncios en la base local.
  **Pendiente del responsable:** volcar de nuevo la base a Neon (sección «Actualizar los datos» de la guía), porque la demo sigue mostrando los grupos antiguos. Después hay que actualizar las cifras del README y de la presentación.

- 2026-11-05: guion definitivo en `docs/VIDEO-SCRIPT.md`, con su recorrido probado en la demo (dibujo de zona: de 342 a 184 viviendas). `PRODUCT.md` y la guía de la demo actualizados tras las decisiones 275 y 276.
  URL de la presentación añadida al README. **Pendiente del responsable:** compartirla, porque sigue privada.

- 2026-11-05: comprobación desde un clon limpio en Windows: `pnpm test` fallaba en `backup-ops.test.ts`, que partía el Dockerfile solo por `
` y Git lo convierte a CRLF. Corregido el test.

- 2026-11-05: el responsable decide mantener en el repositorio público los fixtures con datos reales de Idealista (101 anuncios) y entregar la aplicación así, a sabiendas de que el permiso sigue sin confirmar.

- 2026-11-09: guion completo de la demo en directo en `docs/DEMO-SCRIPT.md`, comprobado contra la demo sin volcar. En la demo ningún anuncio tiene cambios de precio
  (54 fichas revisadas): el guion explica el histórico sin buscar un ejemplo.

- 2026-11-09: **demo actualizada con la decisión 277.** Copia previa de Neon guardada fuera del repositorio; base `neondb` recreada, volcado local restaurado
  sin errores y recuentos idénticos (4 413 anuncios, 4 375 viviendas, 38 grupos, estrategia 1.1.0). `deploy` dos veces con salida 0: `roles unchanged`, primero
  `privileges changed` y después `unchanged`. La demo responde y la ficha de las 7 habitaciones ya no las agrupa.

- 2026-11-09: `docs/VIDEO-SCRIPT.md` revisado frente a los requisitos del PDF: los cumple. Dos retoques tras el volcado.

- 2026-11-09: presentación al día: la diapositiva 8 recoge la decisión 277. La presentación ya está compartida por enlace.

- 2026-11-09: **PR #6 fusionado en `master`** y desplegado en Vercel: la demo responde y el recorrido del guion funciona. Quedan resueltos los pendientes anteriores de este paso:
  retirada de las fotos subida y desplegada, datos volcados de nuevo a Neon y presentación compartida por enlace. **Pendiente del responsable:** grabar el vídeo, añadir su URL al
  README, subir ese último cambio y enviar el formulario de entrega. Sigue sin respuesta de Idealista la pregunta sobre mostrar sus datos.

- 2026-11-09: **vídeo grabado y publicado** en Google Drive, con acceso por enlace; URL añadida al README. **Pendiente del responsable:** subir este cambio y enviar el formulario de entrega.

- 2026-12-02: **presentación en PDF dentro del repositorio** (`docs/presentacion.pdf`). Motivo: la revisión de la entrega señaló que el enlace de
  claude.ai pide iniciar sesión aunque esté compartido. El PDF se generó a partir de los ficheros de las 12 diapositivas, con Chromium; las notas del
  orador no se incluyen. El README enlaza ahora el PDF. **Pendiente del responsable:** subir este cambio.

**Para el paso 3.5:** `deploy` necesita un modo de contraseña en texto plano para Neon. Hay que decidir cómo: un indicador explícito del
proveedor, o recurrir al texto plano cuando el proveedor rechaza el verificador.

---

## [-] 3.5 · Aprovisionamiento y puesta en marcha

**Descartado el 2026-11-05 (decisión 275):** el responsable renuncia a la versión profesional y el proyecto termina en la demostración del 3.4b.
La lista de abajo se conserva como registro de lo que habría hecho falta.

Decisión de producto del responsable (2026-10-21): la puesta en marcha real no ocurre hasta que el TFM esté aprobado. Este paso agrupa todo lo
que el 3.4 dejó fuera por requerir cuentas, dinero o decisiones del propietario. El procedimiento y los comandos están en
`docs/DEPLOYMENT.md`.

```text
Pon en marcha Buscahogar en producción con la arquitectura de la decisión 254: crea las cuentas y los servicios, configura el dominio y los
secretos, ejecuta el primer despliegue y comprueba cada supuesto que el paso 3.4 solo pudo dejar preparado (Neon, Vercel, teselas, latido,
copias). Antes de abrir la web al público, revisa los textos legales y las condiciones de las fuentes.
```

**Lista de traspaso** (detalle en `docs/DEPLOYMENT.md`, «Paso 3.5: lista de traspaso»):

- [ ] Repetir los precios y límites de los proveedores (instantánea del 2026-10-21) y confirmar el presupuesto.
- [ ] Cuentas: Vercel (Pro), Neon (Frankfurt, PostgreSQL 17 con PostGIS), host del worker, almacenamiento S3-compatible, bot de Telegram.
- [ ] Dominio y DNS; `SITE_URL` definitiva.
- [ ] Secretos en los gestores de cada proveedor (nunca en el repositorio); `CLIENT_IP_HEADER=x-forwarded-for` y las variables del limitador.
- [ ] Par de claves `age` generado fuera del servidor; `AGE_RECIPIENT` en el host de copias; la privada custodiada fuera de línea.
- [ ] Primer `deploy` contra Neon, dos veces; cuota mensual real; `env:check --target production` sin avisos.
- [ ] Monitor de latido (dead-man's-switch) con su `HEARTBEAT_URL`; alerta de prueba por Telegram.
- [ ] Verificar en Neon: verificador SCRAM aceptado y `jit` apagado por rol (o el respaldo a nivel de base de datos). **Adelantado en el
      3.4b:** Neon rechaza el verificador (hay que añadir a `deploy` un modo de texto plano) y `jit` por rol funciona.
- [ ] Verificar `attachDatabasePool` y la latencia del proxy frente a Neon dentro de los 200 ms del limitador (fallo abierto).
- [ ] Decidir si hace falta agregar las direcciones IPv6 por `/64` en la clave del limitador.
- [ ] Primera copia real, simulacro de restauración completo y programación diaria de la copia.
- [ ] Proveedor de teselas con acuerdo (clave publicable restringida por dominio) y su atribución.
- [ ] Fotos de Idealista: su uso **no está autorizado** (respuesta de idealista/data, 2026-11-04). Sin acuerdo escrito no hay fotos de esta
      fuente, ni copiadas ni cargadas desde su CDN. Aclarar también si el acceso actual permite usar los datos en un servicio público.
- [ ] Condiciones de Idealista revisadas **antes** de activar `SITE_INDEXING=true`.
- [ ] Rellenar `LEGAL_OWNER_*`, revisar los textos legales y nombrar a los encargados del tratamiento en la política de privacidad.
- [ ] Comprobar que `.env.example` recoge las variables nuevas y decidir qué hacer con el servicio `web` de `docker-compose.yml`.
- [ ] Ejecutar `pnpm e2e` sobre el candidato a producción.

**Notas:**

**Estado: pendiente (no empezar antes de la aprobación del TFM).**

---

# Registro de desviaciones

Cambios sobre esta hoja de ruta y su motivo. Material directo para la memoria.

| Fecha      | Paso | Cambio                                                                                                                                                                                                                          | Motivo                                                                                                                                                                                                                                                                                                                                                                                        |
| ---------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-09-04 | 1.1  | Ronda correctiva completa tras marcarse `[x]` en falso                                                                                                                                                                          | El ciclo SDD se autoinformó `done` sin ejecutar install/build/lint/test; `react` quedó en una RC inventada (regresión sobre la estable ya commiteada), sin `.env.example`, sin `packageManager`, sin Tailwind ni runner de tests. Detalle en `AI-NOTES.md`.                                                                                                                                   |
| 2026-09-04 | 1.1  | Añadidos no previstos en el prompt: `@next/eslint-plugin-next` y `apps/web/src/app/page.tsx`                                                                                                                                    | `eslint-plugin-react@7.37.5` (vía `eslint-config-next/core-web-vitals`) es incompatible con ESLint 10; se sustituye por el plugin de Next directo. `next build` no compila sin página raíz. Decisiones 011 y notas en `AI-NOTES.md`.                                                                                                                                                          |
| 2026-09-04 | 1.1  | Tercera pasada: revisión manual completa y corrección de 13 hallazgos                                                                                                                                                           | Las cuatro puertas en verde no prueban que se cumpla el requisito. `apps/web` no aplicaba la config ESLint compartida, `engines.node` era insuficiente para el código escrito, un clonado limpio no arrancaba y `packages/core` heredaba tipos del DOM. Decisiones 012 y 013; detalle en `AI-NOTES.md`.                                                                                       |
| 2026-09-07 | 1.2  | Partido en tres sesiones por bloqueos del entorno, no del código: fases 1, 2 y 4 el 07-09; fase 3 el 08-09                                                                                                                      | El paso se escribió y documentó entero el 07-09, pero la verificación de tiempo de ejecución tuvo que esperar a tres bloqueos encadenados del entorno: Docker se dio por no instalado siendo falso (ver `AI-NOTES.md`), luego faltaba WSL, y luego el componente «Plataforma de máquina virtual» de Windows. Resuelto el 08-09, la fase 3 pasó sin cambiar una línea de `docker-compose.yml`. |
| 2026-09-08 | 1.2  | Reforzado el criterio de la tarea 3.4 con una tabla marcador, en lugar de comparar solo la versión de PostGIS                                                                                                                   | El criterio escrito («la misma versión prueba que los datos se conservan») no distingue un volumen conservado de uno destruido: al recrearse, Postgres reinstala la extensión con idéntica versión. Se añadió una fila escrita antes del `down`, que sobrevive en 3.4 y desaparece en 3.5. Detalle en `AI-NOTES.md`.                                                                          |
| 2026-09-09 | 1.3  | Partido en cuatro fases encadenadas (PR 1-4) y ejecutado fuera del orden de escritura del propio prompt: la documentación (fase 4) se completó antes de terminar el esquema espacial (fase 2) y de probar la migración (fase 3) | El volumen estimado (700-850 líneas) supera el presupuesto de revisión de 400 líneas y obligó a encadenar PRs; la fase 3 quedó bloqueada por la caída del motor Linux de Docker, inalcanzable en esta sesión, y `CLAUDE.md` exige registrar el trabajo ya hecho en lugar de esperar al cierre completo del paso.                                                                              |
| 2026-09-10 | 1.4  | Reordenado: el paso se detiene en la puerta previa a la propuesta y se adelanta el 1.5 (sonda de la API). Quedan persistidas la exploración y la investigación, y confirmadas las decisiones de producto.                                | La investigación externa cerró en `partial`: la documentación oficial de la API de Idealista está tras solicitud de socio y no es legible, así que la unidad real de `distance`, el radio máximo, la cuota, el tope de resultados paginables y la magnitud de la ofuscación de coordenadas siguen sin confirmar. Ninguno de esos huecos bloquea la forma de los tipos, pero el usuario prefirió obtener evidencia de primera mano antes de fijar `AreaQuery` y `SourcePage`. Detalle en Engram `sdd/core-domain-contracts/research`. |
| 2026-09-10 | 1.5  | Adelantado por delante del 1.4. Ejecutado con `maxItems=50` en vez del mínimo que pide el prompt, con dos llamadas presupuestadas en vez de una, y entregado en bloque único aceptando excepción de tamaño a ~1891 líneas frente a las ~1170 estimadas.                | El paso se contradice a sí mismo: pide «el mínimo de resultados posible», pero su criterio de revisión hace de las coordenadas el punto crítico, y la ofuscación no se detecta con un solo punto. La contradicción se disuelve al ver que la cuota se cobra por petición y no por resultado: pedir 50 cuesta igual que pedir 1. La segunda llamada usa otro `propertyType` para cruzar payloads y averiguar qué campos de `Listing` son realmente opcionales, que es lo que tiene parado el 1.4. El exceso de volumen viene de cubrir con tests cuatro módulos puros por separado; el usuario reconfirmó la excepción sobre la cifra real. |
| 2026-09-14 | 1.6  | `errors.ts` (tarea 2.12 del checklist de `sdd-tasks`) se escribió completo desde el principio de la fase 2 del propio checklist, no tras la tarea 2.11. Entregado en bloque único con excepción de tamaño, sin encadenar las PRs A→B1→B2 que `sdd-tasks` había sugerido. | `cursor.ts` (2.4), `budget.ts` (2.6) y `sweep-planner.ts` (2.11) necesitan importar `IdealistaSweepError` y sus subclases antes de la tarea numerada 2.12: el checklist lista las tareas en el orden de especificación (para que la revisión pueda leerlas en el orden en que el diseño las justifica), no en el orden físico posible de creación de ficheros. Ningún test ni ninguna tarea se omitió, solo cambió el momento de creación de un fichero. Sobre el tamaño: la puerta de tareas registró `size:exception` explícito del usuario para esta sesión (`ask-on-risk` resuelto), documentado en Engram `sdd/idealista-adapter-normalizer/apply-progress`; no se reabre aquí como una desviación nueva, igual que el precedente del paso 1.4. |
| 2026-09-14 | 1.7  | Partido en cuatro fases; solo la fase 1 (núcleo puro, sin I/O) ejecutada. El paso queda en `[~]` con 33 tareas pendientes y nada commiteado. | Docker Desktop no está arrancado en esta máquina, así que no hay contenedor PostgreSQL + PostGIS contra el que probar la escritura, el versionado y la idempotencia, que es lo que verifican las fases 2 a 4. La fase 1 no necesita contenedor y se entregó completa y en verde (198/198). `CLAUDE.md` exige registrar el trabajo ya hecho en lugar de esperar al cierre del paso; mismo precedente que la fase 3 del 1.3. |
| 2026-09-14 | 1.7  | `packages/db/src/seed.ts` deja de ser el no-op deliberado que entregó el paso 1.3 y pasa a sembrar de forma idempotente `sources`, `locations` y `zones` con datos reales del INE (REQ-MIG-03). | El prompt del paso 1.3 pedía «un script de seed vacío» y así se entregó. El barrido del 1.7 necesita que esas tres tablas de referencia existan antes de escribir un solo `listing`, y sembrarlas a mano fuera del repositorio dejaría el paso irreproducible. Decisión de producto P5 de esta sesión. |
| 2026-09-14 | 1.7  | Estimación de volumen superada otra vez: `sdd-tasks` previó ~2020 líneas para el paso completo, y solo la fase 1 sumó 1333 frente a las ~710-800 que esa misma fase tenía estimadas. | Segunda subestimación consecutiva de la fase de tareas: el paso 1.6 previó ~1300 líneas y entregó ~1952. El patrón se repite —cubrir con tests varios módulos puros por separado bajo TDD estricto se estima sistemáticamente por lo bajo—, así que la cifra de `sdd-tasks` se registra como dato del proceso, no como un presupuesto fiable. |
| 2026-09-14 | 1.7  | La fase 2 (dependencias, arnés de base de datos, `coverage-store.ts`, `reference-store.ts`) quedó completa y en verde en el árbol de trabajo, pero no existe evidencia TDD por tarea (RED confirmado, recuento GREEN) para las tareas 2.1-2.14 individualmente. | El batch que ejecutó la fase 2 se interrumpió por el límite de tasa de una API externa antes de persistir su propio informe de progreso. El batch siguiente verificó el estado final de forma independiente —`typecheck` limpio, `test:db -- reference-store coverage-store` en verde (11/11)— y marca 2.1-2.14 como completas sobre esa base, pero es verificación de resultado, no un registro de primera mano del ciclo RED→GREEN. Se anota en vez de fabricar una traza paso a paso que esa sesión no presenció. Detalle en Engram `sdd/zone-sweep-persistence/apply-progress`. |
| 2026-09-14 | 1.7  | El script `"test:db"` de `apps/ingestion/package.json` (tarea 4.6) se añadió antes de tiempo, durante el batch de la fase 3, no en la fase 4 a la que pertenece la tarea. | Bloqueo real, no ampliación de alcance: sin ese script no se podía ejecutar la verificación de la propia fase 3 (`listing-writer.ts`) ni re-verificar la fase 2. La tarea 4.6 de la fase 4 solo tuvo que añadir después el script `"sweep"` que le faltaba. |
| 2026-09-14 | 1.7  | La ejecución de aceptación necesitó rebobinar a mano el cursor de `coverage_jobs` (`update coverage_jobs set cursor = null`) para volver a barrer la misma página. La CLI no expone ninguna bandera de reinicio, así que una segunda invocación idéntica reanuda en la página siguiente: eso prueba reanudación, no idempotencia. Sin el rebobinado, el criterio de revisión del paso —«una segunda ejecución no duplica»— no se puede comprobar con el comando tal cual. Queda como carencia conocida de la CLI: una bandera `--restart` explícita pertenece a un paso posterior, no se añade aquí de tapadillo. |
| 2026-09-14 | 1.8  | Corregido mid-paso el comentario falso de `apps/ingestion/src/sweep/listing-writer.ts:80-82` (tarea DOC-1, alcance añadido por la propia spec del 1.8, no del prompt original) | El comentario afirmaba que las coordenadas están ausentes de todo lo que emite el adaptador de Idealista; falso, y en la dirección peligrosa — `normalizer.ts:36-39` las emite siempre que la fuente las aporta, y el corpus real verificado (obs #127) tenía 50/50 filas con `location` poblada. Cero cambio de comportamiento, solo el comentario. Detalle en `docs/AI-NOTES.md`. |
| 2026-09-14 | 1.8  | `size:exception` aceptado explícitamente por el responsable del proyecto (obs #130) tras revisar el pronóstico de ~1345 líneas (rango 1300-1650) frente al presupuesto de sesión de 800 | El diseño requería, sin margen para recortar sin perder alcance del propio ROADMAP 1.8: el esquema de umbrales, el tipo `CandidatePair`, la consulta de bloqueo con su predicado compartido, la puerta de tests fail-loud, dos pruebas de plan de índice, la CLI de calibración completa y la documentación obligatoria. Se ofrecieron tres límites de corte para encadenar PRs y se declinaron a favor de una sola PR. |
| 2026-09-14/15 | 1.8  | El autojoin del diseño original (`D-Q1`: `alias()` + `lt(a.id,b.id)` como condición del `JOIN`, predicado geográfico en `WHERE`) se reescribió dos veces durante `apply`, hasta una subconsulta `LATERAL` correlacionada con `.limit()` como barrera de optimización — restructuración real de la consulta, no una aserción relajada | Medido contra PostgreSQL real: ni el `WHERE` ni el `ON` del `JOIN` bastan, porque Postgres reordena libremente el árbol de `INNER JOIN`s y prefería el índice de precio incluso con radio estrecho, por una subestimación de coste del planificador sobre un rango parametrizado. Permitido explícitamente por `FB-GIST-NOT-CHOSEN` ("restructure the query"). Consecuencia aceptada por el mismo fallback: `CHK-PRICE-IDX` dejó de ser demostrable con la nueva forma de consulta y se retiró (no se relajó) per `FB-PARTIAL-IDX-NOT-CHOSEN`. Detalle en decisiones 042-045, `docs/DECISIONS.md`. |
| 2026-09-15 | 1.9  | No se escribe nada en `property_listings` en este paso, pese a que el texto literal del paso dice "se persiste en property_listings junto con la decisión y el nombre de la estrategia" | Confirmado en el pre-proposal (Q1, obs #144): 1.9 se mantiene puro en `packages/core`, sin ninguna dependencia de `packages/db` ni conexión a base de datos — `score(a, b)` deriva todo de los dos valores `Listing` en memoria. El texto del paso queda satisfecho por disponibilidad de contrato, no por una inserción real: las columnas `score`/`signals`/`strategy_name`/`strategy_version` de `property_listings` ya existen (ROADMAP 1.3) y `SimilarityResult` ya trae todo lo que necesitan. La inserción real es ROADMAP 1.10. |
| 2026-09-15 | 1.9  | "Revisar a mano una muestra de los grupos formados" es estructuralmente inaplicable en este paso | ROADMAP 1.9 no forma ningún grupo — Q1 excluye explícitamente `findCandidatePairs`, la hidratación de `Listing` desde filas persistidas y la consolidación de `properties` (ROADMAP 1.10/1.11). No hay ningún grupo que muestrear. El artefacto revisable en su lugar es el corpus de 24 pares etiquetados con rationale (`packages/core/test/dedup-corpus.ts`), que es lo que el prompt original pedía explícitamente ("Añade tests con pares etiquetados, incluyendo negativos difíciles"). |
| 2026-09-15/16 | 1.10 | `sdd-spec` y `sdd-design` corrieron en paralelo y devolvieron una contradicción real, no un falso conflicto: si un anuncio sin duplicado detectado ("singleton") recibe o no su propia fila en `property_listings`. Arbitrada por el orquestador antes de `sdd-tasks` (obs #162) a favor del diseño; la especificación recibió su única re-ejecución correctiva (revisión 2) | La especificación original razonaba desde `property_listings` como tabla de coincidencias reales entre dos anuncios y negaba la fila a un singleton. El diseño exigía la fila (D6), forzado porque `score`/`signals` son `NOT NULL` en esa tabla y porque ROADMAP 1.11 consulta `properties`, no `listings` — bajo la lectura de la especificación, con el corpus real medido en la exploración (50 códigos de anuncio distintos entre 50 anuncios, obs #142), casi ningún anuncio real habría tenido fila en `properties` y la página de resultados de 1.11 habría vuelto vacía. Ninguno de los dos artefactos poseía por sí solo el criterio de desempate: fue leer el consumidor aguas abajo lo que lo resolvió. |
| 2026-09-15 | 1.10 | Las tareas 1.7/1.8 (decisiones 051/055) se difirieron erróneamente a la fase 5 por una instrucción de batch que contradecía la ubicación que las propias tareas de `sdd-tasks` ya les daban en la fase 1 | Corregido dentro de la misma unidad de trabajo (Unidad A), antes de empezar la Unidad B: los comentarios del propio esquema ya citaban "decisión 051"/"055" como si existieran, así que se siguió la ubicación original de las tareas en vez de la instrucción de batch conflictiva. Ningún código de producción se vio afectado; ambas decisiones quedaron redactadas en la fase 1 como estaba especificado. |
| 2026-09-15 | 1.10 | El texto literal de la tarea 3.1 especificaba un único fichero de `setupFiles` para la nueva config de vitest de consolidación, en vez de los dos que usa el precedente que la propia tarea cita como "reutilizado verbatim" (`vitest.blocking.config.ts:17`, paso 1.8) | Seguir el texto literal habría hecho fallar la suite incondicionalmente (sin `DATABASE_URL` en el entorno de shell ambiente, solo en `.env`), no "fallar alto solo cuando falta genuinamente" — justo el objetivo declarado de D10. Corregido a los dos ficheros del precedente, byte a byte en el mismo orden, antes de escribir ningún test contra la base de datos real; verificado en rojo con los errores de módulo-no-encontrado esperados, no con errores de entorno. |
| 2026-09-15 | 1.10 | `packages/db/test/helpers/db-client.ts`'s `truncateAll()` (infraestructura de test del paso 1.7) no incluía `dedup_runs`/`dedup_pair_evidence` en su lista de orden por dependencia FK, un hueco preexistente que solo esta fase podía descubrir porque esas tablas no existían cuando el helper se escribió | Descubierto por un recuento absoluto de filas fallando en la propia Unidad C (`4` en vez de `1` esperado) en el test de atomicidad de `writeConsolidation`. Corregido añadiendo ambas tablas explícitamente; reverificado sin regresión en las suites de los pasos 1.7-1.9 (29/29, 18/18), que nunca escriben esas tablas y por tanto nunca dependieron del hueco. El mismo defecto se buscó y se corrigió proactivamente en la copia equivalente del arnés en `apps/ingestion` durante la Unidad D, antes de que causara ningún fallo allí. |
| 2026-09-16 | 1.10 | El corpus real de Idealista (obs #142, 50 anuncios) desapareció de la base de datos de desarrollo durante esta sesión, confirmado directamente contra `buscahogar-db-1`: `listings`/`listing_versions`/`properties`/`sources` en cero filas | Consecuencia aceptada de la decisión 046 (sin base de datos de test separada) combinada con el número de ejecuciones de suites contra base de datos real que este cambio —el mayor del arco, con tres configuraciones fail-loud distintas— disparó en una sola sesión, cada una truncando la base compartida. No es un defecto de este paso, pero sí tiene una consecuencia real para la memoria: el agrupamiento no trivial de este paso (D2/D3) queda demostrado solo contra datos sembrados a propósito (32 tests entre las unidades B y C), nunca contra el corpus real, que ya no puede volver a usarse para el intento sin gastar cuota facturable de nuevo. Detalle completo en las notas de este paso y en `docs/PROMPTS.md`. |
| 2026-09-16 | 1.11 | El paso se parte: se ejecuta solo la planificación (explore → propuesta → spec/diseño → arbitraje) y se detiene antes de `sdd-tasks`, a petición del usuario por cuota disponible | Se prefirió cerrar en un límite limpio con el registro documental hecho antes que arrancar `sdd-tasks` y la implementación —el bloque más grande del paso, con una previsión de ~1364 líneas— y dejarlo a medias. Los cinco artefactos de planificación quedan persistidos en Engram y la reanudación es `/gentle-sdd-continue web-search-listing`. Ninguna decisión queda implícita: las tres de producto y las siete técnicas están registradas y arbitradas. |
| 2026-09-16 | 1.11 | La regla de `CLAUDE.md` «Credenciales solo en `apps/ingestion`. Nunca en `apps/web`» ha quedado obsoleta: contradice al propio `docs/ARCHITECTURE.md` y a la decisión 004, que exigen Server Components consultando `db` directamente | La contradicción estaba escrita en **tres** sitios a la vez (`CLAUDE.md`, la prosa de la decisión 015 y el comentario de `docker-compose.yml:64-65`) y ninguno era un descuido: la 015 la declara explícitamente «intencionada». Resuelta por decisión del usuario a favor de un rol de solo lectura propio para `web`. Se enmienda por entrada nueva (056) en vez de reescribir la 015, siguiendo la convención del propio repositorio —el título de la decisión 050 es literalmente «no enmienda la decisión 019»— porque el registro de decisiones es evidencia append-only del TFM. `CLAUDE.md` y el comentario del compose sí se reescriben: son instrucciones vivas, no evidencia. |
| 2026-09-16 | 1.11 | «Ubicación» como filtro no puede implementarse como se lee en el enunciado del paso: `properties.locationId` está a `NULL` en el 100 % de las filas reales | `normalizer.ts:59` fija `location: undefined` para Idealista porque la fuente no da datos de INE/provincia, así que un filtro de zona por igualdad habría devuelto cero resultados siempre, en silencio. Sustituido por centro + radio sobre `properties.locationGeography` (PD-3), la única geografía poblada. Obliga a generalizar `withinMeters()`, hoy fijada a `listings.locationGeography`. La resolución canónica de zonas que haría útil un filtro por `locationId` la sigue debiendo el paso 1.13. |
| 2026-09-16 | 1.11 | El requisito de imágenes no era implementable con el modelo de datos existente: no había ninguna URL de imagen persistida en ninguna tabla, pese a que los fixtures traen `thumbnail` en 100/100 elementos | `rawElementSchema` nunca declaró el campo. El paso absorbe la captura de extremo a extremo (normalizador, esquema, columna en `listings` y `properties`, consolidación) en vez de aplazarla a un micro-ciclo aparte, porque el coste resultó mucho menor de lo estimado: al ser `rawElementSchema` un `z.looseObject`, la clave ya está preservada dentro de `listing_versions.raw` y el relleno de las filas existentes es un backfill **sin gasto de cuota**. La exploración había estimado que haría falta reingestar; era falso. |
| 2026-09-17 | 1.11 | `sdd-apply` escribió y typecheckeó las 39 tareas del checklist, pero la migración `0006` no se aplicó y ninguna suite respaldada por PostgreSQL real (nueva o preexistente) pudo ejecutarse | Docker Desktop no está disponible en este entorno de ejecución: los 25 tests fail-loud de `apps/ingestion` y los de `packages/db` (incluidos ficheros sin tocar en este cambio, como `spatial.test.ts`) fallan por igual con `ECONNREFUSED`, confirmando bloqueo de infraestructura y no una regresión introducida aquí. `packages/db` compila limpio contra la migración generada. Mismo patrón que las fases bloqueadas por Docker de los pasos 1.2/1.3/1.7 — se registra el trabajo hecho en vez de esperar al cierre completo del paso. Reanudación: levantar `docker compose up -d`, aplicar `pnpm db:migrate`, y entonces ejecutar `pnpm --filter @buscahogar/ingestion test:db` para obtener evidencia real de `backfillThumbnails`. |
| 2026-09-17 | 1.11 | El prerrequisito humano (rol de PostgreSQL de solo lectura para `apps/web`) sigue sin resolverse; las tres comprobaciones de aceptación manual quedan pendientes | El código fail-loud de `apps/web/src/server/db.ts` y su test (DATABASE_URL ausente) están completos y verificados sin necesitar la credencial real. Las tres comprobaciones que sí la necesitan —bundle de cliente, rechazo de escritura, sesión limpia— pasan a la lista «Revisar» de este mismo paso, sin fabricar un test que fingiera demostrarlas. |
| 2026-09-17 | 1.11 | El cableado de la credencial de `web` usó `${WEB_DATABASE_URL:?...}` en `docker-compose.yml`, lo que rompía `docker compose up -d` para todos los perfiles y contradecía la garantía de la decisión 015 | La forma `:?` de Compose aborta la interpolación del fichero entero en tiempo de parseo, no del servicio que la contiene, así que una variable que solo necesita el perfil `app` se convertía en requisito global. Detectado por el orquestador al verificar el entorno con `docker compose ps`, no por ningún test: no existe ninguno que parsee el compose. Corregido a `${WEB_DATABASE_URL}`; el fallo ruidoso se conserva en `apps/web/src/server/db.ts`, que ya lanza un error nombrado citando la decisión 056 y está probado. Verificado: `docker compose config --services` devuelve solo `db`. Detalle en `AI-NOTES.md`. |
| 2026-09-17 | 1.11 | La subconsulta del recuento de fuentes (A-1) emitía `"id"` sin cualificar y Postgres la rechazaba con 42702; los 21 tests de `.toSQL()` estaban en verde y la consulta no había funcionado nunca | Interpolar columnas de Drizzle en una plantilla `sql` situada en la PROYECCIÓN las emite sin prefijo de tabla. Detectado al ejecutar la página por primera vez: las URL válidas daban 500 y las inválidas 200. Corregido con alias internos (`src_pl`/`src_l`) y correlación externa cualificada, más un fichero nuevo `packages/db/test/search/search.db.test.ts` que EJECUTA la consulta contra Postgres —su primer caso corre con las tablas vacías, porque 42702 es error de parseo— verificado en rojo. Matiza la estrategia de pruebas del diseño (D3): `.toSQL()` prueba la intención del constructor, no la validez del SQL. Detalle en `AI-NOTES.md`. |
| 2026-09-17 | 1.11 | `result-card.tsx` importaba `./thumbnail-source.js` y Turbopack no resolvía el módulo, pese a que `tsc --noEmit` pasaba limpio | El `tsconfig` compartido usa `moduleResolution: "Bundler"`, bajo el que TypeScript acepta el sufijo `.js` de NodeNext y lo mapea al `.ts`, pero el empaquetador de Next no. El resto de `apps/web` importa sin extensión (`@/components/result-card`), así que el fichero era el único fuera de convención. Detectado por el primer `next build` del paso; ninguna suite lo veía porque ninguna empaqueta. Corregido quitando la extensión. |
| 2026-09-18 | 1.12 | Sesión de `sdd-apply` partida: WU1 (numPhotos) y WU2 (capa de consulta) completos y verificados en verde contra Postgres real (28/54 tareas), WU3 (página web) detenida a las 4/23 tareas — solo dos ayudantes puros, nada de la ruta ni los componentes de renderizado | Instrucción explícita de conservar cuota a mitad de sesión: mismo precedente que la fase 3 del 1.11 (Docker caído) — se registra el trabajo hecho en vez de forzar un cierre completo a medias. A diferencia del 1.11, aquí no hubo bloqueo de entorno: Docker estuvo sano toda la sesión. Se descubrió además un bloqueo real de infraestructura para el arnés `renderToStaticMarkup` del arbitraje AR-9 — Vite/Rolldown rechaza JSX en `.tsx` porque `apps/web/tsconfig.json` exige `jsx: "preserve"` para el propio pipeline de Next — diagnosticado con una prueba de humo aislada, no resuelto, sin ningún fichero roto dejado en el árbol. Dos correcciones de diseño detectadas solo por ejecución real, ninguna por `.toSQL()`: el build de `@buscahogar/core` (no solo `@buscahogar/db`) es requisito de orden antes de testear `apps/ingestion`; la proyección de anchor con `min(uuid)` que proponía el diseño no existe en ningún PostgreSQL — se usó el propio fallback `ORDER BY … LIMIT 1` que el diseño ya documentaba sin saber que era obligatorio. Detalle completo en Engram `sdd/property-detail-source-links/apply-progress`. |
| 2026-09-19 | 1.12 | Sesión de `sdd-apply` reanudada: WU3 completo (23/23) y Fase 4 parcial. `Docker Desktop no estuvo disponible en esta máquina desde el arranque de la sesión`, así que las cuatro puertas fail-loud y la suite por defecto de `packages/db` no se pudieron re-ejecutar; se reporta como "no ejecutado", nunca como "en verde" | Mismo patrón que las fases bloqueadas por Docker de los pasos 1.2/1.3/1.7/1.11: se prioriza el trabajo que no depende de infraestructura (todo `apps/web`, que corre sobre node puro) y se deja constancia explícita de lo que queda sin re-confirmar. El bloqueo AR-9 heredado de la sesión anterior SÍ se resolvió, con presupuesto acotado: la clave correcta en Vite 8 (basado en Rolldown) es `oxc.jsx`, no `esbuild.jsx` — Vite 8 ignora las opciones de `esbuild` cuando `oxc` está presente, algo que el mensaje de aviso de la propia herramienta reveló al primer intento fallido. Verificado primero con una prueba de humo aislada (`<div>hello</div>` sin código de proyecto), antes de tocar ningún componente real — evitó re-diagnosticar el arnés desde dentro de un test con lógica de negocio. Un segundo hallazgo de infraestructura, menor: `vitest.config.ts` tampoco resuelve el alias `@/*` de `tsconfig.json` sin declararlo también en `resolve.alias` — ningún test lo había necesitado hasta que `page.tsx` (primer fichero bajo `test/**` que importa transitivamente algo con ese especificador) lo expuso. Detalle completo en `docs/AI-NOTES.md` y en Engram `sdd/property-detail-source-links/apply-progress` (revisión 4). |
| 2026-09-19 | 1.12 | Sesión de `sdd-verify` (independiente de `sdd-apply`): re-ejecución de 814 tests contra Postgres real en máquina con Docker disponible. Veredicto: **PASS** (0 fallos, 0 saltados). El paso se archiva y cierra per obs #202. | Docker Desktop estuvo inactivo durante `sdd-apply` en esta máquina, impidiendo re-confirmar las cuatro puertas fail-loud; la fase de verificación las re-ejecutó de forma independiente con éxito completo. Todas las subconsultas correlacionadas verificadas EJECUTANDO (no `.toSQL()` solo); ambas rulings de arbitraje realizadas con código/fuente (obs #193/#194). La galería de imágenes no se implementa deliberadamente: Idealista partner docs inaccesibles, sin endpoint de detalle documentado ni términos legibles — obs #189 documenta la evidencia; es su propio paso futuro. Lo que se envía: carousel de una imagen por fuente + conteo de fotos (fechado) + enlace a cada anuncio. Dos MANUAL ACCEPTANCE items permanecen como residuales por diseño (carrusel sin JS, N=1 tono visual), no como brechas. |
| 2026-09-21 | 1.13 | El tope por sesión que pide el enunciado del paso («y por sesión») **no se implementa, deliberadamente** — decisión de mantenimiento D5 | No existe ningún mecanismo de autenticación, cookie ni sesión en ningún punto del monorepo (grepado explícitamente: ningún paquete de sesión en ningún `package.json`, ningún middleware que lea una cookie). Un contador por proceso no significaría nada entre usuarios concurrentes reales. Publicar un tope que no hace nada, en silencio, es peor que no publicarlo y decirlo así. El presupuesto diario persistente (unidad B) sí es significativo y vive en la base de datos. |
| 2026-09-21 | 1.13 | `sdd-spec` y `sdd-design` corrieron en paralelo y produjeron **cinco contradicciones reales**, arbitradas por el orquestador (obs #217) a favor del diseño en los cinco casos, siempre porque el diseño había leído el código real y la especificación había razonado desde la prosa de la propuesta | La más peligrosa, CR-15: bajo `ON CONFLICT DO NOTHING` como mecanismo de fusión del catálogo (tal y como lo daba por hecho la especificación), el escenario de Granada de la propia especificación habría **probado la regresión que debía impedir** — Granada conserva su fila pero nunca gana centroide, la única zona que funciona hoy deja de ser barrible en silencio, y el test habría pasado en verde. Detalle completo de las cinco reglas en Engram `sdd/on-demand-coverage/arbitration` (obs #217). |
| 2026-09-21/22 | 1.13 | El ledger de intentos (`gentle-ai sdd-attempt`) bloqueó **dos veces** por contabilidad de líneas cambiadas, porque no se commiteó nada entre unidades de trabajo y cada intento nuevo se cobraba las líneas de las unidades ya terminadas | Requirió un `reset` autorizado explícitamente por el responsable del proyecto en ambas ocasiones. Lección para el proceso, registrada aquí para no repetirla: cada unidad de trabajo debe commitearse antes de adquirir el siguiente token de intento, no acumular varias unidades sin commitear en el mismo árbol de trabajo. |
| 2026-09-22 | 1.13 | La unidad de trabajo D (interfaz web) cerró en aproximadamente **4.200 líneas** frente a una previsión de ~1.050 en el desglose de `sdd-tasks`; el alcance no se comprimió para ajustar la cifra | Cubierto por la `size:exception` ya aceptada para el cambio completo (`delivery_strategy: exception-ok`, obs #211). El presupuesto constriñe cómo se trocea el trabajo, nunca el propio código: recortar comentarios, tests o alcance real solo para acercarse a la cifra estimada habría sido peor que reportar la cifra real y por qué no baja más. |
| 2026-09-22 | 1.13 | Las tareas 10.5 y 10.6 (aprovisionar el segundo rol de PostgreSQL `INSERT`-only sobre `coverage_jobs`, y ejecutar en verde el test de privilegio negativo que lo comprueba) quedan sin hacer; el paso se marca `[~]`, no `[x]` | Ningún agente tiene permiso para crear roles de PostgreSQL ni para leer o escribir `.env`. El test negativo (`apps/web/test/db/coverage-role-privileges.test.ts`, 7 casos) está escrito y gateado con `describeWithCoverageDb` (salta en silencio sin `WEB_COVERAGE_DATABASE_URL`, confirmado saltado esta sesión) pero **nunca se ha ejecutado en verde ni una sola vez** — su resultado real es desconocido hasta que el responsable del proyecto complete el aprovisionamiento. **Nota corregida (2026-09-23, tras la segunda pasada de `sdd-verify`, obs #231): esta fila ya no describe el estado real.** El responsable del proyecto completó el aprovisionamiento, y el test citado se ejecutó por primera vez esa sesión — 7/7 en verde, no "nunca". Se corrige en el sitio, sin borrar, como constancia de que la fila era correcta cuando se escribió y dejó de serlo; ver las filas siguientes para el relato completo del cierre. |
| 2026-09-23 | 1.13 | `sdd-verify` (primera pasada, obs #231) encontró **dos hallazgos CRÍTICOS reales**, ninguno relacionado con 10.5/10.6: (C1) `apps/web/src/components/coverage-status.tsx` importaba `./coverage-status-policy.js` — extensión inexistente en disco — y rompía `next build` en seco; (C2) la migración `0008` añadía `search_name text NOT NULL` sin valor por defecto ni backfill, y fallaría contra cualquier base de datos ya sembrada | Ninguna sesión de aplicación anterior había ejecutado `pnpm build` (workspace completo) ni probado la migración `0008` contra una base de datos con filas preexistentes — ver `docs/AI-NOTES.md`, entradas 2026-09-23 y 2026-09-22. Corregidos en una ronda acotada de 57 líneas (3 ficheros): se retiró la extensión `.js` del import (C1); la migración se reescribió en tres sentencias — `ADD COLUMN` nullable, `UPDATE` de backfill con plegado de acentos, `SET NOT NULL` (C2). Detalle completo, con la reproducción de ambos `RED` contra PostgreSQL real, en Engram `sdd/on-demand-coverage/apply-progress-5` (obs #232). |
| 2026-09-23 | 1.13 | `sdd-verify` (obs #231) encontró que los `GRANT` de `web_readonly`/`web_coverage` no existían en ningún fichero versionado del repositorio (hallazgo W5), y que recrear la base de datos para probar C2 los había borrado en silencio sin que ningún test lo detectara | Ambos roles conectan solo desde la suite de integración cuando la variable de entorno correspondiente está definida; toda la suite conecta como el propietario el resto del tiempo, así que la pérdida de un `GRANT` per-database no tiene ninguna puerta de calidad que la note. Corregido con un script de bootstrap committeado e idempotente, `packages/db/sql/bootstrap-roles-grants.sql` (decisión 069), aplicado y verificado contra la base viva con `has_table_privilege()` en esta misma sesión de cierre. |
| 2026-09-23 | 1.13 | `sdd-verify` (obs #231) confirmó explícitamente que el test de privilegio negativo de `web_coverage`, escrito en el paso 1.13 y jamás ejecutado hasta esa sesión, **no habría podido pasar tal y como estaba escrito**: su propio caso positivo sembraba un `coverage_job` pendiente que colisionaba con el índice único parcial (`23505`) antes de que el permiso llegara a evaluarse | Un test nunca ejecutado puede llevar un defecto real invisible a la inspección — el mismo riesgo que la primera pasada de `sdd-verify` ya había nombrado explícitamente como pendiente. Corregido borrando la fila sembrada con la conexión propietaria antes del intento de `INSERT` del rol de cobertura; el propio caso NEGATIVO de `DELETE` de la suite es la prueba de que el rol de cobertura no podría haber hecho ese borrado él mismo. Detalle en `sdd/on-demand-coverage/apply-progress-5` (obs #232) y en `docs/AI-NOTES.md`, entrada 2026-09-23. |
| 2026-09-23 | 1.13 | Continuación — adaptación del conversor al fichero real: **~1078 líneas cambiadas** en código/tests hand-authored (sin contar el artefacto generado ni los datos crudos) frente al presupuesto de ~600 de la tarea | El fichero real resultó tener una forma distinta a la prevista por el diseño de la decisión 066 (una fila por municipio, no una jerarquía de entidades), lo que obligó a reescribir cinco módulos existentes (`ngmep-parse`, `join`, `geo`, `sanity`, el composition root) y añadir dos nuevos (`numeric.ts` para la coma decimal, `provincias-parse.ts`) con su propio test-first cada uno (decisión 070). El presupuesto no se recortó a costa de tests o de alcance real; se reporta la cifra real. |
| 2026-09-23 | 1.13 | Continuación — `packages/db/test/seed.test.ts` (4-5 de sus 6 tests) queda en ROJO dentro de `pnpm -r test` tras poblar el catálogo real; **no corregido en esta sesión, deliberadamente fuera de alcance** | `seedReferenceData(db)` sin catálogo explícito usa ahora `DEFAULT_CATALOGUE` = 8132 filas reales (antes, 1 fila placeholder). `seedReferenceData` inserta fila a fila con `INSERT`+`SELECT`+`INSERT` secuenciales dentro de una única transacción (`packages/db/src/seed.ts`) — con 8132 filas son ~24k idas y vueltas, ~20-35 s reales (confirmado ejecutando `pnpm --filter @buscahogar/db run seed` de verdad: 23,8 s, éxito). Eso excede el timeout por defecto de vitest (5 s test / 10 s hook); el test abandonado deja una transacción en vuelo que colisiona con el `TRUNCATE` del siguiente `beforeEach` y produce un deadlock real de PostgreSQL en pasadas posteriores. Es un cuello de botella de escalado preexistente en `seed.ts`, invisible mientras el catálogo tenía 1 fila, expuesto por primera vez al poblarlo de verdad — ortogonal al conversor (`apps/ingestion/src/catalogue/`), que es el alcance de esta tarea. Las cuatro suites respaldadas por Docker y el resto de `pnpm -r test` (core/ingestion/web) no se ven afectadas: ningún otro fichero de test llama a `seedReferenceData()` sin catálogo explícito. Queda para que el responsable del proyecto decida el remedio (lote de inserción en `seed.ts`, o que estos tests concretos usen un catálogo sintético pequeño en vez del real). |
| 2026-09-24 | 1.14 | **~1670 líneas cambiadas** (~1418 de código, tests y fixtures más ~256 de documentación, sin `pnpm-lock.yaml`) frente a un pronóstico de ~790 y un presupuesto de 800 | El `size:exception` se aceptó antes de aplicar esperando un exceso ligero. El grueso del exceso son los tests (588 líneas, 87 casos) y el fixture XML comentado, no lógica de producción (`src/` ~664 líneas en 10 ficheros). No se recortaron tests ni alcance para ajustarse a la cifra. El registro nativo de intentos bloqueó el cierre (1728 líneas frente al límite de 900) y el responsable autorizó el reinicio antes de verificar. El núcleo no se tocó: la abstracción `PropertySource<T>` resistió sin cambios. |
| 2026-09-24 | 1.15 | Desarrollado en tres unidades de trabajo (PR1 → PR2 → PR3) sobre ramas apiladas temporales (`security-hardening-1/2/3`) en vez de una sola; al cerrar, el responsable del proyecto decidió no abrir PRs encadenadas: las tres ramas se integraron por avance rápido en `feature-fase1` (11 commits, sin commits de merge), se subió `feature-fase1` y se borraron las ramas temporales, que nunca llegaron al remoto | El pronóstico de `sdd-tasks` (~1300-1450 líneas totales) superaba con holgura el presupuesto de sesión (800/PR); el propio diseño (#262) ya preveía la partición en tres unidades de trabajo, y el responsable del proyecto aceptó `auto-chain` como estrategia de entrega (obs #263, D10). |
| 2026-09-24 | 1.15 | La PR2 se aceptó con `size:exception` explícito: ~1137 líneas autoradas sin `pnpm-lock.yaml` (~1148 con él) frente al presupuesto de sesión de 800 y a la previsión propia del diseño de ~500-600 | El exceso es casi enteramente cobertura de test obligatoria por spec (8 ficheros de test nuevos, 39 casos) y código de producción directamente exigido por el diseño; no se recortó alcance ni tests para ajustar la cifra, misma disciplina que los pasos 1.8, 1.13 y 1.14. |
| 2026-09-24 | 1.15 | Se añadió una purga programada de `coverage_client_quota` en el worker periódico de `apps/ingestion` (D9), además de la purga perezosa ya prevista por spec #261/diseño #262 | El responsable del proyecto sobrescribió explícitamente la cláusula de spec #261 ("no un paso programado aparte") tras revisar el diseño (obs #263): la purga perezosa por sí sola no acota la retención de un cliente que deja de registrar cobertura. Ver decisión 082. |
| 2026-09-24 | 1.15 | El orden de comprobación del registro de cobertura (tope global de solo lectura ANTES que el consumo por cliente) difiere del orden de la redacción original de la propuesta (que comprobaba primero el límite por cliente) | El diseño (#262, decisión 079), razonando desde el propio código de `coverage.ts`, invirtió el orden para no gastar nunca la cuota de un cliente en un registro que de todos modos iba a rechazarse por el tope global — obligó a una re-ejecución correctiva de `sdd-spec` (revisión 2). Ver decisión 079 y `docs/AI-NOTES.md`. |
| 2026-09-24 | 1.15 | Se añadió al alcance el cableado de las variables de entorno nuevas de `apps/web` en `docker-compose.yml` (`WEB_COVERAGE_DATABASE_URL`, `NEW_ZONES_DAILY_CAP` y las del limitador) | El prompt del propio paso no lo pedía explícitamente, pero D5 del pre-proposal (obs #257) lo identificó como parte necesaria del cierre de seguridad: sin ese cableado, el servicio web en contenedor no podría usar ninguna de las credenciales/límites nuevos. |
| 2026-09-24 | 1.15 | PR3 cerró en **1047 líneas cambiadas** (código 370: 334 inserciones/36 borrados; documentación obligatoria 677: `docs/AI-NOTES.md` 294, `docs/DECISIONS.md` 241, `docs/ROADMAP.md` 65, `docs/PROMPTS.md` 40, `docs/ARCHITECTURE.md` 22, `CLAUDE.md` 15) frente al presupuesto de sesión de 800 y a la previsión propia del diseño de ~300-400 | El código (370 líneas) cerró bien dentro de presupuesto; el exceso es enteramente documentación obligatoria por `CLAUDE.md` ("Registro obligatorio al terminar cada tarea"): once entradas nuevas de `docs/AI-NOTES.md` (un fallo intermedio real por entrada, de los tres PRs del paso completo) y once decisiones nuevas de `docs/DECISIONS.md` (074-084: 074-081 del diseño, 082 la purga programada D9, 083 el sobreconteo de cuota como fallo cerrado y 084 la corrección de `frame-ancestors`). No se recortó ninguna entrada para ajustar la cifra — mismo criterio que el resto del proyecto. Recomendado `size:exception` para esta PR3. |
| 2026-09-25/28 | 2.3 | La integración en producción se aplaza deliberadamente: este paso queda evaluación-only, sin migración de esquema, sin ruta de descarga real y sin ningún cambio en `apps/ingestion/src/dedup/reprocess-core.ts` (D7, preproposal) | D7 fue una decisión de producto confirmada por el responsable del proyecto antes de la propuesta: medir la aportación de la imagen sobre el mismo conjunto etiquetado de 2.2 no requiere que la señal llegue a producción todavía, y añadirla habría exigido decisiones adicionales (descarga y almacenamiento de miniaturas reales, cuota) fuera del alcance de este paso. Queda como paso de ROADMAP futuro. |
| 2026-09-25/28 | 2.3 | El requisito de determinismo del hash ("Reference platform is local Windows, no CI required" de la spec) se verificó solo en la máquina local del mantenedor, nunca contra un sistema de integración continua | Este repositorio no tiene ningún flujo de trabajo de CI (`.github/` no existe, mismo hueco ya registrado en el paso 1.13). El criterio "CI" de la propuesta original se reinterpretó, con acuerdo explícito reflejado en spec/design, como determinismo verificado en la plataforma de referencia real del proyecto — no como una promesa de reproducibilidad multiplataforma sin evidencia. |
| 2026-09-25/28 | 2.3 | "El mismo conjunto etiquetado" (texto literal del prompt del paso) se satisface con imágenes SIMULADAS adjuntas a las mismas 24 parejas de 2.2, no con fotografías reales de esas parejas | El corpus de 24 parejas (packages/core/src/evaluation/dedup-corpus.ts, decisión 090) nunca tuvo imágenes — son `Listing` construidos a mano para el paso 1.9/2.2, sin miniatura real asociada. D2/D5 (preproposal) ya anticipaban esta limitación: transformaciones controladas de fotografías CC0 atadas a las MISMAS 24 parejas, no una fuente de imágenes nueva ni distinta. El caveat de evidencia simulada se declara en los tres formatos del CLI (decisión 099). |
| 2026-09-25/28 | 2.3 | El paso se ejecutó en varios lotes de `sdd-apply` (núcleo puro → pipeline de ingesta → fixtures/calibración → ablación en el CLI → documentación), con una puerta de revisión fotográfica del responsable del proyecto entre el lote de núcleo/pipeline y el de fixtures | El pronóstico de `sdd-tasks` (~2100 líneas autoradas) superaba con holgura el presupuesto de sesión, y la propia tarea 3.1 (aportar o autorizar la descarga de las 18 fotos CC0) es una precondición exclusiva del mantenedor que ningún agente puede resolver por su cuenta — el mismo patrón de "precondición humana" ya visto en los pasos 1.13/1.5. `size:exception` aceptado explícitamente para la PR única resultante, con partición por commits (precedente: paso 2.2). |
| 2026-09-29 | 2.4 | Además de índices, el paso cambió la configuración del entorno: `jit = off` para `web_readonly` (decisión 101) | Con los índices, `geo-25km-price` seguía por encima del objetivo (p95 651 ms) por la compilación JIT, no por falta de índice. El responsable eligió corregirlo en el rol de la búsqueda en vez de dejarlo como fallo pendiente. |
| 2026-09-29 | 2.4 | Tres commits (generador → CLI de medición → índices y documentación) con el procedimiento de banco entre el segundo y el tercero, y `size:exception` aceptado | ~1.400 líneas autoradas frente al presupuesto de 800; el tercer commit depende de medir primero. Los dos primeros commits suspendieron la validación de contexto limpio y se corrigieron una vez cada uno (coordenadas del generador; `pg_buffercache_evict()` sin argumentos, inexistente en PostgreSQL 17, y el informe antes/después sin CLI). |
| 2026-09-29 | 2.4 | La sesión se partió en dos por la cuota de uso: los commits A y B en la primera, el procedimiento de banco, el commit C y el registro en la segunda | Parada limpia entre commits validados, sin trabajo a medias. |
| 2026-09-29/30 | 2.5 | Dividido en cuatro unidades de trabajo (S1-S4), un commit cada una, con `size:exception` aceptado | ~2.700, ~930, ~4.240 y ~1.450 líneas autoradas (código y tests, sin documentación ni snapshots generados) frente a una previsión total de 2.100-2.500 y un presupuesto de 800: la previsión de `sdd-tasks` se quedó unas tres veces corta y más de la mitad son tests. Cada unidad es desplegable y reversible por separado. |
| 2026-09-29/30 | 2.5 | La purga de zonas reinicia la zona (`uncovered`, job y señales fuera) en lugar de borrar su fila | `zones` es el catálogo INE sembrado (~8.100 filas) que consultan la interfaz y `locations-query`; la propuesta original hablaba de borrar. Decisión 108. |
| 2026-09-29/30 | 2.5 | El paso se entrega con la retirada de anuncios inactiva: `DELISTED_OMISSION_CONFIRMED = false` hasta que el responsable ejecute la sonda | No se sabe cómo responde la API a un `adIds` dado de baja y la documentación no lo dice; retirar sin evidencia marcaría inactivos anuncios vivos, y un falso positivo aquí hace desaparecer la vivienda de la búsqueda. La sonda gasta cuota real y no la ejecuta un agente. Decisión 105. |
| 2026-09-29 | 2.5 | En S2, un `pnpm migrate` sin variables de entorno se ejecutó contra la base de DESARROLLO y aplicó la migración 0014 (con su relleno) | El entorno del shell no persiste entre llamadas de Bash y la variable de la base desechable no llegó al comando. Sin pérdida de datos (migración aditiva y compatible con el código anterior), pero contra la regla de no tocar esa base. Desde S3, todas las variables van en línea en el mismo comando. Detalle en `AI-NOTES.md`. |
| 2026-09-30 | 2.5 | En S4, una ejecución de los tests de `apps/web` sin `WEB_DATABASE_URL` ni `WEB_COVERAGE_DATABASE_URL` en línea escribió dos filas de prueba en `coverage_client_quota` de la base de desarrollo | `.env` apunta esas dos variables a la base de desarrollo y solo `DATABASE_URL` se sobrescribió. Dos filas de cuota de un día, que la purga programada borra sola; nada más cambió (señales y jobs siguen en 0). Detalle en `AI-NOTES.md`. |
| 2026-09-30 | 2.5 | La sonda de `adIds` la ejecutó el asistente, no el responsable, y el paso pasa a `[x]` | El responsable no conocía ningún anuncio dado de baja y autorizó 4-5 búsquedas. Una búsqueda completa de un círculo de 170 m cruzada con la fixture del 10 de septiembre identificó uno. La sonda confirmó `omitted` y la constante pasó a `true` junto con su fixture. Coste real: 4 búsquedas y 2 tokens. |
| 2026-09-30 | 2.6 | La planificación necesitó una ronda de corrección extra, autorizada: la puerta de diseño falló dos veces | La especificación y el diseño, escritos en paralelo, se contradecían (vértice de cierre) y el diseño clasificaba mal el lazo como `degenerate`. Detalle en `AI-NOTES.md`. |
| 2026-09-30 | 2.6 | El responsable sustituyó el «plugin de dibujo» de la propuesta (P2) por un control de dibujo propio | `leaflet-draw` está sin mantenimiento desde 2018 y tiene un error conocido en `showArea`; Geoman es pesado. Decisión 114. |
| 2026-09-30 | 2.6 | La medición de U3 y los veredictos G1/G2 (tareas 3.3-3.5) quedan aplazados; los tests de base de datos están escritos y no ejecutados; el paso queda `[~]` | Docker estaba parado durante la aplicación. Se ejecutaron el 2026-10-01 (G1 y G2 cumplen; suite de base de datos 11 de 11 tras corregir el propio test), junto con la aceptación manual en el navegador; el paso pasa a `[x]`. |
| 2026-09-30 | 2.6 | Los tests de guarda se escribieron en U4a pero se commitearon con U4b | Antes de existir los componentes fallaban por construcción; commitearlos con U4b mantiene verde cada commit. |
| 2026-10-01 | 3.1 | El volumen superó el presupuesto de sesión (~3160 líneas autoradas frente a las 2400-3200 previstas, con U2 y U3 por encima de su tramo) y se aceptó `size:exception`; se partió en un commit por unidad (U1-U5) más una unidad extra de corrección, U2b | La previsión de `sdd-tasks` ya advertía de que el volumen era alto. U2b no estaba planificada: surgió al medir el corpus de desarrollo (decisión 124) y se hizo en un commit propio para mantener cada unidad con una finalidad. Precedente: pasos 2.2 y 2.3. |
| 2026-10-01 | 3.1 | Las URL existentes con `minPrice`/`maxPrice` pasan a interpretarse en euros; antes el valor se pasaba sin convertir y se trataba como céntimos | Error latente: el formulario y las frases de lenguaje natural hablan euros, y dejar céntimos en la URL daba dos significados al mismo parámetro. Corregido dentro del 3.1 (U1, decisión 121). |
| 2026-10-01 | 3.1 | La tarea 4.2 `buildInterpretHref` no se construyó | Ningún consumidor: la elección del lugar es un grupo de radios dentro del panel, así que no hace falta un enlace de vuelta a una interpretación. |
| 2026-10-20 | 3.2 | Paso no previsto en la hoja de ruta, abierto por un fallo reportado (búsqueda vacía en una zona «cubierta») | La causa no estaba en la búsqueda sino en las suites que vaciaban la base de desarrollo (decisión 046, ahora cerrada por la 245). |
| 2026-10-20 | 3.2 | El diseño descartó `initdb.d` y el script `\gexec` de Compose en favor de un `globalSetup` que crea y migra la base `_test`; la spec se enmendó (revisión 2) | `initdb.d` solo corre sobre un volumen vacío y obligaría a recrearlo; el `globalSetup` funciona sobre cualquier volumen y falla alto si Docker está parado. |
| 2026-10-20 | 3.2 | `search-bench.db.test.ts` se modificó, fuera del alcance previsto | El nuevo guardián destapó que su `afterAll` con `truncateAll` habría vaciado `buscahogar_bench` (1M de filas); ahora usa `truncateBenchTables` local, condicionado a que el test haya generado los datos. |
| 2026-10-20 | 3.2 | El texto del aviso difiere del diseño: añade el nexo causal y quita la repetición de «Los filtros aplicados» | Resultado de `impeccable clarify`; decisión 246. |
| 2026-10-20 | 3.2 | `.env.example` no se actualizó; el nombre de las bases `_test` se documenta solo en el README | Ningún agente puede leer ni escribir ese fichero (permisos). Como no hay variable de test nueva, no hay nada que añadir salvo la nota sobre `BENCH_DATABASE_URL`, pendiente del responsable. |
| 2026-10-20 | 3.2 | Los datos reales de Granada (alquiler) se cargaron en operativa, tras el commit 1, con un barrido de 2 peticiones y umbrales de reprocesado elegidos por el responsable | La base de desarrollo estaba vacía de anuncios; los umbrales `BLOCKING_*` solo viven en `.env`. Nuevo paso 3.3 para ampliar la cobertura real. |
| 2026-10-20 | 3.2 | Tras el cierre se corrigió un fallo del reprocesado que solo aparece con volumen real (decisión 247) | El primer barrido completo del worker (1 751 anuncios) desbordó el tope de 65 535 parámetros de un INSERT. |
| 2026-10-20 | 3.3 | Partido en cinco commits de trabajo (PR1-PR4b) entregados como una sola PR con `size:exception`, aceptada por el responsable | ~7.5k líneas escritas frente a las ~2.98k previstas. Mismo patrón de subestimación de `sdd-tasks` que en los pasos 1.6 y 1.7; el grueso son tests. |
| 2026-10-20 | 3.3 | El diseño necesitó una re-ejecución correctiva tras el validador de contexto limpio, y aparecieron tres decisiones de producto nuevas (PD10-PD12) que la propuesta no cubría | El validador detectó el índice único parcial sin `operation`, los privilegios por defecto que exponían la tabla mensual a `web_readonly`, una asignación por barrido que ignoraba el techo mensual y migraciones solo hacia delante que contradecían la spec. Detalle en `AI-NOTES.md`. |
| 2026-10-20 | 3.3 | `.env.example` sin actualizar: sigue declarando `OPERATION`, que el worker ya rechaza | Los permisos de la herramienta denegaron la edición. Queda como paso manual del responsable, junto con quitarla de `.env`. |
| 2026-10-23 | 3.4 | El paso se redefine de «desplegar» a «dejar el código listo para desplegar y comprobado en local»; el aprovisionamiento y el despliegue real pasan al nuevo paso 3.5, tras la aprobación del TFM | Decisión del responsable (2026-10-21): el despliegue no ocurre hasta aprobar el TFM. No se creó ninguna cuenta ni se gastó dinero. La arquitectura A (Vercel + Neon + worker aparte) se fijó en la decisión 254. |
| 2026-10-23 | 3.4 | S4 se partió en S4a (roles, privilegios, `jit`, migrador) y S4b (`deploy` de extremo a extremo, semillas, Compose); S5 en S5a (worker en producción) y S5b (arrendamiento y recuperación de jobs) | Cada mitad superaba por sí sola el presupuesto de revisión; el migrador pasó a S4a porque las pruebas de S4a lo necesitan. S5b surgió del hallazgo de que un worker matado con SIGKILL deja su job en `running` para siempre (decisión 258, parte 2); no estaba en el diseño original. |
| 2026-10-23 | 3.4 | Commit correctivo de la regresión de S1 en el e2e (rol `web_limiter_e2e`, decisión 265) | S1 hizo que el limitador cuente en PostgreSQL y falle abierto; el servidor e2e «limitado» tenía la URL vacía (decisión 135) y siete pruebas dejaron de ver el 429. No se ejecutó `pnpm e2e` tras S1; lo detectó el e2e de S3. Desde entonces se ejecuta tras cualquier rebanada que toque `apps/web`. Detalle en `AI-NOTES.md`. |
| 2026-10-23 | 3.4 | Las copias de seguridad tienen su propio `ops/backup/compose.yml` en lugar de un perfil en `docker-compose.yml` (S7) | El volumen del compose principal tiene nombre fijo (`buscahogar_postgres_data`): un `down -v` desde cualquier proyecto lo borraría. El fichero aparte usa proyecto propio y solo `tmpfs`. |
| 2026-10-23 | 3.4 | La imagen de MinIO pasa a ser `cgr.dev/chainguard/minio`, fijada por digest (S7) | `minio/minio` ya no se puede descargar de Docker Hub (acceso denegado). |
| 2026-10-23 | 3.4 | Los tramos de retención de las copias son disjuntos, así que el escenario de la especificación «20 copias diarias → 7 + 4 + 3» no es alcanzable literalmente: 20 días conservan 9 y 120 días, 14 (S7) | Con tramos que se solaparan, la cuenta sería ambigua. Con tramos disjuntos se llega a 7 + 4 + 3 con unos cuatro meses de historia. Documentado en `docs/DEPLOYMENT.md` y en la decisión 260. |
| 2026-10-23 | 3.4 | No hay imagen de `apps/web` (la tarea pedía «imágenes de web y del worker») y `.env.example` no se actualizó | La web va a Vercel (decisión 254), que construye la suya; el servicio `web` de Compose queda sin Dockerfile (pendiente del 3.5). `.env.example` no se puede leer ni editar con las herramientas: las variables nuevas están en `docs/DEPLOYMENT.md` y es tarea del responsable. |
| 2026-10-23 | 3.4 | El e2e visual de Playwright no forma parte de la CI (S8) | Exige una imagen de Docker de varios GB por ejecución; se ejecuta a mano antes de fusionar cambios de interfaz (se ejecutó al cerrar S8: 1117 pasadas, 0 fallos, 1007 omitidas). |
| 2026-10-29 | 3.4b | Paso nuevo, no previsto: despliegue de demostración gratuito (Vercel Hobby, Neon Free, sin worker y con datos de foto fija) antes del 3.5 | El responsable necesita una URL para la defensa del TFM y el 3.5 no empieza hasta que el TFM esté aprobado. La demo no sustituye al 3.5: usa otras cuentas y otros planes y no ingiere datos. Decisión 273. |
| 2026-11-05 | 3.5 | Paso descartado: no habrá puesta en producción (decisión 275) | Idealista no autoriza el uso de imágenes y su API para plataformas cuesta desde 350 €/mes, sin fotos ni dirección. El responsable se queda con la demostración para el TFM. |
