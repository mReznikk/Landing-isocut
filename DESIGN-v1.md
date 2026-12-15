# isocut — visual constitution

> Status: design fiction. isocut is an invented brand. This document governs the landing page in `index.html` and the project file in `project.html`.

## Article 0. The principle everything comes from

isocut has one rule: **every piece of food is cut to a 20 mm cube.** The visual language is that rule applied to the page. Wherever the page could be loose, it is measured; wherever it could be soft, it has an edge. Colour is the one thing the page does not invent, because colour belongs to the food.

Three consequences follow, and every article below is one of them:

1. **One unit.** The page has a base unit the way the product has 20 mm.
2. **One angle.** Things are shown isometrically, the drawing method that keeps every edge true to length. Nothing is shown in perspective, because perspective makes near cubes bigger than far ones, and the product promise is that they are the same.
3. **Food is the only colour source.** The interface is ink, paper and one deep band; the food brings everything else.

## Article 1. Imagery

- **Allowed subjects:** isometric cubes of food (fruit, vegetables, meat, fish), the cut record document, the tray, the dimension line.
- **Drawing method:** vector, isometric 30°. Three faces per cube. Light comes from the top left, always: top face lightest (+16% white), left face true colour, right face darkest (−20% black). One flat cast shadow, offset down and right. No blur, no glow, no gradient mesh.
- **Textures** describe the inside of the food, not its skin: salmon fat lines, beef marbling, kiwi seed ring, citrus segments, onion rings, beetroot growth rings. A cube with the wrong inside is a lie about the product.
- **Uncut food** appears only once, on purpose (see Article 7), or as the "before" state of a cut.
- **No photography** on the page. The photographed references were the starting point; drawn cubes let us show a perfect tolerance and an imperfect reject without retouching a photo into a claim.
- **Every drawing is labelled in place** (dimension line "20.0 mm", "Reject, 19.5 mm"); there are no legends.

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
- No gradients in the interface. Gradients are allowed only inside a food texture.
- Contrast: body text ≥ 4.5:1 in both themes. White on tomato is reserved for bold text ≥ 16 px.

## Article 3. Typographic temperament

One family: **Archivo** (Google Fonts, variable width and weight).

- **Headlines:** Archivo 800 at width 125. Wide and heavy like a stencil on a crate: the letters themselves look cut to a block. Sentence case, line-height 1.05, one colour, 32–60 px.
- **Body:** Archivo 400 at normal width, 16–20 px, under 65 characters a line.
- **Numbers:** tabular figures everywhere a number can be compared (prices, kcal, gauge readings). A figure that matters is set large in the wide cut, never in a different family.
- **Forbidden:** script or handwritten faces, all-caps tracked labels, monospace eyebrows, italic for emphasis (use weight).

Temperament in one line: *a lab label that has learned to speak plainly.*

## Article 4. Grid

- **Base unit:** 4 px; component rhythm in multiples of 12 (12 / 24 / 48 / 96), because a tray is 12 × 12.
- **Content width:** max 1240 px, side gutter `max(5vw, 16px)`.
- **Columns:** two-column splits only (statement / evidence). The catalogue is a hairline grid of equal square-ish cells with 2 px gutters that show the ground, like a tray.
- **Corners:** zero radius everywhere. Buttons, inputs, dialogs, chips, cards: all square. A rounded corner would be a cube that failed the gauge.
- **Hairlines** are 1 px; structural rules are 2 px ink. Nothing in between.

## Article 5. Spatial rhythm

The scroll alternates **light (claim)** and **dark (truth)**:

paper → aubergine (the cut) → paper (the set) → tray (cooking) → paper (proof) → aubergine (cost) → paper (build) → tomato (decide) → paper (leaving)

- Every zone is full width, with vertical padding `clamp(56px, 8vw, 120px)`.
- Each zone opens with a two-column head: the claim as the H2 on the left, the plain-language consequence on the right.
- Large figures sit in rows of three or four under a 2 px ink rule, never in floating cards.

