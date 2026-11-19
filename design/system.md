# Sistema de diseño observado · diapositivas y guías

Inventario canónico, no una propuesta de tema nuevo. Enlazar `deck-base.css` antes del tema de diapositivas; `metro.css` es una hoja independiente para guías A4, no un tema de deck. El color identifica categorías: nombrarlas y no depender del color como única señal. Comprobar contraste en cada combinación, incluidas las superficies alternas.

## Colores de diapositivas

104 asignaciones del contrato (13 fuentes × 8 roles). Los aliases de Deportivo conservan su valor CSS declarado. `--bg` y `--fg` son superficie y texto; `--muted` es texto secundario; `--a1`–`--a3` son acentos semánticos; `--alt-bg` y `--alt-fg` son superficie y texto de portada, separador o pregunta.

### `skills/academic-slides-flow/themes/deck-base.css`

| Token | Valor |
|---|---|
| `--bg` | `#F4F4F7` |
| `--fg` | `#17181C` |
| `--muted` | `#6B6E7A` |
| `--a1` | `#3D6BFF` |
| `--a2` | `#FFD600` |
| `--a3` | `#7395FF` |
| `--alt-bg` | `#131316` |
| `--alt-fg` | `#FFFFFF` |

### `skills/academic-slides-flow/themes/bauhaus.css`

| Token | Valor |
|---|---|
| `--bg` | `#F2EBDD` |
| `--fg` | `#1A1A1A` |
| `--muted` | `#5A554C` |
| `--a1` | `#E63322` |
| `--a2` | `#1D4DB6` |
| `--a3` | `#F5C400` |
| `--alt-bg` | `#1D4DB6` |
| `--alt-fg` | `#F2EBDD` |

### `skills/academic-slides-flow/themes/cuaderno.css`

| Token | Valor |
|---|---|
| `--bg` | `#FDFCF7` |
| `--fg` | `#22313F` |
| `--muted` | `#5E6E7C` |
| `--a1` | `#2C6FBB` |
| `--a2` | `#D1495B` |
| `--a3` | `#2E8B57` |
| `--alt-bg` | `#D9C9A3` |
| `--alt-fg` | `#22313F` |

### `skills/academic-slides-flow/themes/deportivo.css`

| Token | Valor |
|---|---|
| `--bg` | `var(--paper)` |
| `--fg` | `var(--ink)` |
| `--muted` | `#6B6E7A` |
| `--a1` | `var(--blue)` |
| `--a2` | `var(--gold)` |
| `--a3` | `var(--blue-l)` |
| `--alt-bg` | `var(--coal)` |
| `--alt-fg` | `var(--white)` |
| `--ink` | `#17181C` |
| `--coal` | `#131316` |
| `--paper` | `#F4F4F7` |
| `--white` | `#FFFFFF` |
| `--yellow` | `#FFD600` |
| `--gold` | `#D9A800` |
| `--blue` | `#3D6BFF` |
| `--blue-l` | `#7395FF` |
| `--dot-fg` | `var(--coal)` |

### `skills/academic-slides-flow/themes/editorial.css`

| Token | Valor |
|---|---|
| `--bg` | `#F7F3EC` |
| `--fg` | `#141414` |
| `--muted` | `#6E665B` |
| `--a1` | `#C8102E` |
| `--a2` | `#141414` |
| `--a3` | `#8C7B62` |
| `--alt-bg` | `#141414` |
| `--alt-fg` | `#F7F3EC` |

### `skills/academic-slides-flow/themes/metro-deck.css`

| Token | Valor |
|---|---|
| `--bg` | `#F3EFE6` |
| `--fg` | `#1B1B1F` |
| `--muted` | `#6A665E` |
| `--a1` | `#E4572E` |
| `--a2` | `#1F9E8F` |
| `--a3` | `#6C4FD1` |
| `--alt-bg` | `#1B1B1F` |
| `--alt-fg` | `#F3EFE6` |

Tres acentos del deck. El cuarto color, `#E9A21B`, es un literal de la franja inferior y del kicker alterno, no un token `--a4`.

### `skills/academic-slides-flow/themes/pizarra.css`

| Token | Valor |
|---|---|
| `--bg` | `#21402F` |
| `--fg` | `#EEEBE0` |
| `--muted` | `#B9C2B4` |
| `--a1` | `#F6D86B` |
| `--a2` | `#F49A9A` |
| `--a3` | `#94CCEB` |
| `--alt-bg` | `#172E22` |
| `--alt-fg` | `#EEEBE0` |

