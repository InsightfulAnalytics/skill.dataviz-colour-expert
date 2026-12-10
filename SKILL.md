---
name: dataviz-colour-expert
description: Colour for data visualisation first, general colour knowledge second. Use when choosing, building, checking or explaining colours for charts, dashboards, maps, report themes and app UI that shows data (categorical, sequential and diverging scales, emphasis and grey, colour-vision deficiency, contrast, dark mode, print), and for the colour science behind them (OKLCH, gamut, tokens, CSS colour). Creates palettes through HTML mockups that show candidates on sample charts.
disable-model-invocation: true
---

# Data-vis Colour Expert

A colour knowledge base that leads with choosing colours for data visualisation. It is a fork of
meodai's `color-expert` (CC BY 4.0): the general colour science stays, ranked below the data-vis
advice. `references/INDEX.md` maps every reference file, primary tier first.

## Order of authority

1. **The project's own design rules or design system**, where it has them. This skill informs them;
   it does not overrule them.
2. **Primary tier: colour for data visualisation.** `references/dataviz/` (Datawrapper's advice,
   mostly Lisa Charlotte Muth's, one note per topic) leads, then the other data-vis references listed
   in the primary section of `references/INDEX.md` (viridis, CuspHanger, Wijffelaars, category-colors,
   cubehelix, Color Buddy, colour-vision references, GenColor).
3. **Secondary tier: general colour knowledge.** The secondary sections of this file and every other
   reference file. They inform data-vis choices (colour spaces, tokens, contrast, UI look and feel)
   but lose any conflict with the primary tier.

Where a Datawrapper note clashes with a measured result, the note's "Against measured research"
section says so. Follow the note, and tell the user about the clash when it bears on their choice.

## How to Use This Skill

- **Colour for a chart, dashboard or map** ("which colours for these five regions?", "is this
  diverging scale right?"): walk the procedure below and cite the note behind each step.
- **Creating a palette** (a report theme, a set of chart colours, a brand palette adapted for data):
  run the palette journey below, which ends in HTML mockups the user picks from.
- **Theme tokens or a design system** (ramps, light and dark, semantic roles): the procedure for the
  data colours, then *Implementation Guidance* and the colour-space table for the build.
- **General colour question** ("what is OKLCH?", "why does my gradient go grey in the middle?"):
  answer from the secondary sections or `references/INDEX.md` and cite the reference. **Approachable
  and accurate usually conflict**: the tidy model (RYB primaries, 12-hue wheel, "red is opposite
  green") is easy because it summarises beliefs rather than measurements. Give the tidy version *and*
  say where it breaks (Color Nerd, `references/contemporary/color-theory-dogma-problem.md`).
- **Art, generative work, paint, naming or colour history**: `references/general-colour.md` holds the
  sections that used to sit here, plus the full tool list.
- **Building a generator or palette tool**: recommend an existing library before hand-rolling (see
  *Tools*), and show working code in the user's stack.

Never recommend coolors.co: it does not generate palettes, it picks from a hardcoded list of 7,821
pre-made ones.

## Choosing colours for data: the procedure (primary tier)

Walk the steps in order. Each names the note that holds the detail, sources and dates; read it
before going past the summary here.

1. **Decide what colour encodes, if anything.** Colour carries a variable, a highlight or a status.
   If it does none of these, use one colour. Hues for unordered categories; shades (lightness) for
   anything ordered, including Likert answers and sizes. Readers tell 2-3 shades of one hue apart and
   give up at 4-6. (`dataviz/scale-types.md`, *Decide what colour encodes*)
2. **Pick the scale type.** Categorical for unordered groups. Sequential for ordered values: light
   for low, dark for high on a light background. Diverging only around a meaningful midpoint (0, 50%,
   a mean or median, a threshold, a target), with the centre lightest; signed data centres on 0.
   (`dataviz/scale-types.md`, *Sequential or diverging*)
3. **Build the colours.**
   - *Categorical:* at most about 7 colours per chart; a different lightness for every category;
     stay a few degrees off pure hues and avoid full saturation with full brightness; fix
     saturation and lightness before changing hue. Use the colours readers expect (party colours)
     and keep one colour per category across charts; avoid pink and blue for gender.
     (`dataviz/categorical-palettes.md`, `dataviz/beautiful-colours.md`)
   - *Lightness first:* in OKLCH, spread categories over lightness 40-80% in even steps (six colours:
     40, 48 ... 80), slightly less chroma as they darken. (`dataviz/beautiful-colours.md`, *How to
     create a palette*)
   - *Sequential and diverging:* a wide, even lightness range (Datawrapper's defaults span about 69
     points of LCh lightness; 15 is too short), a slight hue shift toward the dark end, and no
     red-green, orange-green, blue-green or yellow-pink diverging pairs.
     (`dataviz/scale-types.md`, *Building a sequential or diverging gradient*)
4. **Grey for context, colour for the point.** Start with every series in grey, then colour only
   the one or two that carry the message. Emphasis can step down through up to four levels: a dark,
   saturated hue; a lighter, less saturated hue; mid grey; light grey. Never grey out an important
   category or a group of people; fade the rest with a desaturated version of the highlight hue or
   with opacity instead. Use a slightly tinted data grey, gridlines lighter than axis labels, and a
   title darker still. (`dataviz/emphasis-and-grey.md`)
5. **Classes and interpolation** (quantitative scales). Look at the unclassed version first; class
   only for statistical brackets or when readers must read values. Pick the interpolation from the
   histogram: start linear; quantiles exaggerate; natural breaks are the compromise. Maps take
   relative values only (counts go on symbol maps), and "no data" is a low-saturation grey with its
   own key entry. (`dataviz/scale-types.md`, `dataviz/maps.md`)
6. **Labels and keys.** Label directly before reaching for a key; order a key like the chart; make
   label text slightly darker than its category colour. A gradient key shows low and high plus 2-4
   steps, and the centre if diverging. (`dataviz/categorical-palettes.md`, `dataviz/scale-types.md`)
7. **Check.** Simulate red-blind and green-blind vision separately and vary lightness between every
   pair; check greyscale; text meets WCAG 4.5:1 (3:1 large) and passes an APCA test; marks that
   cannot reach 3:1 take a border (the border trick below). Check the dark background and print if
   the chart will meet them. (`dataviz/accessibility.md`, `dataviz/dark-mode-and-print.md`)

## The palette journey

Creating a palette always runs through HTML mockups the user can see, not a list of hex codes.

1. **Ask first:** what the colours encode; where they will live (a Power BI theme, CSS tokens for an
   app, a Vega-Lite or Deneb spec, print); brand colours to keep; the page background and whether a
   dark mode exists; and **which charts the user needs to see in the mockup**.
2. **Draft two to four candidates** with the procedure. Make them differ in a real way (hue family,
   lightness spread, how emphasis works), not as shades of one idea.
3. **Build the mockup.** Copy `assets/palette-mockup.html` into a throwaway prototype folder in the
   project, named so it reads as a prototype, and fill its `mockup-config` block (palettes,
   background, what colour encodes). When colour also carries status, give each palette a `status`
   object (good and bad text steps, plus lighter or darker mark steps) so the page checks the
   good-bad lightness gap under colour-blind simulation; give `secondary` for a second emphasis
   tier. Add the user's charts through `customCharts` or
   `window.addMockupChart` **alongside** the standard samples, never in place of them. The usage
   comment at the top of the template documents every key.
4. **Open it.** By default a local HTML file in the browser (`?config=<file>` loads a JSON beside it).
   Make it a Claude artifact instead when the user asks for one or wants to look from another device.
5. **Pick and export.** Read the checks with the user, adjust, and press Pick: it gives the palette
   JSON, a Power BI `dataColors` snippet and CSS custom properties. Then delete or keep the prototype
   folder, as the user prefers.

## Secondary tier: general colour knowledge

The sections below inform data-vis choices without being about them. They lose any conflict with the
procedure above.

### Color Spaces: What to Use When

| Task                            | Use                                    | Why                                                                       |
| ------------------------------- | -------------------------------------- | ------------------------------------------------------------------------- |
| Perceptual color manipulation   | **OKLCH**                              | Best uniformity for lightness, chroma, hue. Fixes CIELAB's blue problem.  |
| CSS gradients & palettes        | **OKLCH** or `color-mix(in oklab)`     | No mid-gradient darkening like RGB/HSL                                    |
| Gamut-aware color picking       | **OKHSL / OKHSV**                      | Ottosson's picker spaces: cylindrical like HSL but perceptually grounded |
| Normalized saturation (0-100%)  | **HSLuv**                              | CIELUV chroma normalized per hue/lightness. HPLuv for pastels.            |
| Print workflows                 | **CIELAB D50**                         | ICC standard illuminant                                                   |
| Screen workflows                | **CIELAB D65** or OKLAB                | D65 = screen standard                                                     |
| Cross-media appearance matching | **CAM16 / CIECAM02**                   | Accounts for surround, adaptation, luminance, and viewing conditions      |
| HDR                             | **Jzazbz / ICtCp**                     | Designed for extended dynamic range                                       |
| Pigment/paint mixing simulation | **Kubelka-Munk** (Spectral.js, Mixbox) | Spectral reflectance mixing, not RGB averaging                            |
| Color difference (precision)    | **CIEDE2000**                          | Gold standard perceptual distance                                         |
| Color difference (fast)         | **Euclidean in OKLAB**                 | Good enough for most applications                                         |
| Video/image compression         | **YCbCr**                              | Luma+chroma separation enables chroma subsampling                         |
| Dithering / optical pixel mixing | **Linearized sRGB**                    | Adjacent subpixels add *light*, so model the **device**, not the eye. Yellow-over-blue lights the same emitters as white at half area = 50% gray; CIELAB predicts pale pink. Same rule for alpha compositing and downsampling |
| Colormap uniformity             | **CAM02-UCS** (or OKLAB)               | CIELAB is decent for *distant* colors but poor for *nearby* ones, which is exactly what uniform sampling depends on. MATLAB's parula was made uniform in Lab and has a visible band near the bottom as a result |

#### Understanding HSL's Limitations

HSL isn't "bad": it's a simple, fast geometric rearrangement of RGB into a cylinder. It's fine for quick color picking and basic UI work. But its three channels don't correspond to human perception:

- **Lightness (L):** fully saturated yellow (`hsl(60,100%,50%)`) and fully saturated blue (`hsl(240,100%,50%)`) have the same L=50% but vastly different perceived brightness. L is a mathematical average, not a perceptual measurement.
- **Hue (H):** non-uniform spacing. A 20° shift near red produces a dramatic change; the same 20° near green is barely visible. The green region is compressed, reds are stretched.
- **Saturation (S):** doesn't correlate with perceived saturation. A color can have S=100% and still look muted (e.g., dark saturated blue).

**When HSL is fine:** simple color pickers, quick CSS tweaks, situations where perceptual accuracy doesn't matter. When it isn't, the table above gives the perceptual alternative per task (OKLCH for scales, OKLAB for gradients, OKHSL for picking, HSLuv for normalized saturation).


#### Key Distinctions

- **Chroma** = colorfulness relative to a same-lightness neutral reference
- **Saturation** = perceived colorfulness relative to the color's own brightness
- **Lightness** = perceived reflectance relative to a similarly lit white
- **Brightness** = perceived intensity of light coming from a stimulus
- Same chroma ≠ same saturation. These are different dimensions.

#### Gamut Mapping in Practice

The most common OKLCH mistake: picking a chroma that doesn't exist in the target gamut. `oklch(70% 0.3 150)` asks for more chroma than sRGB (or even P3) can show, so it silently clips, usually to something duller and hue-shifted.

- **CSS gamut-maps for you.** Browsers map `oklch()` / `color()` automatically, so authored CSS rarely clips badly. JS conversions do **not**: `oklch→hex` just truncates channels.
- **Reduce chroma, not lightness or hue.** Clipping R/G/B shifts the hue; pulling chroma toward the gamut boundary preserves the color's identity. Use Culori's `clampChroma(color, 'oklch')` (holds L and H) or `toGamut()` rather than naive RGB clamping.
- **Test against the actual target:** `inGamut('rgb')` vs `inGamut('p3')`: a color valid in P3 can still clip in sRGB.
- **Or avoid the problem by construction:** nutelch expresses chroma *relative to the gamut boundary* (`relC: 0.5` = halfway to the shell at that L/H), so generated colors can't accidentally ask for chroma that isn't there.
- **Brightening is a gamut problem too.** Per-channel exposure/tone curves (clip, Reinhard, the Narkowicz "ACES fit", which is not real ACES) push bright saturated colors toward R/Y/G/C/B/M, the "notorious six". For hue-stable highlights use AgX / ACES 2 / OpenDRT (they desaturate toward white). Use Khronos PBR Neutral when authored base colors must stay exact. See Color Collapse (Dustin Brown) in `references/techniques/color-collapse-tone-mapping.md`.


### Implementation Guidance: Code and CSS

When using colors in a program or CSS, add a semantic layer between raw color values and UI roles.

The examples below are pseudocode, not literal CSS requirements. They express the decision structure an agent should preserve even if the target stack uses different syntax.

Across CSS, JS/TS, Swift, design-token JSON, templates, or pseudocode, default to the same structure:

- **Reference tokens/palette values** for concrete colors
- **Semantic tokens/roles** that map meaning onto those colors
- **Component usage** that consumes semantic tokens rather than raw literals

Raw color literals should usually appear only in palette/reference definitions, conversions, diagnostics, or deliberately one-off examples.

- **Use reference tokens for concrete colors**: `ref.red = #f00`
- **Use semantic tokens for meaning/role**: `semantic.warning = ref.red`
- **Prefer semantic tokens in components** so themes can swap meaning without rewriting component code.
- **This default applies in any language**; translate to the target system's equivalent alias/reference mechanism (CSS custom properties, Swift enums, design-token JSON, etc.).
- **Encode color decisions when possible** instead of freezing one manual choice into a literal.

Pseudocode examples:

- `ref.red := closest('red', generatedPalette)`
- `semantic.warning := ref.red`
- `semantic.onSurface := mostReadableOn(surface)`

Good pattern: palette/reference tokens define available colors; semantic tokens map those colors to roles like surface, text, accent, success, warning, and danger.

If a system can derive a decision from constraints, encode that derivation. Examples: nearest named hue in a generated palette, foreground chosen by APCA/WCAG target, hover state computed from the base token in OKLCH instead of hand-picking a second unrelated hex.

**Especially when applying generated colors to a UI**: the generator gives you primitives, but the *mapping* onto roles is where designs rot. Don't freeze one manual mapping into literals: emit the rule. A useful decision vocabulary (from Design Book, see below):

- `text := bestContrastWith(surface, palette)`: recomputes when the palette regenerates
- `accent := mostVivid(palette, { against: surface, minContrast: 4.5, not: [error, success] })`: vividness gated by readability, role-reserved tokens excluded
- `surface := nth(ramp, 0)`, `text := nth(ramp, -1)`: ramp roles pinned to *position*, so they survive regenerating the ramp with a different stop count
- `hover := colorMix(accent, ink, 0.12)` or adaptive `shade(surface)`: flips darken/lighten by the input's lightness, so it never collapses on dark themes

In CSS, many decisions can stay native (the browser re-runs them): `var()` for references, `color-mix()` for hover states, relative color syntax for channel edits: see the cheat sheet below.

For larger systems, prefer a **token graph** over a flat token dump: references, semantic roles, derived functions, and scope inheritance. This makes theme changes, accessibility guarantees, and multi-platform export auditable and easier to maintain. **Design Book** (`npm install design-book`) is the reference implementation: a reactive constraint system where tokens store *how values are chosen*, dependents recompute on change, and `inspect()` explains why a value won; renders to CSS vars, JSON, and W3 design tokens. See `references/techniques/designbook-reactive-design-token-spec.md`.

### CSS Color 4/5: Syntax Cheat Sheet

Modern CSS does perceptual color natively; reach for these before pulling in a JS library.

- **Perceptual color:** `oklch(70% 0.12 250)`, `oklab(0.7 -0.1 0.1)`, wide gamut via `color(display-p3 1 0.2 0.3)`.
- **Mixing:** `color-mix(in oklab, blue 30%, white)`: interpolating in `oklab`/`oklch` avoids the gray mid-gradient that RGB/HSL produce. For cylinders, set a hue strategy: `color-mix(in oklch longer hue, …)`.
- **Relative color syntax (derive from a base):** `oklch(from var(--brand) l c h / 0.5)`, or compute a shade/hover without a second hard-coded hex: `oklch(from var(--brand) calc(l * 0.9) c h)`.
- **Light/dark without a media query:** `light-dark(white, black)` (requires `color-scheme: light dark`).
- **Gamut targeting:** `@media (color-gamut: p3) { … }`.
- **Gradients in a chosen space:** `linear-gradient(in oklch, red, blue)`.

Broadly supported in evergreen browsers (2024+); relative color syntax is the newest piece. See `references/techniques/` CSS Color 4/5 for edge cases.


### Accessibility: Key Numbers

Of ~281 trillion hex color pairs (research by @mrmrs\_, computed via a Rust brute-force run):

| Threshold                 | % passing | Odds            |
| ------------------------- | --------- | --------------- |
| WCAG 3:1 (large text)     | 26.49%    | ~1 in 4         |
| WCAG 4.5:1 (AA body text) | 11.98%    | ~1 in 8         |
| WCAG 7:1 (AAA)            | 3.64%     | ~1 in 27        |
| APCA 60                   | 7.33%     | ~1 in 14        |
| APCA 75 (fluent reading)  | 1.57%     | ~1 in 64        |
| APCA 90 (preferred body)  | **0.08%** | **~1 in 1,250** |

APCA is far more restrictive than WCAG at comparable readability. At APCA 90, only 239 billion of 281 trillion pairs work. JPEG compression exploits the same biology: chroma subsampling (4× less color data) is invisible because human vision resolves brightness at higher resolution than color.

**Charts: the border trick.** WCAG wants 3:1 between adjacent non-text elements. Finding three chart colors that hold 3:1 against *each other* is extremely hard; beyond three it's essentially impossible. Don't try. Put a **border** on the chart elements and require 3:1 between each fill and the border color: one constraint per color instead of N². (Ström, see `references/techniques/strom-least-wrong-colors-simulated-annealing.md`.)


### Color Harmony: What Actually Works

#### Hue-first harmony is a weak standalone heuristic

Complementary, triadic, tetradic intervals are weak predictors of mood, legibility, or accessibility on their own. Every hue plane has a different shape in perceptual space, so geometric hue intervals do not guarantee perceptual balance. Complements are also **pigment-specific**, not name-specific: measured in OKLAB, cadmium red, quinacridone red and alizarin crimson all sit opposite cobalt teal, and chrome oxide green sits opposite a purple, not red. Compute the opposite from the actual color (OKLCH hue + 180°), never from its category name.

#### Character-first harmony works (Ellen Divers' research)

Organize by character (pale/muted/deep/vivid/dark), not hue. Finding: **hue is usually a weaker predictor of emotional response than chroma and lightness**: a muted palette often reads as calm across many hues. Relaxed vs intense is driven more by chroma + lightness than hue alone.


#### Legibility = lightness variation

Grayscale is a quick sanity check for lightness separation, not an accessibility proof. You still need to verify contrast with WCAG/APCA and consider text size, weight, polarity, and CVD. Same character + varied lightness is often more readable. Same lightness regardless of hue is usually illegible.

#### The 60-30-10 rule

For page and UI surfaces, not chart marks: Datawrapper sets no area shares for marks and grades
emphasis in up to four levels (`dataviz/emphasis-and-grey.md`), and that wins inside a chart.

60% dominant color, 30% secondary, 10% accent. One color dominates to prevent "three equally-sized gorillas fighting." The dominant one is the weaker, more desaturated colour, and the most saturated colour is the 10% splash. Never split a complementary pair 50/50 or a tetrad 25% each; put one pair in the foreground and the other behind (Blender Guru, `references/contemporary/understanding-color-blender-guru.md`).


### Tools

The palette, ramp and linting tools that serve data and UI palettes. The full list, with art,
pigment and image-extraction tools, is in `references/general-colour.md`.

- **CuspHanger**: the Wijffelaars 2009 palette model in OKLCH; sequential and diverging ramps,
  in-gamut by construction, sRGB and Display-P3; `fromColor()` passes the ramp through a brand colour
- **category-colors** (Ström): simulated annealing over a weighted loss (brand similarity, ΔE
  separation, CVD separation); `categorycolors report` audits an existing palette under simulated CVD
- **Leonardo** (Adobe, leonardocolor.io): ramps from target contrast ratios, adaptive light and dark
  themes, exports CSS variables and design tokens
- **Huetone**: accessible colour system builder in LCH/OKLCH
- **Components.ai Color Scale**: parametric scales, 6 spaces, 4 curve methods, WCAG contrast
- **dittoTones**: take the lightness and chroma curves of Tailwind or Radix and apply them to your hue
- **viscm**: the viridis editor, with live perceptual-derivative, CVD and greyscale diagnostics
- **Color Buddy**: 38 lint rules (WCAG, CVD, distinctness, fairness, affect)
- **Censor**: Rust CLI palette analysis in CAM16-UCS
- **Culori**: 30 spaces, distance metrics, gamut mapping, CVD simulation
- **nutelch**: chroma relative to the gamut boundary in OKLCH (`relC: 0.5`)
- **colorsort-js**: perceptually smooth ordering of a set of colours
- **oklch.com**, **View Color** (WCAG, APCA, CVD preview), **apcacontrast.com**

## Deep References

Start at `references/INDEX.md`: a compact map, one line per file, primary tier first. When a line is
too terse to choose between two files, the per-directory indexes (`references/historical/INDEX.md`,
`contemporary/INDEX.md`, `techniques/INDEX.md`) carry full summaries and source links, and
`references/techniques/ONLINE-TOOLS.md` lists the online tools.

- **`dataviz/`**: Datawrapper's advice by topic: scale types, categorical palettes, emphasis and
  grey, accessibility, maps, dark mode and print, beautiful colours
- **`general-colour.md`**: the art, generative, pigment, naming and history sections and the full
  tool list
- **`historical/`**, **`contemporary/`**, **`techniques/`**: upstream's colour science library
  (OKLAB, Briggs, Fairchild, CIECAM02, colormap research, tools and libraries, generative methods)
