# Emphasis and grey: Datawrapper's advice

**Sources**

- [Emphasize what you want readers to see with color](https://www.datawrapper.de/blog/emphasize-with-color-in-data-visualizations), Lisa Charlotte Muth, 24 July 2023
- [What Questions to Ask When Creating Charts](https://www.datawrapper.de/blog/better-charts), Lisa Charlotte Muth, 15 November 2017
- [Respect your readers' time](https://www.datawrapper.de/blog/readers-time), Lisa Charlotte Muth, 21 November 2017
- [What to consider when creating pie charts](https://www.datawrapper.de/blog/pie-charts), Lisa Charlotte Muth, 3 January 2018
- [What to consider when creating line charts](https://www.datawrapper.de/blog/line-charts), Lisa Charlotte Muth, 22 January 2018
- [What to consider when choosing colors for data visualization](https://www.datawrapper.de/blog/colors), Lisa Charlotte Muth, 29 May 2018
- [What to consider when creating tables](https://www.datawrapper.de/blog/guide-what-to-consider-when-creating-tables), Lisa Charlotte Muth, 21 May 2019
- [How to pick more beautiful colors for your data visualizations](https://www.datawrapper.de/blog/beautifulcolors), Lisa Charlotte Muth, 4 September 2020
- [Which color scale to use when visualizing data](https://www.datawrapper.de/blog/which-color-scale-to-use-in-data-vis), Lisa Charlotte Muth, 16 March 2021
- [When to use quantitative and when to use qualitative color scales](https://www.datawrapper.de/blog/quantitative-vs-qualitative-color-scales), Lisa Charlotte Muth, 16 March 2021
- [It's time for a more sophisticated color contrast check for data visualizations](https://www.datawrapper.de/blog/color-contrast-check-data-vis-wcag-apca), Lisa Charlotte Muth, 12 January 2022
- [10 ways to use fewer colors in your data visualizations](https://www.datawrapper.de/blog/10-ways-to-use-fewer-colors-in-your-data-visualizations), Lisa Charlotte Muth, 16 February 2022
- [A detailed guide to colors in data vis style guides](https://www.datawrapper.de/blog/colors-for-data-vis-style-guides), Lisa Charlotte Muth, 30 March 2022
- [What to consider when using text in data visualizations](https://www.datawrapper.de/blog/text-in-data-visualizations), Lisa Charlotte Muth, 28 September 2022
- [Remind readers of the colors in your data visualization](https://www.datawrapper.de/blog/remind-readers-of-colors-in-data-vis), Lisa Charlotte Muth, 11 October 2023
- [What to consider when creating small multiple line charts](https://www.datawrapper.de/blog/what-to-consider-when-creating-small-multiple-line-charts), Lisa Charlotte Muth, 7 February 2024
- [What to consider when choosing colors for race, ethnicity, and world regions](https://www.datawrapper.de/blog/colors-for-race-ethnicity-world-regions), Lisa Charlotte Muth, 9 October 2024
- [Fix my chart: Presidential approval ratings](https://www.datawrapper.de/blog/fix-my-chart-approval-ratings), Gregor Aisch, 25 March 2026
- [How to turn your title into a color key](https://www.datawrapper.de/docs/how-to-turn-your-title-into-a-color-key), Datawrapper Docs, last updated 4 October 2023
- [How we make sure our charts, maps and tables are accessible](https://www.datawrapper.de/docs/how-we-make-sure-our-charts-maps-and-tables-are-accessible), Datawrapper Docs, last updated 8 October 2026

## Why it's here

Highlighting one thing and pushing the rest back is the most common colour job in a chart, and it is the one Datawrapper writes about most. This note holds the procedure (decide, grey everything, recolour the few), the limits on how many things may stand out, which greys to define, and how text and titles carry the highlight colour. It is the data-vis counterpart of the skill's general "one saturated accent on a quiet base" advice, with numbers.

## The advice

### Decide what to emphasise before choosing colours

1. Write down what readers must take away and rank it in tiers: the must-see message, a useful secondary point, and your personal favourite that readers may not care about. Emphasis goes to the first tier; "Prioritizing means making tradeoffs." (Muth, "Emphasize with color", 2023)
2. The ranking drives more than colour: which categories to show, merge or drop, the chart type, the headline and the layout (Muth, "Emphasize with color", 2023).
3. Three questions find the highlight: what statement you want to make, which data points support it, and which categories you would remove last (Muth, "Fewer colors", 2022).
4. Test whether colour is needed at all: give every mark one colour and check whether the chart still makes sense to a first-time reader. If position or spacing already separates the marks, it does (Muth, "Fewer colors", 2022).
5. In small multiples each panel names its series, so lines need no separate colours and no key. Use colour only to group panels (for example, rising versus falling) or to highlight a panel, and repeat all series quietly in the background of every panel for comparison (Muth, "Small multiple line charts", 2024).

### Highlight with colour, grey the rest

1. Colour is the strongest attention tool. It beats size and boldness, most of all when everything else is grey; readers look at the most saturated, highest-contrast colour first, then less saturated colours, then grey (Muth, "Emphasize with color", 2023). Colour works as a spotlight that says "look there" (Muth, "Questions to ask", 2017).
2. Procedure: select every series and set it to grey; then inspect the data, note the points that carry the message, and recolour only those (Muth, "Emphasize with color", 2023).
3. Add comparison data and put it in grey: the series of interest keeps its colour and the added context sits behind it (Muth, "Questions to ask", 2017). Grey also suits context data, secondary annotations and unselected items (Muth, "Choosing colors", 2018).
4. Grey is the expected colour for leftover categories: "other", "miscellaneous", "no data", "no answer", "don't know" (Muth, "Which color scale", 2021; Muth, "Emphasize with color", 2023).
5. Legibility of grey items may be sacrificed. Past instances can all share one grey and one stroke width, unlabelled, so the current one stands out (Muth, "Emphasize with color", 2023).
6. Grey out averages and outliers that would compete with the story, including their labels (Muth, "Emphasize with color", 2023).
7. Line charts: emphasise with colour, line width and dashes, and grey the rest (Muth, "Line charts", 2018). A good three-tier line chart uses the boldest colour (black) for the current year, a second striking colour for the recent past, and grey for everything else (Muth, "Readers' time", 2017).
8. Pie charts: colour the key slice, give the others shades of one hue, never a rainbow. Keep to five slices at most and merge small ones into "other" (Muth, "Pie charts", 2018).
9. Tables: colour the rows or columns readers must not miss and the highest and lowest values in a column. Light grey zebra stripes on every second row help only in wide tables; with few columns they are unnecessary or confusing (Muth, "Tables", 2019).
10. Non-colour emphasis combines well with colour: line width, dashes, opacity, symbol shape, pattern. Use no more than three or four of these indicators in one chart (Muth, "Fewer colors", 2022). Fading the raw data and thickening the summary line moves attention without any new colour (Aisch, "Approval ratings", 2026).

### How many things may stand out

1. Usually only one or two colours should stand out; keep the rest roughly equal in pull by desaturating bright colours and adding saturation to dark ones (Muth, "Beautiful colors", 2020).
2. Readers can tell two or three shades of one hue apart; at four to six they give up, especially when the shades are unordered or not directly labelled (Muth, "Quantitative vs qualitative", 2021).
3. Emphasis can be graded rather than on or off. A worked four-level example: (1) the darkest, most saturated hue; (2) a lighter, less saturated second hue; (3) a mid grey of about the same lightness as level 2, which ranks below it because it has no saturation; (4) a light grey. The rule: the more saturated and, on a light background, the darker a colour, the more attention it gets (Muth, "Emphasize with color", 2023).
4. With few categories, give each its own hue and lower the saturation of the less important ones, so they stay distinguishable (one grey cannot do that). This mirrors a hover effect that fades unselected items (Muth, "Emphasize with color", 2023).
5. With many categories (the post's example has eleven), split them into two groups: dark, saturated colours for the important group and lighter, less saturated colours for the rest (Muth, "Emphasize with color", 2023).
6. Area and brightness can overturn the darkness rule. A bright saturated pink or neon can beat black, and a colour on bars outweighs the same colour on a thin line because it covers more area. When unsure which of two colours wins, make the gap large: dark and saturated for what matters, light, pastel or grey for what does not (Muth, "Emphasize with color", 2023).
7. An accent colour can be reserved: a brand-like colour used as the single colour of one-series charts and left out of multi-colour charts, because there it would read as the most important category. A logo colour can likewise be kept for the single most important category (Muth, "Style guides", 2022).
8. Higher-saturation, higher-contrast palettes suit charts that must grab attention (social media, key findings); lower-contrast ones suit "nice to have" charts (Muth, "Style guides", 2022).

### De-emphasise with grey or a faded highlight hue, never a new hue

1. Grey reads as "less important", so readers will misrank an important category coloured grey: "If a category is as important as other, colorful ones, don't make it gray." When the palette runs out, merge categories or extend the palette instead (Muth, "Emphasize with color", 2023).
2. Instead of grey, the rest can take a lighter, desaturated version of the highlight hue. The example pairs a saturated blue `#1F5C99` for the focus with a pale blue `#BED0E2` for the rest. Check that the faded colour really is the same hue (Muth, "Emphasize with color", 2023).
3. Do not give de-emphasised data a separate hue: a second hue signals a second category, not a lower priority. The post's correction replaces two different blues (`#04A3DC`, `#00526D`) with one hue at two saturations (`#2CC0D2`, `#95D3E1`) (Muth, "Emphasize with color", 2023).
4. Reducing opacity is a good way to desaturate: it often looks brighter and more pleasant than lowering saturation. In hex, append a two-digit alpha: `#cc0000cc` is 80% opacity, `#cc00004d` is 30% (Muth, "Emphasize with color", 2023).
5. Test the palette at reduced opacity: faded colours can vanish into the background, so base colours may need to be darker or more saturated (Muth, "Style guides", 2022).
6. Shades of one hue shift attention from the parts to the total. Do not use shades when the parts matter as much as the total or more (Muth, "Fewer colors", 2022). Where shades encode two groups, the more important one should be the darker (Muth, "Quantitative vs qualitative", 2021).

### Which greys to define

1. Define at least one grey for data, and consider giving it a hint of colour. Grey can look cold; a warm grey or a very light yellow tint helps (Muth, "Style guides", 2022; Muth, "Choosing colors", 2018).
2. Match the tint to the palette's temperature. Examples from the post, in RGB: warm greys (135, 135, 113) and (207, 209, 195), with less blue than neutral; neutral greys (163, 163, 163) and (214, 214, 214); a cool, silvery grey (192, 197, 201). A sepia-warm grey can mark last year's data and gives it a historic feel (Muth, "Style guides", 2022).
3. Keep greys low in saturation, or they read as one more category (Muth, "Style guides", 2022).
4. Non-data elements need their own greys: axes, gridlines, ticks, axis and key labels, no-data regions on maps, base maps under symbols, less important text. You will need more greys than you think, and many greys do not look cluttered (Muth, "Style guides", 2022).
5. Order the greys by importance: "Grids need a lighter gray than axis labels. The title and description should have an even darker gray." (Muth, "Style guides", 2022)
6. When several greys mark different categories, give them clearly different lightness and label them directly (Muth, "Fewer colors", 2022).
7. On a tinted background a neutral grey looks wrong; tint the grey toward the background (a beige grey on a pink background) (Muth, "Style guides", 2022). See [dark-mode-and-print.md](dark-mode-and-print.md).

### Text, labels and annotations

1. Default reading text is (almost) black, regular weight, sentence case, larger than 12 px (Muth, "Text in data vis", 2022).
2. Procedure: first make all text small, thin and grey, then promote what readers must not miss. The title usually gets the largest, boldest, highest-contrast text (Muth, "Text in data vis", 2022).
3. Labels and annotations get two clearly different levels only, for example a smaller grey and a larger black (12 px grey against 14 px black); use bold inside an annotation for further emphasis (Muth, "Text in data vis", 2022).
4. Grey suits descriptions and source lines. Datawrapper's footer grey is `#888888` on white: 3.5:1 by WCAG 2, about 63 by APCA, which the author treats as roughly the old 4.5:1 level. APCA allows lighter greys on light backgrounds than WCAG 2 does (Muth, "Contrast check", 2022). Contrast targets in detail: [accessibility.md](accessibility.md).
5. Colour a label like its series (Muth, "Line charts", 2018; Muth, "Readers' time", 2017), but make the text a bit darker than the mark colour so thin letters stay legible; bright colours that work on bars often fail as text (Muth, "Remind readers of colors", 2023). Datawrapper itself darkens label colours that are too light and switches labels to white on dark fills (Docs, "Accessible charts", 2026).
6. The less area a colour fills, the brighter and more different it must be: bright colours for coloured text, pastel colours for whole cell, row or column backgrounds (Muth, "Tables", 2019).
7. Grey annotations (shaded ranges, arrows, outlines) point to supporting parts of the chart without competing with the highlight colour (Muth, "Questions to ask", 2017).
8. Where text crosses gridlines or marks, give it an outline in the background colour (Muth, "Text in data vis", 2022).
9. Blue text may be read as a link (Muth, "Remind readers of colors", 2023).

### Colour in titles and text as the legend

1. Prefer direct labels to a separate key. A title or annotation whose key words carry the series colours can replace the classic key (Muth, "Text in data vis", 2022; Muth, "Remind readers of colors", 2023).
2. Colour only the category word, not the whole sentence, and place an annotation next to the data it describes (Muth, "Remind readers of colors", 2023).
3. Three ways to colour a word: coloured bold text, for colours dark enough to read on the background; a background fill behind the word, with a little horizontal padding (3 px in the example) and white text on dark fills; or a coloured underline (Docs, "Title as color key", 2023; Muth, "Remind readers of colors", 2023).
4. With more than two colours a title "can quickly become too colorful & playful"; switch to underlines. Underline colours must differ strongly in lightness or hue, because thin lines show less colour than fills (Docs, "Title as color key", 2023).
5. The coloured word need not be the variable name, but the highlighted data must deliver what the headline promises (Docs, "Title as color key", 2023; Muth, "Emphasize with color", 2023).
6. Repeat the category colour in tooltips (a swatch, an underline or a coloured background) and in surrounding text, because readers start reading anywhere (Muth, "Remind readers of colors", 2023).
7. Hand-set colours in text are not converted by automatic dark modes; give them a dark-mode version (see [dark-mode-and-print.md](dark-mode-and-print.md)).

### When not to use grey

1. For a category as important as the coloured ones (Muth, "Emphasize with color", 2023).
2. For a group of people: grey can say that "the people in this category are not as important as the others." Give "other" or "multiracial" the same weight as the rest. Grey is acceptable only as a backdrop, for example the largest but least relevant group in light grey while the groups the chart is about are saturated (Muth, "Race, ethnicity, regions", 2024).
3. When you need two or more de-emphasised categories that readers must still tell apart: use faded versions of distinct hues instead of one grey (Muth, "Emphasize with color", 2023).
4. Neutral grey on a tinted background (tint it), and grey text in professional print (use black): see [dark-mode-and-print.md](dark-mode-and-print.md).

## Where the advice changed

- **Grey's status.** In 2017 and 2018 grey is "the most important color" in data vis, for anything less important (Muth, "Questions to ask", 2017; Muth, "Choosing colors", 2018). The 2022 style-guides post repeats the phrase. The 2023 emphasis post keeps grey as the de-emphasis tool but adds a limit: grey must not be used as just another category colour, and it offers a desaturated version of the highlight hue as the alternative. The 2024 post adds groups of people as a case for no grey. Follow the 2023-2024 position: grey for context and leftovers only, a faded highlight hue when grey would misrank something.
- **What the "rest" may be.** In 2018 and 2021 the non-highlighted items may take shades of one hue, "often gray" (Muth, "Pie charts", 2018; Muth, "Quantitative vs qualitative", 2021). The 2023 post narrows this: shades of the highlight hue or grey, never a separate hue. Follow 2023.
- **Label colour.** In 2017 and 2018 labels take the same colour as their lines. The 2023 post says a bit darker than the mark. Follow 2023.
- **Grey text.** The 2018 post sets contrast minimums of 2.5:1 for large text and 4:1 for small. The 2022 contrast post moves to WCAG 2 plus an APCA check, which permits lighter greys on light backgrounds. The March 2022 style-guides post says "Use gray for text" may not hold in print, where black is safest. The September 2022 text post (start all text grey, then promote) does not discuss print, so it does not overturn that caveat: on screen follow the text post, in print use black text.
- **How many colours.** 2018 gives a ceiling of about seven colours per chart; 2020 says one or two should stand out; 2022 drops a fixed maximum; 2023 shows up to four graded levels of emphasis. These are compatible: one or two highlights, the rest graded down through faded hues and greys.

## Against measured research

- **Focal outlier (film).** [colour-in-storytelling-lewis-bond.md](../contemporary/colour-in-storytelling-lewis-bond.md) treats one saturated outlier on a balanced base as a focal device, and a new hue added to a settled scheme as disruption. Datawrapper agrees on both counts: one saturated highlight on grey, and a new hue for de-emphasised data reads as a new category.
- **Lightness hierarchy.** [color-weight-lightness-hierarchy.md](../techniques/color-weight-lightness-hierarchy.md) builds reading order from lightness distance between accent and supports, with hue and chroma left free. Datawrapper agrees that darker (on a light background) means more attention, but its graded example ranks a lighter teal above a mid grey of the same lightness on saturation alone, and says a bright saturated pink can beat black. So in Datawrapper's practice chroma is a hierarchy lever that a lightness-only model does not capture. This is a partial clash; for charts, Datawrapper's rule (saturation and darkness together, plus area) leads, and the lightness gap stays a useful check.
- **60-30-10.** The rule in `SKILL.md` agrees that the dominant colour is the weak, desaturated one and the saturated colour is the small splash. It clashes on numbers: Datawrapper sets no area shares, the highlight is often one line among twenty (far below 10%), the dominant "colour" is grey, and emphasis can run to four levels rather than three. Datawrapper also says area raises attention, so a saturated colour on large bars can overpower at any share. Do not apply 60-30-10 to chart marks; it may still guide the page around the chart.
- **Grey text and contrast.** [apca-myndex-contrast.md](../techniques/apca-myndex-contrast.md) says WCAG 2 misjudges grey text; Datawrapper's footer grey case (3.5:1 by WCAG 2, about 63 by APCA) is an instance of the same point.

## Cross-references

- [scale-types.md](scale-types.md): highlight and de-emphasis as a scale type alongside categorical, sequential and diverging.
- [categorical-palettes.md](categorical-palettes.md): palette size, grouping and merging categories, colour keys.
- [accessibility.md](accessibility.md): contrast targets for grey text and thin marks, colour-blind checks for highlight pairs.
- [maps.md](maps.md): no-data greys and base-map greys.
- [dark-mode-and-print.md](dark-mode-and-print.md): greys on tinted and dark backgrounds, black text in print.
- [beautiful-colours.md](beautiful-colours.md): saturation and lightness tuning so only the highlight stands out.
- [colour-in-storytelling-lewis-bond.md](../contemporary/colour-in-storytelling-lewis-bond.md), [understanding-color-blender-guru.md](../contemporary/understanding-color-blender-guru.md): the saturated accent on a desaturated base, from film and painting.
- [color-weight-lightness-hierarchy.md](../techniques/color-weight-lightness-hierarchy.md): lightness distance as a hierarchy check.
- [apca-myndex-contrast.md](../techniques/apca-myndex-contrast.md): why lighter greys pass APCA on light backgrounds.
