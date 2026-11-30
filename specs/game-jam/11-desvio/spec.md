# SPEC GAME-JAM — DESVÍO (taller del relojero)

> **Estado:** Borrador
> **Tema:** taller del relojero
> **Depende de:** 05-rocas-asteroids-motor, 06-ranking-global-catalogo-juegos-v0.2.0, 11-score-plausibility-caps-v0.2.5
> **Fecha:** 2026-11-30
> **Versión:** a asignar al promover (minor — package.json es la fuente de verdad)
> **Objetivo:** Escribir desde cero el motor de DESVÍO, un puzzle de acción en el que piezas de relojería ruedan por una red de cintas y hay que accionar a tiempo tres desvíos para que cada pieza llegue a su caja, y sumarlo al catálogo como juego nuevo (fila en `games` + portada CSS propia).

## Alcance

**Incluye:**

- `components/games/desvio/desvio-engine.ts`: motor que exporta `createDesvioEngine: EngineFactory`, escrito desde cero (no hay fuente en `references/started-games/`), sobre el arena de 800×600 dibujado solo con líneas, círculos, rectángulos y polígonos (sin assets binarios).
- `components/games/registry.ts`: agrega `desvio: { load: () => import("./desvio/desvio-engine").then((m) => m.createDesvioEngine), maxPlausibleScore: 300_000, skins: ["clasico", "neon", "retro"] }` — **techo de cordura** (ver Modelo de datos). `music`: una pista ya existente de `music-tracks.ts`, a elegir al implementar. Sin `touchControls` (el toque ya es puntero; `@mobile-porter` lo confirma).
- Sonidos propios dentro del motor con `defineSounds` + `beep` (`audio.ts` no se modifica): `switch` (clic del desvío), `ok`, `combo` (sube el multiplicador), `wrong`, `levelup`, `gameover`.
- Skins `clasico` (default), `neon` y `retro` dentro del motor, según `components/games/README.md` § Skins (patrón de CAÍDA).
- `db/seeds/shared/games.sql`: una tupla más en el upsert del catálogo con la fila `desvio` (spec 18). Se aplica solo en dev con el MCP; prod la recibe en `npm run db:release`.
- `app/globals.css`: bloque `.cover-desvio` en la sección "Cover art generators".
- `package.json` y `CHANGELOG.md`: bump minor + entrada que enlaza este spec.

**Fuera de alcance (para futuros specs):**

- Más desvíos, redes alternativas por nivel, cruces de cinta o piezas especiales (bomba, comodín).
- Música nueva y audio con archivos.
- `touchControls` (d-pad/botones): no aplican a un juego de puntero.
- Cambios a `game-player-shell.tsx`, `game-engine.ts`, `audio.ts` o `app/actions/scores.ts`.
- `devicePixelRatio`.

## Modelo de datos

Sin tablas nuevas: reusa `scores`/`games` (specs 04/06). Sí hay una **fila nueva** en `games` (caso C).

### Reglas del juego

- **Red de cintas (fija, árbol binario).** Una tolva en `(400, 50)` suelta piezas que bajan por una cinta recta hasta el desvío `S1` en `(400, 170)`. `S1` envía a la izquierda hacia `S2` en `(220, 330)` o a la derecha hacia `S3` en `(580, 330)`. `S2` envía a las cajas 0 `(110, 520)` o 1 `(330, 520)`; `S3` a las cajas 2 `(470, 520)` o 3 `(690, 520)`. Recorrido total ≈ 580 px.
- **Piezas (4 tipos):** engranaje (círculo dentado, `--cyan`), resorte (zigzag, `--magenta`), tornillo (hexágono, `--yellow`), rubí (rombo, `--green`). Cada caja muestra el icono y color de **un** tipo. La asignación tipo→caja se baraja al iniciar/reiniciar la partida y no cambia hasta el fin (nunca con piezas en vuelo).
- **Desvíos:** cada uno tiene estado `izq`/`der` (inicial `izq`), dibujado como una aguja que apunta a la rama activa. Una pieza que **llega al nodo** (su centro alcanza el punto del desvío) toma la rama del estado vigente en ese instante; cambiar el estado después no afecta a una pieza que ya lo pasó.
- **Entrega:** cuando la pieza llega al centro de una caja, si el tipo coincide es **acierto**; si no, es **error**. Toda pieza termina en una caja (no hay piezas "perdidas").
- **Error:** `−1` vida, suena `wrong`, la racha vuelve a 0, sin puntos. Con `lives === 0` → `gameover`. Vidas iniciales: 3.
- **Spawner (acumulador de `dt`, sin `setTimeout`):** tipo al azar uniforme (`Math.random`, RNG solo en el motor). Intervalo `I(L) = max(0,75, 1,9 − 0,13·(L−1))` s; velocidad `V(L) = min(336, 120 + 24·(L−1))` px/s, con `L` el nivel. Ambos topan en L≥10. Una pieza nueva nunca sale antes de `I(L)` tras la anterior, así que dos piezas consecutivas siempre llegan a un mismo desvío con ≥ 0,75 s de diferencia: **toda secuencia es resoluble** (hay tiempo de cambiar un desvío entre ellas).
- **Nivel:** `level = 1 + floor(aciertos / 10)`. Subir de nivel suena `levelup`; no da puntos.
- **Fin:** solo por vidas (no hay victoria). Al `gameover` se congela todo (spec 14).

