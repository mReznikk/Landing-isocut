# isocut landing page: self-critique of v1

## Overall
v1 was a well-argued page that forgot to sell. It spent ~1,430 words proving it was honest, and its pictures looked like toy blocks, not food.

## What was wrong, worst first
1. **Too much copy (critical).** ~1,430 words, nine zones, a 4-row "contract" table in the hero, an evidence table, a fictional lot certificate, three fictional quotes, a five-item "not for you if" list. A buyer gets the idea in one line and stops reading long before the button.
2. **The page argued against buying (critical).** "Not for me" sat as a hero CTA. Sections titled "What a perfect cube costs", "Three ways out of this page" and "Leaving is one button". Honesty is good; leading with objections is not.
3. **Cubes looked like vector clip-art (critical).** Flat three-tone faces, knife-sharp edges, stripe textures, no reflections, no soft shadow. Read as dice or toy blocks. The cause was my own design rule: "no gradient, no blur, flat shadow".
4. **Scroll-jacked "cut" section (high).** 340vh pinned section: for most of a scroll the screen was an empty aubergine block.
5. **Hero hierarchy (moderate).** Three equal-weight buttons plus a definition list competed with the headline. Seven nav links.
6. **Fiction tags everywhere (moderate).** Dashed "Fictional quote / test / document" tags on everything added noise without adding trust.

## What worked and was kept
- The idea and the headline: "Food, cut to one size."
- Archivo wide type, paper / aubergine / tomato palette, square corners.
- The 20 mm dimension line as the one piece of proof in the picture.

## What v2 changes
- ~320 words (from ~1,430), six zones: hero, range, "same minute", how it works, pricing, 4 FAQs.
- Real-time 3D cubes (three.js): rounded edges, soft key light and shadows, room reflections, wet clearcoat on fruit, procedural food textures with grain and relief.
- One primary CTA, one secondary. Three nav links.
- Honest limits kept as single lines where they belong (price premium under the plans; shelf life and choking risk in FAQ).
- v1 is saved in `archive/index-v1.html` and `archive/DESIGN-v1.md`.

---

# Typography check (v4 → v4.1)

Measured in the browser at 1440 px and 390 px: every text node's family, size, weight, width axis, line height and contrast.

## Findings, worst first
1. **No type scale (high).** 39 different text styles. Section headings alone used 8 sizes (49, 54, 56, 58, 68, 78, 84, 118 px); card titles used 20, 22, 24 and 30 px. → Fixed: 6 Archivo steps (display, h2, h2-small, h3, body 17, small 15) and 2 mono steps (label 13, tag 12). Now 33 styles, and most of those left are the deliberate giant numerals.
2. **Mono used for sentences, and too small (high).** 102 text nodes in JetBrains Mono at 12 px and 46 at 11 px, including whole sentences (log cards, stats captions, pricing note, split steps). Mono at 11–12 px is hard to read in paragraphs. → Fixed: mono is labels only (times, fig. numbers, kcal, hints) at 13 px minimum; every sentence is Archivo 15 px.
3. **Unreadable inactive steps (high).** "The cut" and "The split" faded inactive steps to 22–25% opacity: contrast 1.2–1.3 : 1. → Fixed: inactive steps are full-opacity grey (passes AA); the active step goes ink with a tomato rule.
4. **White on tomato fails at small sizes (medium).** #d23a24 with white 12 px text measures 3.9 : 1. → Fixed: red cards and the sticker use the darker #b72e1a (above 4.5 : 1).
5. **Bad heading breaks (medium).** "One sirloin. Twenty-seven cubes." broke as "Twenty-/seven" over 5 lines. Hero H1 left "size." alone. → Fixed: "One sirloin. 27 cubes." (matches the 1 → 3 → 27 counter); `text-wrap: balance` on all headings, `pretty` on paragraphs.
6. **Width-axis animation re-wrapped the headline (medium).** Letters animate from width 62 to 125, so lines could change mid-animation. → Fixed: each letter's final width is measured once and locked; letters widen inside their slot.
7. **Small inconsistencies (low).** Stat numerals at weight 700 next to 800 elsewhere; plan "once" at 75% opacity; FAQ questions in a different voice from every other heading. → Fixed: 800 everywhere, solid grey, FAQ questions in the wide cut.

## What works
- One family with a real width axis gives a lot of range without a second typeface.
- The wide 800 cut reads as stamped on a crate, which suits the product.
- Mono labels give the "lab record" texture the references had, now that they're kept to labels.

## Still open
- The page title sizes for the giant scroll line (216 px) and footer wordmark (23vw) are intentionally off-scale.
- Archivo + JetBrains Mono load from Google Fonts: about 120 KB. Self-hosting a subset would speed up first paint.
