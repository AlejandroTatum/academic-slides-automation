---
name: academic-slides-flow
description: "Trigger: diapositivas, slides, deck, exposición, guía de estudio, study guide. Build university decks and study guides from proven themes."
license: Apache-2.0
metadata:
  author: "gentleman-programming"
  version: "1.0"
---

## Activation Contract

Use when creating or revising a university presentation deck or study guide. Do not use for reports, exercises, or figures alone (`academic-report-flow`, `academic-visual-builder`).

The user chooses the mode: `deck` (spoken, 1920×1080) or `guide` (read alone, A4 portrait 210×297 mm). Never infer it. Fixed formats: every guide, including the speaker guide, is A4 portrait; every deck is delivered as an animated `.html` plus a static `.pdf`.

## Hard Rules

- Two human gates only: approved outline, then visual review of the PDF. Silence is not approval.
- Deck themes: proven `deportivo`, `terminal`; `metro-deck` (proven metro look, new on decks); experimental `pizarra`, `editorial`, `bauhaus`, `cuaderno`, `pop`, `retro`, `plano-lavanda`, `plano-durazno`, `plano-menta`. Guide themes: proven `metro`; experimental `editorial-a4`, `plano-lavanda-a4`, `cuaderno-a4`, `terminal-a4`, `bauhaus-a4` (independent of the deck themes). Propose one with a reason; say when it is experimental. Any other theme is an explicit experiment, never a silent invention.
- Body text is ≥ 10.5 pt on guides and ≥ 28 px on decks. Every accent maps to a category the reader can name.
- Decks are visual. On content slides, make the title a specific source-grounded point, support it with relevant evidence or an example, and choose a visual and composition for what they explain. Covers, section pauses and conclusions have different jobs; see `references/writing.md`. Default: ≤ 3 items and ≤ 30 words per slide, as guiding text (title, one `.lead` line, a short `.desc` per item); the full speech goes in `.notes`. It is a default, not a limit: when the user or the content needs more, mark the slide `data-dense` or run the checker with `--max-items` / `--max-words` (`references/writing.md`).
- Plan component diversity across the deck, not just within a slide: choose different explanatory structures for different content jobs instead of defaulting to the same diagram or card grid. Changing colors, icons or labels is not structural variety. At outline review, summarize the component mix and explain deliberate repeated structures; at visual review, inspect the sequence for repetitive compositions. Keep useful repetition for comparable material and preserve one coherent theme. See `references/writing.md`.
- Mark terms absent from the user's source list as `TIP`. Correct inaccurate source definitions before styling them, and list each correction.
- Fonts are local files. Never use `fonts.googleapis.com`. Run `tools/render.sh` and `tools/check_deck.py` before showing work.
- Do not overwrite an existing deck or guide unless the user explicitly asks.
- Load a matching file in `references/profiles/` when one exists. Profile rules win.
- Artifact language follows the course repo. UNL courses are Spanish.

## Deck Composition

- Distributions (class on `.slide`, `themes/deck-base.css`): default `top` keeps the header (kicker, title, lead) at the same position on every slide and centers the content below; `split` puts the header in a left column (38 %) and ONE content element right (wrap several in a `<div>`); `split rev` mirrors it; `center` is for a question, a number or a formula. `.slide.alt` (cover, section, question) stays centered. Each component's header comment names the distributions it supports; avoid more than two consecutive slides with the same one.
- Charts: `chart-bars` (3–7 categories, one `.hi` bar, value labels, the scale named in `.unit`; `split` with 3–5 bars) and `chart-line` (1–2 series, a dashed reference line, one annotated point; `top` only). HTML/SVG and tokens, no library; they animate on screen and print as the final chart.
- Other structures: `cycle-grid` (a four-step loop that repeats), `nested-rings` (concepts that contain each other), `quiz-choice` (the audience answers A–D; `?print` hides the answer, so the key goes in `.notes`).
- Characters: the original cast of `references/characters.md` (Pingo, Salchi, Capi, Lechu) via `components/mascot.html`, with `components/mascot-sprite.html` pasted once after `<body>`. A character signals (points at the key element, warns, asks, defines, closes): at most one per slide, about 1 slide in 4–5, one size per deck. Never copy or imitate existing characters (Snoopy, Peanuts, Tux…); serve such requests with this cast.
- Motion: each deck theme declares `--motion` (deportivo `sweep`, metro-deck `line`, terminal `type`, pizarra `chalk`, editorial `fade`, bauhaus `shape`, cuaderno `ink`, pop `pop`, retro `window`, plano-* `plot`); `assets/anim/` reads it. Print and reduced motion always show the final static state.

## Decision Gates

| Situation | Action |
|---|---|
| Mode or destination missing | Stop and ask. |
| User names a theme | Use it. |
| No theme named | Propose one with a reason; wait for accept or switch. |
| Outline not approved | Stop at gate 1. |
| Checker fails | Fix before showing the PDF. |
| PDF ready for review | Open it in the viewer (`setsid -f xdg-open FILE.pdf`), then stop at gate 2. |
| User praises an element | Harvest it into `components/` of the source repo (`~/devwork/apps/academic-slides-automation`), note the source, then run `scripts/sync_skills.sh --apply`; never into a runtime copy, which the sync overwrites. |

## Execution Steps