### Tabla de puntos (todos enteros)

| Evento | Puntos |
| ------ | ------ |
| Acierto con multiplicador `m` | `+10 × m` |
| Error | 0 (y racha = 0) |

Multiplicador `m = 1 + min(4, floor(racha_antes / 5))`, donde `racha_antes` es la cantidad de aciertos consecutivos previos al actual: ×1 (0–4), ×2 (5–9), ×3 (10–14), ×4 (15–19), ×5 (≥20). No hay otras fuentes de puntos.

### `maxPlausibleScore` — techo de cordura: **300.000**

- Máximo por pieza: 10 × 5 = 50.
- Ritmo máximo sostenido: `1 / 0,75 s = 1,33 piezas/s` → `1,33 × 50 ≈ 66,7 pts/s ≈ 240.000/h` sin un solo error (el techo de ×5 se alcanza tras 20 aciertos, así que la rampa inicial rinde menos).
- 300.000 equivale a ≈ 75 min de juego perfecto continuo: inalcanzable en la práctica (las vidas se pierden mucho antes). Realista: 300–3.000 puntos.
- No hay máximo exacto (sesión sin fin); si algún día se agregan bonos, recalcular el techo (spec 11).

### Mapeo a `EngineState`

| Campo | Valor |
| ----- | ----- |
| `score` | puntos acumulados |
| `lives` | 3 → 0 |
| `level` | nivel actual (≥ 1, sin tope) |
| `badge` | `{ label: "RACHA", value: "<racha> ×<m>" }`. Cambia por entrega, no por frame |
| `phase` | `playing` / `paused` / `gameover` (derivada de `lives === 0`) |

### Controles

| Entrada | Acción |
| ------- | ------ |
| Clic / tap cerca de un desvío (radio de captura 90 px al punto del nodo, gana el más cercano) | Alterna ese desvío |
| `Digit1` / `KeyA` | Alterna `S1` (el de arriba) |
| `Digit2` / `KeyS` | Alterna `S2` (izquierdo) |
| `Digit3` / `KeyD` | Alterna `S3` (derecho) |

`preventDefault()` en las teclas usadas; el auto-repeat (`e.repeat`) se ignora. Un `pointerdown` = un cambio. El clic se convierte a coordenadas 800×600 con `getBoundingClientRect`.

### Fila nueva de `games`

| Columna | Valor |
| ------- | ----- |
| `id` | `desvio` |
| `title` | `DESVÍO` |
| `short` | `Desvía cada pieza a su caja antes de que se mezclen.` |
| `long` | `En el taller del relojero, engranajes, resortes, tornillos y rubíes ruedan por las cintas sin parar. Acciona los desvíos justo a tiempo para que cada pieza caiga en su caja. Un error y se te estropea el reloj.` |
| `cat` | `PUZZLE` |
| `cover` | `cover-desvio` |
| `color` | `yellow` |
| `sort_order` | siguiente libre al implementar (`select max(sort_order) + 1 from games`) |

**Portada `.cover-desvio`:** fondo `#0a0a18`; `::after` con un tronco vertical y dos ramas en Y dibujados con `linear-gradient` finos `var(--yellow)` (líneas de 3 px, ramas rotadas), tres puntos `var(--cyan)`, `var(--magenta)` y `var(--green)` al final de cada rama (radial-gradients de 10 px) y `filter: drop-shadow(0 0 6px rgba(255,214,0,0.6))`, mismo patrón que `.cover-snake`.

