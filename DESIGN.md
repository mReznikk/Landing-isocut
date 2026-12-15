# isocut: visual constitution (v4)

> Status: design fiction. isocut is an invented brand. This document governs the landing page in `index.html` and the project file in `project.html`.

## Article 0. The principle everything comes from

isocut has one rule: **every piece of food is cut to a 20 mm cube.** The visual language is that rule applied to the page. Wherever the page could be loose, it is measured; wherever it could be soft, it has an edge. Colour is the one thing the page does not invent, because colour belongs to the food.

Three consequences follow, and every article below is one of them:

1. **One unit.** The page has a base unit the way the product has 20 mm.
2. **One angle.** Things are shown isometrically, the drawing method that keeps every edge true to length. Nothing is shown in perspective, because perspective makes near cubes bigger than far ones, and the product promise is that they are the same.
3. **Food is the only colour source.** The interface is ink, paper and one deep band; the food brings everything else.

## Article 1. Imagery

- **Subject:** food cubes, nothing else. Rendered in real-time 3D (three.js), never photographed, never flat vector.
- **Camera:** orthographic, isometric angle, so every cube is the same size on screen. That is still the product promise.
- **Light:** one warm key light from the top left with soft shadows, a cool fill from the right, a soft room reflection. Each cube sits on a blurred contact shadow.
- **Cubes:** rounded 1.4 mm edges (no cube in nature has a knife-sharp edge), a wet clearcoat on fruit, a drier finish on meat.
- **Glass:** the taste box is frosted glass (rough transmission), so the cubes glow through it soft and blurred.
- **Grain:** a 7% film-grain layer sits over the whole page.
- **Textures** describe the inside of the food: salmon fat lines, beef marbling, kiwi seed ring, orange vesicles, onion layers, beetroot rings. A peel face is allowed where real cubes would have one (cucumber, apple, pineapple).
- **One label in the picture:** a single "20 mm" dimension line on the lifted cube. No other annotations.

## Article 2. Colour

| Role | Light | Dark | Use |
|---|---|---|---|
| Paper | `#fbfaf6` | `#130b14` | Page ground |
| Ink | `#1b1519` | `#f3eef1` | Text, borders, primary outlines |
| Aubergine band | `#2a1530` | `#21102a` | The two "truth" zones: the cut and the cost |
| Tray | `#efece5` | `#24172a` | Builder tray, cooking zone, inactive cells |
| Tomato | `#d23a24` | `#d23a24` | The one accent: primary action, rejects, boundaries of promises |
| Food | from the food | same | Cubes, bars, tray cells. Never used for UI chrome |

Rules:
- Tomato is used only where something is **decided** (the primary button, the decision band) or **limited** (a reject, the left rule on "where this promise stops"). If tomato marks it, it is either a commitment or a boundary.
- No gradients in the interface. Light, shading and gradients belong to the rendered food only.
- Contrast: body text ≥ 4.5:1 in both themes. White on tomato is reserved for bold text ≥ 16 px.

## Article 3. Typographic temperament

One family: **Archivo** (Google Fonts, variable width and weight).

- **Headlines:** Archivo 800 at width 125. Wide and heavy like a stencil on a crate: the letters themselves look cut to a block. Sentence case, line-height 1.05, one colour, 32–60 px.
- **Body:** Archivo 400 at normal width, 16–20 px, under 65 characters a line.
- **Numbers:** tabular figures everywhere a number can be compared (prices, kcal, gauge readings). A figure that matters is set large in the wide cut, never in a different family.
- **Labels:** JetBrains Mono 12–13 px for figures, hints and metadata only: "(scroll down)", "(fig. 05)", card numbers, kcal. Never for headlines or body.
- **Width axis is motion:** Archivo's width axis (62 to 125) is animated. Letters arrive narrow and widen into place, as if cut to size.
- **Forbidden:** script or handwritten faces, all-caps tracked labels, italic for emphasis (use weight).

Temperament in one line: *a lab label that has learned to speak plainly.*

## Article 4. Grid

- **Base unit:** 4 px; component rhythm in multiples of 12 (12 / 24 / 48 / 96), because a tray is 12 × 12.
- **Content width:** max 1240 px, side gutter `max(5vw, 16px)`.
- **Columns:** two-column splits only (statement / evidence). The catalogue is a hairline grid of equal square-ish cells with 2 px gutters that show the ground, like a tray.
- **Corners:** zero radius everywhere. Buttons, inputs, dialogs, chips, cards: all square. A rounded corner would be a cube that failed the gauge.
- **Hairlines** are 1 px; structural rules are 2 px ink. Nothing in between.

## Article 5. Spatial rhythm and copy budget

The page sells first. Six zones, in this order:

hero (tray) → crossed ticker tapes → the split, sirloin block to 27 cubes (tray) → the range, sideways (paper) → the cut, drawing (blueprint pink) → recipes counted in cubes (paper) → cut log, draggable cards (near-black) → same minute (aubergine) → pick a box (tray) → questions (paper) → footer wordmark (ink)

