# SGX Story Visualizer - SGX.Story

## Qué hace esta app

SGX Story Visualizer (God Mode, Omega V2) es un visualizador de video en vivo con un motor de efectos GLSL: toma una fuente de captura y la procesa en tiempo real con un ubershader de un solo paso.

Sus funciones principales, según su código:

- Captura de video (botón INITIALIZE CAPTURE) que alimenta una textura de canvas 2D hacia la escena WebGL (Three.js), donde un ubershader GLSL aplica el efecto activo y el grade general (exposición, gamma, viñeta, grano y CRT ya viven dentro de ese shader como controles del usuario).
- 20 modos de efecto seleccionables: Spider Verse, Data, Fluid, Sobel, Kinetic, CRT, Chroma, Depth, ASCII, Thermal, Kaleido, Halftone, Edge, VHS, Luma, Matrix, Vapor Wave, Psycho y Dark, entre otros.
- Panel lateral de control con decenas de parámetros en vivo agrupados por familias (geometría, glow, grading, degradación, corrupción de señal, emisión de nodos y tinte, entre otras): cada control alimenta un uniforme del shader, incluidos el color de emisión y el color de tinte.
- Botón MUTATE para aleatorizar la señal y grabación de la salida en video WebM con MediaRecorder (los archivos se descargan con el nombre SGX_OMEGA_V2 y su marca de tiempo).

## Conversión SGX (qué se le hizo)

Conversión aplicada el 9 de diciembre de 2026, commit `f5c37e5b`.

- **CSS oficial del MCP incluido:** bloque con el CSS exacto del SGX Design System (tokens `:root` y componentes `.sgx-*`) en el head, antes del CSS propio de la app, con la importación oficial de fuentes. Sin bloques `@theme` de Tailwind v4.
- **CSS propio migrado a tokens (mismos selectores, valores SGX, conteos exactos del barrido):** el cian `#00FFFF` pasó a `#00DDFF` (5 apariciones) y `#00ffff` a `#00ddff` (2) en su variable de cian, clases del header y el campo de color; los rgba de cian pasaron de `rgba(0,255,255,` a `rgba(0,221,255,` (2: borde del panel y rejilla del canvas); su rojo `#FF0055` pasó a `#FFBB00` (5) con su rgba derivado, en su variable de alerta, el botón MUTATE y el grupo Signal Corruption, y el texto de MUTATE pasó de blanco a `#050505` (nunca blanco sobre amarillo); el fondo del header y el pie del panel pasaron de `#020408` a `#05080F` (navy oficial) y su variable de fondo de `#010409` a `#05080F`; su panel propio pasó de `rgba(10,14,20,0.90)` a `rgba(26,26,26,0.90)`; los grupos de control pasaron a fondo `rgba(5,8,15,0.8)`, radio 0 y corte de 45 grados de 8px; los botones de efecto pasaron a fondo `rgba(26,26,26,0.8)` y texto `var(--SGX_Grey)`; las etiquetas pasaron de `#94a3b8` a `#A3A3A3`, los valores a Share Tech Mono (`var(--font-mono)`) y el cuerpo a Chakra Petch (`var(--font-hud)`). La app ya traía su propia clase `.sgx-panel` (nombre en colisión con la oficial): se conservó la suya, con los valores migrados.
- **Encabezado HUD del MCP integrado** como primer bloque del panel lateral: índice `01`, LED con el color del pilar Story (#32527B), `SGX.Story // SGX Story Visualizer` y línea de escaneo animada. El título propio ganó `sgx-type-title-sm` y el estado de render `sgx-type-telemetry`.
- **Cambios de render y valores visuales en JavaScript y GLSL (antes -> después):** el color de emisión de nodos (`u_color`) pasó de `#00ffff` a `#00ddff`; el color de tinte (`u_tintColor`, en el mapa de controles y en el input) pasó de `#ff0055` a `#B87000` (cobre oficial); en GLSL, el modo Vapor Wave cambió su color base de un morado `vec3(0.1, 0.0, 0.3)` a navy `vec3(0.02, 0.03, 0.06)` y su color alto a `#FFBB00`; el modo Thermal cambió su frío de `vec3(0.0, 0.0, 0.5)` a `#32527B` (azul oficial) y su rampa alta a `#FDCC0D` (amarillo oficial); el fondo del modo Spider Verse pasó de `vec3(0.02, 0.0, 0.05)` a navy `vec3(0.02, 0.03, 0.06)`.
- **Identidad:** título `SGX.Story // SGX Story Visualizer`, favicon oficial `sgx-gear.svg` y theme-color #050505.
- Sistema: SGX Design System v2026.10 (MCP de Spatialgineers). La lógica de la app no se modificó; los cambios en JavaScript fueron solo valores visuales, listados en el reporte de campaña.

## Qué quedó sin migrar

- El botón de render (INITIALIZE CAPTURE) no se recoloreó: su propio JavaScript intercambia sus clases (`bg-white` por `bg-red-600` y el color de texto) para mostrar el estado de grabación, y cambiar sus clases iniciales rompería ese toggle. Conserva su fondo blanco con hover amarillo, como en el original.
- No hay cadena de post que alinear: esta app no usa EffectComposer; su grade vive dentro de su ubershader como controles del usuario, y no se añadió ningún pase externo.
- A los sliders y botones de efecto no se les añadieron las clases oficiales `sgx-range`/`sgx-btn`: el CSS oficial va en `@layer` y el CSS propio sin capa lo anula donde compite, así que el efecto visible sería nulo. Quedaron con su sistema propio, ya migrado en valores.
- Las utilidades `text-gray-*` de Tailwind quedan como están: son grises neutros cercanos a la escala SGX que el propio sistema remapea en Tailwind v4, y esta app usa el CDN v3.

## Cómo revertir

El estado previo a la conversión está en el commit anterior de este repo; la conversión es un solo commit.