```mermaid
flowchart LR
  games[("games")] --> libGames["lib/games.ts"]
  libGames --> jugarPage["/juegos/:id/jugar"]
  jugarPage --> registry["components/games/registry.ts"]
  registry --> engine["components/games/desvio/desvio-engine.ts"]
  engine -->|"onState()"| shell["game-player-shell.tsx"]
  shell -->|"saveScore(gameId, score)"| scoresAction["app/actions/scores.ts"]
  scoresAction --> scores[("scores")]
```

```mermaid
flowchart TD
  H["Tolva (400,50)"] --> S1{"S1 (400,170)"}
  S1 -->|izq| S2{"S2 (220,330)"}
  S1 -->|der| S3{"S3 (580,330)"}
  S2 -->|izq| B0["Caja 0"]
  S2 -->|der| B1["Caja 1"]
  S3 -->|izq| B2["Caja 2"]
  S3 -->|der| B3["Caja 3"]
```

```mermaid
erDiagram
  games {
    text id PK
    text title
    text short
    text long
    text cat
    text cover
    text color
    int sort_order
  }
  scores }o--|| games : game_id
```

## Plan de implementación

1. Agregar la tupla `desvio` a `db/seeds/shared/games.sql`. Aplicar el seed en dev con el MCP y verificar con `node scripts/build-prod-release.mjs --stdout`. Test manual: `select * from games where id = 'desvio'` devuelve la fila.
2. Bloque `.cover-desvio` en `app/globals.css`. Test manual: `/games` muestra la portada nueva.
3. Esqueleto del motor en `components/games/desvio/desvio-engine.ts`: factory, los 6 métodos del `EngineHandle`, loop RAF con `dt`, `reportState()`. Test manual: `npm run lint`.
4. Red y render: nodos, segmentos, cajas, agujas y fondo cacheado (spec 14). Test manual: se ve el árbol con 3 desvíos y 4 cajas con iconos.
5. Piezas: spawner por acumulador de `dt`, avance por segmento a `V(L)`, decisión de rama al llegar al nodo. Test manual: con todos los desvíos en `izq`, todas llegan a la caja 0.
6. Entrada: clic por desvío más cercano y teclas `Digit1–3`/`KeyA/S/D`. Test manual: cambiar un desvío a mitad de camino solo afecta a las piezas que aún no lo pasaron.
7. Entrega y puntaje: acierto/error, racha y multiplicador, vidas, nivel, `badge`, game over. Test manual: 5 aciertos seguidos y el 6º suma 20.
8. Sonidos (`defineSounds`) y skins `clasico`/`neon`/`retro`. Test manual: con mute no hay nodos de audio.
9. Entrada en `registry.ts` (`maxPlausibleScore: 300_000`). Test manual: `/juegos/desvio/jugar` carga el motor real.
10. `package.json` + `CHANGELOG.md`. Test manual: el Footer muestra la versión nueva.
11. Verificación end-to-end: partida completa con sesión, una fila nueva en `scores`, reflejada en `/juegos/desvio`, `/games` y `/salon-de-la-fama`.

## Criterios de aceptación

- [ ] El motor exporta `createDesvioEngine` cumpliendo `EngineFactory`.
- [ ] `registry.ts` carga el motor con `import()` dinámico y declara `maxPlausibleScore: 300000`.
- [ ] Hay 3 desvíos y 4 cajas; la asignación tipo→caja cambia entre partidas y no durante una.
- [ ] Una pieza toma la rama que el desvío tenía cuando su centro llegó al nodo; cambiarlo después no la afecta.
- [ ] Clic/tap alterna el desvío más cercano dentro de 90 px; las teclas `Digit1–3` y `KeyA/S/D` alternan `S1/S2/S3`; `e.repeat` se ignora.
- [ ] Un acierto suma `10 × m` con `m` según la racha (×1…×5); un error resta 1 vida, pone la racha en 0 y no suma.
- [ ] Dos piezas consecutivas nunca salen con menos de 0,75 s de diferencia; `I(L)` y `V(L)` topan en L≥10.
- [ ] `level` sube cada 10 aciertos; `score` siempre es entero y ninguna partida posible supera 300.000.
- [ ] El tercer error (`lives === 0`) dispara `phase: "gameover"`.
- [ ] El HUD refleja `score`/`lives`/`level` reales; `badge` "RACHA" muestra `<racha> ×<m>`.
- [ ] El canvas no dibuja HUD ni overlay de pausa/game over.
- [ ] PAUSA congela la simulación real (RAF cancelado); REANUDAR no produce salto (todo avanza con `dt`).
- [ ] FIN fuerza game over con el score actual.
- [ ] Con sesión, una partida terminada crea exactamente una fila en `scores`; sin sesión, el modal ofrece `/auth`.
- [ ] "JUGAR DE NUEVO" reinicia (score 0, 3 vidas, nivel 1, desvíos en `izq`, cajas rebarajadas) sin remontar el componente; "VOLVER AL VAULT" navega a `/juegos/desvio`.
- [ ] Salir de la página cancela el RAF y saca los listeners; el chunk solo se descarga al jugar este juego.
- [ ] Se puede jugar con teclado y con toque en un viewport móvil.
- [ ] Skins `clasico`/`neon`/`retro` cambian solo lo visual.
- [ ] Cumple las reglas de "Rendimiento" del README (freeze tras game over, fondo cacheado, `draw` sin allocaciones).
- [ ] La fila de `games` existe en dev con RLS de solo lectura y `get_advisors` no reporta hallazgos nuevos.
- [ ] `npm run lint` y `npm run build` sin errores.
- [ ] El motor no lee `localStorage` ni toca el DOM fuera del canvas.