### `skills/academic-slides-flow/themes/pop.css`

| Token | Valor |
|---|---|
| `--bg` | `#FFE14D` |
| `--fg` | `#111111` |
| `--muted` | `#3A3A3A` |
| `--a1` | `#FF3B30` |
| `--a2` | `#0057FF` |
| `--a3` | `#111111` |
| `--alt-bg` | `#FF3B30` |
| `--alt-fg` | `#FFFFFF` |

### `skills/academic-slides-flow/themes/retro.css`

| Token | Valor |
|---|---|
| `--bg` | `#C0C0C0` |
| `--fg` | `#000000` |
| `--muted` | `#222222` |
| `--a1` | `#000080` |
| `--a2` | `#800000` |
| `--a3` | `#006400` |
| `--alt-bg` | `#0000AA` |
| `--alt-fg` | `#FFFFFF` |

### `skills/academic-slides-flow/themes/terminal.css`

| Token | Valor |
|---|---|
| `--bg` | `#0B0F0C` |
| `--fg` | `#D7FFD9` |
| `--muted` | `#6FA77A` |
| `--a1` | `#39FF88` |
| `--a2` | `#FF4FD8` |
| `--a3` | `#5CC8FF` |
| `--alt-bg` | `#39FF88` |
| `--alt-fg` | `#0B0F0C` |

### `skills/academic-slides-flow/themes/plano-lavanda.css`

| Token | Valor |
|---|---|
| `--bg` | `#F3F0FA` |
| `--fg` | `#4E4670` |
| `--muted` | `#6A6388` |
| `--a1` | `#6E4BB8` |
| `--a2` | `#B84A33` |
| `--a3` | `#237365` |
| `--alt-bg` | `#6E4BB8` |
| `--alt-fg` | `#FFFFFF` |
| `--panel` | `#FCFBFF` |
| `--edge` | `#DCD5EE` |

### `skills/academic-slides-flow/themes/plano-durazno.css`

| Token | Valor |
|---|---|
| `--bg` | `#FBF0EA` |
| `--fg` | `#6A4A44` |
| `--muted` | `#80635B` |
| `--a1` | `#B23F56` |
| `--a2` | `#3767A3` |
| `--a3` | `#437835` |
| `--alt-bg` | `#B23F56` |
| `--alt-fg` | `#FFFFFF` |
| `--panel` | `#FFF9F5` |
| `--edge` | `#EED8CC` |

### `skills/academic-slides-flow/themes/plano-menta.css`

| Token | Valor |
|---|---|
| `--bg` | `#ECF6F3` |
| `--fg` | `#365E58` |
| `--muted` | `#557570` |
| `--a1` | `#1A7566` |
| `--a2` | `#B04A34` |
| `--a3` | `#5256B5` |
| `--alt-bg` | `#1A7566` |
| `--alt-fg` | `#FFFFFF` |
| `--panel` | `#FAFEFD` |
| `--edge` | `#CBE3DC` |

Los tres Plano usan tinta suave, riel lateral y marco con marcas de corte, sin cuadrícula. `--panel` aporta la base de mezcla del riel; `--edge` está declarado, pero no controla el marco (lo controla `--line`).

## Metro · guía A4

Fuente: `skills/academic-slides-flow/themes/metro.css`. La página de 210 × 297 mm usa franja superior, cabecera y pie con regla. Las líneas A–D del original significan reglas, hogar, frontera y exterior; renombrar según el contenido sin añadir otro acento sin categoría.

| Token | Valor | Uso |
|---|---|---|
| `--paper` | `#F3EFE6` | Papel |
| `--paper-2` | `#E9E3D6` | Papel secundario |
| `--ink` | `#1B1B1F` | Texto |
| `--muted` | `#6A665E` | Texto secundario |
| `--rule` | `#CFC7B6` | Regla del pie |
| `--a` | `#E4572E` | Línea A |
| `--b` | `#1F9E8F` | Línea B |
| `--c` | `#6C4FD1` | Línea C |
| `--d` | `#E9A21B` | Línea D |
| `--head` | `"Space Grotesk", sans-serif` | Cabecera |
| `--text` | `"IBM Plex Sans", sans-serif` | Texto |
| `--mono` | `"IBM Plex Mono", monospace` | Kicker y pie |