1. Read `references/flow.md` and the matching profile, if any.
2. Intake: mode, subject, audience, duration or term list, sources, destination folder.
3. Deck: turn the duration into slides (about 1 per minute). Propose the theme. Show `catalog/index.html` so the user picks components by sight.
4. Draft the outline (`component | message | visual | spoken note [| speaker [| m:ss]]`), run `tools/outline.py`, review the component mix and repeated structures, show outline + plan with a brief diversity rationale. Stop for gate 1.
5. Copy the shell, `themes/deck-base.css` + the theme (or `metro.css` for a Metro guide; for an experimental A4 guide, follow its copy instructions below), `assets/fonts/`, `assets/anim/` for a deck (the shell links it last; never ship an unanimated deck HTML or a separate animated copy), `assets/katex/` if a formula is used, and the components into the destination. No ad-hoc CSS unless it becomes a component.
6. Run `tools/render.sh` and `tools/check_deck.py --mode … --outline … --dom`. Inspect thumbnails individually and as a sequence for structural diversity, hierarchy, purposeful whitespace and content fit; fix accidental emptiness, overflow, empty pages, and density without filling space for its own sake.
7. Open the PDF in the user's viewer (`setsid -f xdg-open destination/index.pdf`), give the HTML (animated) and PDF paths. Stop for gate 2.
8. Group talk: build the speaker guide with `tools/speaker_guide.py` as a separate guide, or adapt `bauhaus-a4` manually if approved; render, check and open it for review.
9. If praised, harvest the element; a praised experimental theme becomes proven.

## Plantillas Metro A4

Después de aprobar el esquema, elegí un ejemplo editable de `examples/guide-templates/` según la tarea:

- `01-comparacion.html`: contrastar conceptos con los mismos criterios y un caso común.
- `02-problema.html`: enseñar un procedimiento con pasos, comprobación y práctica.
- `03-recuperacion.html`: practicar sin apuntes con preguntas y respuestas en hojas separadas.
- `04-guion-solo.html`: ensayar una exposición individual con tiempos acumulados, señales y recorte.
- `05-guion-grupal.html`: coordinar turnos, cambios de diapositiva, frases de pase y contingencias.

Copiá el HTML elegido y `plantillas.css` a la carpeta de entrega. Copiá también `themes/metro.css` y `assets/fonts/` según `references/flow.md`, y cambiá `../../themes/metro.css` por `themes/metro.css` en el HTML copiado. Reemplazá el contenido de ejemplo por el material del curso; conservá las etiquetas de categoría, revisá los tiempos y ajustá la numeración. Abrí el HTML localmente o imprimí en A4 vertical, escala 100 %, sin encabezados ni pies del navegador. Verificá con `tools/render.sh` y `python3 tools/check_deck.py ... --mode guide --expect N --dom`: los ejemplos tienen una página, salvo recuperación, que tiene dos. Estas plantillas no cambian `tools/speaker_guide.py`.

## Cinco temas A4 experimentales (no Metro)

Después de aprobar el esquema, copiá el HTML elegido de `examples/temas-a4/` a la carpeta de entrega. Los ejemplos son autocontenidos salvo Terminal, que usa su propia hoja de estilos. No agregues `metro.css`, `deck-base.css` ni recursos externos. Los cinco parten de actividades sobre el microclima del patio:

| Tema | Archivo | Cuándo elegirlo |
|---|---|---|
| `editorial-a4` | `01-editorial.html` | Explicar un hallazgo con entradilla, columnas y figura de datos. |
| `plano-lavanda-a4` | `02-plano-lavanda.html` | Enseñar un montaje con dibujo acotado y controles de verificación. |
| `cuaderno-a4` | `03-cuaderno.html` | Registrar observaciones a mano con croquis, margen Cornell y síntesis. |
| `terminal-a4` | `04-terminal.html` | Ensayar una voz con texto grande y señales; cabecera oscura en pantalla y salida monocromática en papel. |
| `bauhaus-a4` | `05-bauhaus.html` | Ensayar varias voces con una partitura de entradas, pases y silencios. |

Para Terminal, copiá también `themes/guides/terminal-guide.css` a `themes/guides/` dentro de la entrega. Si el HTML queda en la raíz de la entrega, cambiá su `href` de `../../themes/guides/terminal-guide.css` a `themes/guides/terminal-guide.css`. Conservá `body.terminal-guide` y las clases `tg-*`: el HTML abre sin conexión con esa ruta relativa y fuentes del sistema.

Sustituí el contenido por el del curso. Actualizá valores, escalas y pies en las figuras; cotas y unidades en el plano; campos del cuaderno; y tiempos, señales y contingencias en los guiones. Conservá una lectura clara sin depender del color. Renderizá con `tools/render.sh` y comprobá con `python3 tools/check_deck.py HTML --mode guide --expect 1 --dom` y `pdfinfo` (los cinco ejemplos ocupan una página A4 vertical). En la impresión manual usá A4 vertical, escala 100 %, fondos activados y encabezados/pies del navegador desactivados. Volvé a verificar si cambia la extensión del material.

## Output Contract

Return the mode, theme (and whether it is experimental), destination path, outline status and plan, checker stdout, HTML path (animated) and PDF path (a deck always has both), speaker guide path if built, and whether gate 2 is still open. Do not claim the deck is approved.

## References

- `references/flow.md` — intake, assembly, gates.
- `references/writing.md` — density, tone, `TIP`.
- `references/fonts.md` — local font files.
- `references/characters.md` — the original character cast and when to use it.
- `DESIGN.md` — themes, token contract, components, tools.
- `catalog/` — every shared deck component in every deck theme (`live-demo` stays deportivo-only) (`tools/build_catalog.py` regenerates it).
- `tools/` — `check_deck.py`, `outline.py`, `icons.py` (Lucide search + sprite), `speaker_guide.py`, `build_catalog.py`, `render.sh`.
- `references/profiles/` — course profiles reused from `academic-report-flow`.