## Article 6. Permitted motion

Motion is allowed only if it shows the principle: **cutting, dropping into place, or counting.**

| Motion | Where | Spec |
|---|---|---|
| Drop | Hero cubes land in the lattice | −90 px to 0, 720 ms, `cubic-bezier(.2,.9,.25,1.15)`, staggered 90 ms by diagonal |
| Breathe | Hero cubes idle | 7 px vertical, 4.8 s, alternate. Vertical only: cubes never rotate freely |
| Lift | Hover on a cube | −10 to −14 px, 240–360 ms |
| Cut | Scroll-driven, the orange | Lines draw, offcuts slide out along x or y only, square becomes nine cubes. Progress is tied to scroll, never on a timer |
| Count | Bars, tray cells | Bars grow left to right once when seen; tray cells pop in by column, 18 ms apart |
| Parallax | Hero | Pointer-driven, at most 12 px, on the whole lattice |

Forbidden motion: spinning or tumbling cubes, bounce loops, motion on blurred or blended layers, auto-playing carousels, anything that keeps moving after the reader stops. All motion is off under `prefers-reduced-motion`; the cut then shows its final state.

## Article 7. Visual prohibitions

1. No perspective, no vanishing points, no 3D tilt of the page.
2. No rounded corners, pills or blobs.
3. No leaves, droplets, splashes or "fresh" icons. Freshness is a timestamp, not a drawing.
4. No smiling stock people, chefs or hands. The person on this page is the reader.
5. No purple or neon gradients, glassmorphism or glow.
6. No countdown timers, "only 3 left", pre-checked boxes or a hidden opt-out. Every exit has equal size and is written in words.
7. No fictional evidence without a dashed "Fictional" tag next to it.
8. No colour in the interface that is not ink, paper, aubergine, tray or tomato.

## Article 8. The deliberate deviation: the reject

**Rule broken:** Article 1 says every cube is drawn true, on axis, at 20 mm.

**Deviation:** In the hero lattice, one cube is drawn **rotated 5° and 5% smaller**, labelled in tomato: "Reject, 19.5 mm". The same reject appears again as the red row of the cut record (#2000).

**Why:** A brand built on perfection is least credible when it shows nothing but perfection. The reject is the visual proof that a tolerance exists, that it is measured, and that failure is caught and sent to broth. It turns the first screen from a promise into a contract: it shows the boundary of the claim in the same picture as the claim. It is the only place on the page where geometry is allowed to be wrong, and it is wrong in exactly the way the product admits it can be.

A second, smaller exception follows from the same logic and is permitted once: the **whole tomato** in the cost zone, the only round, uncut food on the page, captioned "Some things are better uncut". It concedes what the product takes away.

## Article 9. Fiction labelling

- A thin ink bar at the very top of every page states that isocut is a design fiction.
- Fictional quotes, tests and documents carry a dashed tomato tag: *Fictional quote*, *Fictional test*, *Fictional document*.
- Every simulated interaction carries a solid ink tag: *Simulation*.
- The cut record has a stamp across its header: "Fictional document. Made for the isocut design fiction."

## Article 10. Components

- **Primary button:** tomato fill, white bold text, square, 48 px tall. Hover: shifts −2 px and casts a 4 px ink shadow, the way a cube lifts.
- **Secondary button:** 2 px ink outline, same size.
- **Opt-out:** a text button with underline, same height and target size as the others, never greyed, never smaller than 16 px.
- **Chip:** square, 44 px tall, ink fill when pressed.
- **Tag (fiction):** 1.5 px dashed tomato border, 13 px semibold.
- **Tag (simulation):** solid ink, paper text, 13 px semibold.
- **Document:** warm paper `#fffdf7`, 12 px offset shadow, gridded rows, never themed dark: a document is a physical object.