## Tipografía del deck

La vista usa Georgia/serif, system-ui/sans-serif y ui-monospace/monospace; aproxima las familias locales sin reproducir sus métricas. En las tablas siguientes, las rutas abreviadas se resuelven bajo `skills/academic-slides-flow/themes/`.

| Token | Valor | Fuente |
|---|---|---|
| `--display` | `Georgia, serif` | `deck-base.css` |
| `--body` | `system-ui, sans-serif` | `deck-base.css` |
| `--mono` | `ui-monospace, monospace` | `deck-base.css` |
| `--display` | `"Space Grotesk", sans-serif` | `bauhaus.css`, `metro-deck.css` |
| `--body` | `"Space Grotesk", sans-serif` | `bauhaus.css` |
| `--mono` | `"Space Grotesk", sans-serif` | `bauhaus.css` |
| `--display` | `"Caladea", Georgia, serif` | `cuaderno.css` |
| `--body` | `"Caladea", Georgia, serif` | `cuaderno.css`, `pizarra.css` |
| `--mono` | `"Caladea", Georgia, serif` | `cuaderno.css`, `pizarra.css` |
| `--display` | `"Graduate", Georgia, serif` | `deportivo.css` |
| `--text` | `"Barlow", system-ui, sans-serif` | `deportivo.css` |
| `--body` | `var(--text)` | `deportivo.css` |
| `--mono` | `var(--text)` | `deportivo.css` |
| `--display` | `"C059", Georgia, serif` | `editorial.css`, `pizarra.css` |
| `--body` | `"Inter", system-ui, sans-serif` | `editorial.css` |
| `--mono` | `"Inter", system-ui, sans-serif` | `editorial.css` |
| `--body` | `"IBM Plex Sans", sans-serif` | `metro-deck.css` |
| `--mono` | `"IBM Plex Mono", monospace` | `metro-deck.css` |
| `--display` | `"Nimbus Sans Narrow", "Arial Narrow", sans-serif` | `plano-lavanda.css`, `plano-durazno.css`, `plano-menta.css` |
| `--body` | `"Noto Sans Mono", monospace` | `plano-lavanda.css`, `plano-durazno.css`, `plano-menta.css` |
| `--mono` | `"Noto Sans Mono", monospace` | `plano-lavanda.css`, `plano-durazno.css`, `plano-menta.css` |
| `--display` | `"Barlow", sans-serif` | `pop.css` |
| `--body` | `"Barlow", sans-serif` | `pop.css` |
| `--mono` | `"Barlow", sans-serif` | `pop.css` |
| `--display` | `"Iosevka Term", monospace` | `retro.css` |
| `--body` | `"DejaVu Sans", sans-serif` | `retro.css` |
| `--mono` | `"Iosevka Term", monospace` | `retro.css` |
| `--display` | `"Fira Code", monospace` | `terminal.css` |
| `--body` | `"Fira Code", monospace` | `terminal.css` |
| `--mono` | `"Fira Code", monospace` | `terminal.css` |
| `--dw` | `700` | `deck-base.css`, `bauhaus.css`, `cuaderno.css`, `editorial.css`, `metro-deck.css`, `pizarra.css`, `plano-lavanda.css`, `plano-durazno.css`, `plano-menta.css`, `retro.css`, `terminal.css` |
| `--dw` | `400` | `deportivo.css` |
| `--dw` | `800` | `pop.css` |
| `--tt` | `none` | `deck-base.css` |
| `--tt` | `uppercase` | `bauhaus.css`, `deportivo.css`, `plano-lavanda.css`, `plano-durazno.css`, `plano-menta.css`, `pop.css` |
| `--ls` | `0` | `deck-base.css`, `deportivo.css` |
| `--ls` | `-0.02em` | `bauhaus.css`, `metro-deck.css` |
| `--ls` | `-0.01em` | `editorial.css` |
| `--ls` | `.01em` | `plano-lavanda.css`, `plano-durazno.css`, `plano-menta.css` |

## Ajustes contextuales de color

Rutas relativas a `skills/academic-slides-flow/themes/`. Las variantes alternas no son paletas nuevas.