- **Copy budget:** about 300 words for the whole page. A headline is one sentence. Supporting text is at most one sentence. If a paragraph is needed, the section is wrong.
- Every zone is full width, vertical padding `clamp(72px, 10vw, 140px)`.
- Big figures sit in rows of three under a 2 px rule, never in floating cards.
- Honest limits (price premium, 72 h shelf life, choking size for under-fours) stay on the page, each as one line, next to the place a buyer meets them: price under the plans, the rest in Questions.

## Article 6. Permitted motion

Motion shows cutting, dropping into place, counting, or moving along the line.

| Motion | Where | Spec |
|---|---|---|
| Letter drop | Hero H1 | Each letter rises from a mask, 35 ms stagger, while the width axis goes 62 → 125 |
| Word reveal | Section H2s | Words rise from a mask, 70 ms stagger, once, when 20% visible |
| Drop | Hero cubes | Land staggered by diagonal, 800 ms ease-out |
| Rise | Hero, on scroll | The lifted cube climbs and turns as the hero leaves the screen |
| Ticker | Below hero | Always moving; scroll speed adds speed, scroll direction sets direction |
| Sideways | The range | Pinned; vertical scroll moves the row of 12 cards sideways. A black hint chip ("Keep scrolling, the row moves sideways →"), a tomato progress line and a 01 / 12 counter are always visible while pinned |
| Draw | The cut | Pinned; scroll draws the technical drawing in four steps; the step list fades the inactive steps |
| Giant type | Same minute | Line slides left and widens 62 → 125 as it crosses the screen |
| Split | The split | Pinned. Scroll turns a 60 mm sirloin block into three labelled 20 mm slices, then 27 cubes that tumble apart, each with a lot tag (one red reject). A giant outlined counter reads 1 → 3 → 27 |
| Drift | Recipe cards, background numerals | Parallax at different speeds per card, so the grid never lines up |
| Drag | Cut log | Cards can be dragged anywhere and land at a new small tilt |
| Count | Figures | Count up once, 1.1 s |
| Section dots | Right edge, desktop | Six squares, the current one filled tomato |

Rules: at most two pinned sections per page, and each pinned screen must always show content and a way to tell where you are. Everything falls back under `prefers-reduced-motion`: pinned sections unpin, the range becomes a native sideways scroll strip, drawings show their final state.

## Article 7. Visual prohibitions

1. No perspective camera and no 3D tilt of the page. Rendered depth is allowed; vanishing points are not.
2. No rounded corners, pills or blobs.
3. No leaves, droplets, splashes or "fresh" icons. Freshness is a timestamp, not a drawing.
4. No smiling stock people, chefs or hands. The person on this page is the reader.
5. No purple or neon gradients, glassmorphism or glow.
6. No countdown timers, "only 3 left", pre-checked boxes or a hidden opt-out. Every exit has equal size and is written in words.
7. No fictional evidence (quotes, test results, certificates). The fiction bar covers the page; nothing else needs a tag.
8. No colour in the interface that is not ink, paper, aubergine, tray or tomato.

## Article 8. The deliberate deviation: the lifted cube

One cube in the hero lattice is lifted off the grid and slowly turns, with the only dimension line on the page. It breaks the "everything sits on the grid" rule so the eye has one place to land, and it is where the 20 mm promise is shown rather than written. (v1 used a crooked reject cube here; it read as a defect, not a guarantee, and was cut.)

## Article 9. Fiction labelling

- One thin ink bar at the top of the page: "Design fiction: isocut is invented. Nothing here is for sale."
- Every order button opens the same short dialog saying so. No other tags.

## Article 10. Components

- **Primary button:** tomato fill, white bold text, square, 48 px tall. Hover: shifts −2 px and casts a 4 px ink shadow, the way a cube lifts.
- **Secondary button:** 2 px ink outline, same size.
- **Opt-out:** a text button with underline, same height and target size as the others, never greyed, never smaller than 16 px.
- **Chip:** square, 44 px tall, ink fill when pressed.
- **Tag (fiction):** 1.5 px dashed tomato border, 13 px semibold.
- **Tag (simulation):** solid ink, paper text, 13 px semibold.
- **Document:** warm paper `#fffdf7`, 12 px offset shadow, gridded rows, never themed dark: a document is a physical object.

## Article 11. Irregularity (v4)

The page must not look generated. Rules for breaking the grid on purpose:
- Tilt: cards and tapes may sit at -3° to +3°. Never all the same angle in one row.
- Stagger: in any row of cards, neighbours differ in height offset or width.
- Overlap: the hero headline runs into the cube stage; the background numerals sit behind content; log cards overlap.
- Colour blocks: one card in four is ink, one in five is blush (#f3e2dc), one in the recipe grid is tomato.
- Labels are physical: lot tags with leader lines, a round red sticker, figure numbers.