## Decisiones

- **Sí:** red fija de 3 desvíos y 4 cajas (árbol binario) — _decidido por game-jam — revisar_. Cabe en 800×600, no necesita diseño de niveles y mantiene el motor chico; la dificultad viene del ritmo, no de la topología.
- **Sí:** el desvío se evalúa cuando la pieza **llega al nodo** — _decidido por game-jam — revisar_. Es la regla que el jugador espera visualmente y hace el juego determinista y testeable.
- **Sí:** intervalo mínimo de 0,75 s entre piezas — _decidido por game-jam — revisar_. Garantiza que siempre hay tiempo de reconfigurar un desvío entre dos piezas (nunca hay secuencias imposibles) y fija el ritmo máximo que sostiene el cap.
- **Sí:** techo de cordura de 300.000 y sin victoria — _decidido por game-jam — revisar_. La sesión es sin fin; el multiplicador topado en ×5 evita que el cap dependa de bonos exponenciales.
- **Sí:** clic al desvío más cercano en 90 px — _decidido por game-jam — revisar_. Con el canvas escalado en un celular (~0,45), el blanco real es ≥ 80 px de dedo.
- **Sí:** sin `touchControls`: el puntero táctil es la entrada nativa.
- **Sí:** tiempos con acumulador de `dt`, sin `setTimeout`, para que pausa y reanudar sean exactos.
- **Sí:** bump minor: es un juego nuevo visible en el catálogo (caso C).
- **Superposición con juegos existentes:** ninguna mecánica de `juegos-implementados.md` es de enrutar objetos móviles. Con la bitácora: **CAÑERÍA** (Pipe Mania) también va de conducir algo por una red, pero allí se colocan piezas en una grilla y el flujo es una sola línea; acá la red es fija y se conmutan desvíos sobre múltiples piezas simultáneas. **HACKEO** (rotar casillas para unir un circuito) es estático por turnos. Si se implementa este, conviene re-evaluar CAÑERÍA con `@game-planner`.
- **No:** tocar `game-player-shell.tsx`, `game-engine.ts`, `audio.ts` ni `scores.ts`.

## Riesgos

| Riesgo | Mitigación |
| ------ | ---------- |
| Reconocer 4 tipos solo por color falla con daltonismo | Cada tipo tiene forma distinta además del color (círculo dentado, zigzag, hexágono, rombo) |
| Hit-test descalibrado cuando el shell escala el canvas por CSS | Convertir con `getBoundingClientRect` a 800×600 |
| Ritmo máximo injusto en 120 Hz si el movimiento depende de FPS | Todo avance en px/s con `dt`; el spawner usa acumulador de `dt` |
| Un desvío cambiado en el mismo frame en que la pieza llega al nodo es ambiguo | Orden fijo por frame: primero entrada del jugador, después avance de piezas |
| El cap puede inflarse si luego se agregan bonos | Cualquier cambio de puntos exige recalcular `maxPlausibleScore` (spec 11) |
| Fila de `games` escrita sin consultar la base en vivo (el MCP de Supabase no estaba disponible; se usó `db/seeds/shared/games.sql` y `sql/004_...`) | Antes de implementar, confirmar que `desvio` no exista y qué `sort_order` toca |

## Lo que **no** está en este spec

- Más desvíos, redes por nivel o piezas especiales.
- Música y audio con archivos nuevos.
- Controles táctiles tipo d-pad.
- Cambios a la plataforma genérica.

Cada uno, si se implementa, va en su propio spec.