| Token | Valor | Fuente y ámbito |
|---|---|---|
| `--surface` | `var(--bg)` | `plano-lavanda.css`, `plano-durazno.css`, `plano-menta.css` · raíz |
| `--rail` | `color-mix(in srgb, var(--a1) 10%, var(--panel))` | mismos tres `plano-*.css` · raíz |
| `--mark` | `var(--a1)` | mismos tres `plano-*.css` · raíz |
| `--line` | `color-mix(in srgb, var(--fg) 30%, transparent)` | mismos tres `plano-*.css` · raíz |
| `--surface` | `var(--alt-bg)` | mismos tres `plano-*.css` · `.slide.alt` |
| `--rail` | `color-mix(in srgb, var(--alt-fg) 14%, var(--alt-bg))` | mismos tres `plano-*.css` · `.slide.alt` |
| `--mark` | `var(--alt-fg)` | mismos tres `plano-*.css` · `.slide.alt` |
| `--line` | `color-mix(in srgb, var(--alt-fg) 45%, transparent)` | mismos tres `plano-*.css` · `.slide.alt` |
| `--a1` | `var(--alt-fg)` | mismos tres `plano-*.css` · `.slide.alt` |
| `--muted` | `var(--alt-fg)` | mismos tres `plano-*.css` · `.slide.alt` |
| `--a1` | `var(--yellow)` | `deportivo.css` · `.dark`, `.alt`, `.blue` |
| `--a2` | `var(--blue-l)` | `deportivo.css` · `.dark`, `.alt` |
| `--a3` | `var(--white)` | `deportivo.css` · `.dark`, `.alt` |
| `--a2` | `var(--white)` | `deportivo.css` · `.blue` |
| `--a3` | `var(--coal)` | `deportivo.css` · `.blue` |
| `--a1` | `#FFFF55` | `retro.css` · `.alt` |
| `--a2` | `#55FFFF` | `retro.css` · `.alt` |
| `--a3` | `#FFFFFF` | `retro.css` · `.alt` |
| `--muted` | `#C0C0FF` | `retro.css` · `.alt` |
| `--a1` | `#0B0F0C` | `terminal.css` · `.alt` |
| `--muted` | `#0B0F0C` | `terminal.css` · `.alt` |

## Escalas, espaciado, radios y sombras

Selección de medidas observadas, no una escala exhaustiva de todo el CSS.

| Grupo | Valores y uso | Fuente |
|---|---|---|
| Tipo · deck | Títulos 86 / 104 / 128 px; entradilla 40 px; cuerpo 32 px; kicker 26 px; pie 22 px | `skills/academic-slides-flow/themes/deck-base.css` |
| Tipo · guía | Cabecera 20 pt; cuerpo 10.5 pt; kicker 7.5 pt; pie 7 pt | `skills/academic-slides-flow/themes/metro.css` |
| Espaciado · deck | Padding 96 / 140 / 150 px, gap 44 px, pie a 46 px del borde inferior; lienzo 1920 × 1080 px | `skills/academic-slides-flow/themes/deck-base.css` |
| Espaciado · guía | Padding 16 / 15 / 18 mm; cabecera con gap 4 mm y margen inferior 5 mm; pie a 7 mm; franja superior 2.2 mm | `skills/academic-slides-flow/themes/metro.css` |
| Radio | Notas 18 px | `skills/academic-slides-flow/themes/deck-base.css` |
| Radio | Franja Metro deck 6 px | `skills/academic-slides-flow/themes/metro-deck.css` |
| Radio | Círculo numerado de 170 px, radio 50% | `skills/academic-slides-flow/components/flow-steps.html` |
| Sombra | Marco `inset 0 0 0 30px #6B4A2E, inset 0 0 0 36px #4E351F` | `skills/academic-slides-flow/themes/pizarra.css` |
| Sombra | Título `16px 16px 0 #111` | `skills/academic-slides-flow/themes/pop.css` |

## Componentes y reglas

- `skills/academic-slides-flow/components/metro-index.html`: una línea por categoría; cada estación enlaza con el identificador de una ficha.
- `skills/academic-slides-flow/components/deck-case-map.html`: tres nodos y dos relaciones explícitas; el préstamo vincula lector y ejemplar. No confundir obra con copia.
- `skills/academic-slides-flow/components/flow-steps.html`: secuencia numerada con transiciones; no sustituye un mapa de relaciones.
- `skills/academic-slides-flow/components/figure-full.html`: figura principal y pie; identificar ilustraciones y fuentes.
- `skills/academic-slides-flow/components/bar-rows.html`: porcentajes con categoría y unidad; no inventar mediciones.
