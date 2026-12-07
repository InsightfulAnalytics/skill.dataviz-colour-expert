# Scale types: Datawrapper's advice

**Sources**

- [Which color scale to use when visualizing data](https://www.datawrapper.de/blog/which-color-scale-to-use-in-data-vis), Lisa Charlotte Muth, 16 Mar 2021
- [When to use quantitative and when to use qualitative color scales](https://www.datawrapper.de/blog/quantitative-vs-qualitative-color-scales), Lisa Charlotte Muth, 16 Mar 2021
- [When to use sequential and when to use diverging color scales](https://www.datawrapper.de/blog/diverging-vs-sequential-color-scales), Lisa Charlotte Muth, 16 Mar 2021
- [When to use classed and when to use unclassed color scales](https://www.datawrapper.de/blog/classed-vs-unclassed-color-scales), Lisa Charlotte Muth, 16 Mar 2021
- [How to choose an interpolation for your color scale](https://www.datawrapper.de/blog/interpolation-for-color-scales-and-maps), Lisa Charlotte Muth, 25 Jul 2022
- [What to consider when choosing colors for data visualization](https://www.datawrapper.de/blog/colors), Lisa Charlotte Muth, 29 May 2018
- [What to consider when creating choropleth maps](https://www.datawrapper.de/blog/choroplethmaps), Lisa Charlotte Muth, 21 Mar 2018 (gradient and key rules only; the rest is in [maps.md](maps.md))
- [How to choose a color palette for choropleth maps](https://www.datawrapper.de/blog/how-to-choose-a-color-palette-for-choropleth-maps), Lisa Charlotte Muth, 27 Oct 2017 (for "Where the advice changed")
- [A detailed guide to colors in data vis style guides](https://www.datawrapper.de/blog/colors-for-data-vis-style-guides), Lisa Charlotte Muth, 30 Mar 2022 (its gradient section only)
- [How to design a useful (and fun!) color key for your data visualization](https://www.datawrapper.de/blog/color-keys-for-data-visualizations), Lisa Charlotte Muth, 28 Aug 2023
- [Your friendly guide to colors in data visualisation](https://www.datawrapper.de/blog/colorguide), Lisa Charlotte Muth, 31 Jul 2018 (edited Aug 2019)
- [What to consider when creating tables](https://www.datawrapper.de/blog/guide-what-to-consider-when-creating-tables), Lisa Charlotte Muth, 21 May 2019
- [Shares as position & color](https://www.datawrapper.de/blog/weeklychart-double-encoding-el-diario-raul-sanchez-gonzalez), Lisa Charlotte Muth, 3 Jan 2019
- [A real heatmap](https://www.datawrapper.de/blog/heatmap-vs-thermal-image), Hendrik Bartusch, 11 Mar 2021
- [Introducing heatmaps for Datawrapper tables](https://www.datawrapper.de/blog/heatmaps-for-tables), Lisa Charlotte Muth, 21 Oct 2020
- [Datawrapper now checks your colors, so you don't have to](https://www.datawrapper.de/blog/colorblind-check), Gregor Aisch, 5 Feb 2018
- [How to use the color palette tool](https://www.datawrapper.de/docs/how-to-use-the-color-palette-tool), Datawrapper (no author), Docs, last updated 25 Jul 2022
- [How to customize stepped color scales](https://www.datawrapper.de/docs/how-to-customize-stepped-color-scales), Datawrapper (no author), Docs, last updated 29 Sep 2020
- [How to customize your color legend](https://www.datawrapper.de/docs/customizing-your-color-legend), Datawrapper (no author), Docs, last updated 9 Mar 2021
- [How to create a heatmap](https://www.datawrapper.de/docs/how-to-create-a-heatmap), Datawrapper (no author), Docs, last updated 3 Jul 2024

## Why it's here

Choosing the kind of scale (hues or shades, one direction or two, steps or a smooth gradient) is the first colour decision in almost every chart, map and table heatmap, and it is made before any palette is picked. Datawrapper's four-part series from 2021, the 2022 interpolation post and the 2023 colour-key post together form the most complete practitioner's decision tree on the subject. This note condenses it; map-specific advice (normalisation, missing data, borders, symbol maps) lives in [maps.md](maps.md).

## The advice

### Decide what colour encodes

1. Colour the variable that position does not already show. A choropleth map already encodes the regions by position, so colour carries the value; a line chart already encodes the value by position, so colour carries the category (Muth, "Which color scale to use", 2021).
2. Avoid colouring by a new variable that no other channel shows: a second job for colour (for example, column colours that also rank facilities) is rarely noticed by readers. Scatter plots are the main exception, because readers know coloured dots from symbol maps; even then, give a large colour key or a companion chart that teaches the colours (Muth, "Quantitative vs qualitative", 2021).
3. Double encoding the same value by position and colour is good practice, not redundancy. It speeds reading and helps most where the position reading is counterintuitive (further right meaning worse) (Muth, "Shares as position & color", 2019).
4. For the values that matter most, prefer bars, dots or other position encodings over a gradient. Gradients show a pattern well but make values and differences hard to read (Muth, "Choosing colors", 2018).

### Categorical or quantitative

5. Use hues for data with no inherent order (nominal: countries, industries, yes/no) and shades for anything ordered: ordinal, interval or ratio data. Ordered text counts as ordered: Likert answers, clothing sizes, ranks, gold/silver/bronze (Muth, "Quantitative vs qualitative", 2021). This covers about 90% of cases, in her estimate.
6. Shades of one hue are legitimate for categories in four situations: to show an underlying order (colour a treemap by box size, not by category), to separate subcategories inside hue-coded groups, to split highlighted from unhighlighted categories (often the rest in grey), and to make a few categories calmer and easier to tell apart in greyscale (Muth, "Quantitative vs qualitative", 2021).
7. Limits on shades for categories: two or three shades of one hue are readable; at four to six, readers give up, especially when the shades are unordered, unlabelled or single-hue. Expect readers to read meaning into a darker shade ("it is darker because it is bigger"), so never assign shades at random (Muth, "Quantitative vs qualitative", 2021).
8. For binary data, make the more important category the darker one; if neither matters more, treat it as qualitative with only a slight lightness difference between two hues (Muth, "Quantitative vs qualitative", 2021, citing a cartographic guideline).
9. Do not mix shades of several hues inside one set of categories unless the second hue means something: readers will assume the off-hue items form a separate group (Muth, "Quantitative vs qualitative", 2021).
10. Hues may beat shades even for ordered categories when telling entangled lines apart matters more than showing the order; it is a choice of what to optimise for (Muth, "Quantitative vs qualitative", 2021).
11. Give categorical hues different lightnesses so they survive greyscale and colour-vision deficiency; note that people judge lightness across different hues badly, so check rather than guess (Muth, "Which color scale to use", 2021; "Quantitative vs qualitative", 2021).

### Sequential or diverging

12. Use a diverging scale when there is a meaningful midpoint: zero (growth and decline), 50% (a two-way vote), the average or median, an agreed threshold (a poverty line) or a target (Muth, "Diverging vs sequential", 2021).
13. The choice is editorial. A sequential scale puts the high values in focus; a diverging scale puts both extremes, and therefore the low values, in focus (Muth, "Diverging vs sequential", 2021).
14. A diverging scale shows more differences, because each arm covers only half the data range. In her example the sequential gradient spans 0-100% while each diverging arm spans 50-100%, so a 16-point gap that looked slight became obvious (Muth, "Diverging vs sequential", 2021).
15. A sequential scale reads more intuitively: on a light background, darker means more, and a titled map works without a key. A diverging scale always needs a key, plainly labelled ends (which side is low, which is better), and ideally a title that names the colours and annotations that remind readers (Muth, "Diverging vs sequential", 2021).
16. Pick end colours with existing associations where they exist (party colours, red for bad) (Muth, "Diverging vs sequential", 2021). Use clearly different hues for the two arms (Muth, "Choosing colors", 2018).
17. For colour-blind readers, darkening one end of a diverging scale is not enough: avoid red-green, orange-green, blue-green and yellow-pink pairs entirely. Moving the green toward blue is often the whole fix (Aisch, "Colorblind check", 2018).
18. If the data reach further on one side of the midpoint than the other, show the asymmetry in both the colours and the key: the side with the shorter range should be the shorter arm (Muth, "Color keys", 2023).

### Building a sequential or diverging gradient

19. Low values get the light colours and high values the dark ones, on a light background (Muth, "Choosing colors", 2018; Docs, "Color palette tool", 2022).
20. Build the gradient on lightness, not hue alone: one consistent run from light to dark, never more than two hues at the same lightness, and it must still work in black and white. Rainbow-like scales whose lightness goes up and down confuse readers (Muth, "Choosing colors", 2018).
21. Make the lightness steps even. The tool's "autocorrect lightness" exists because hand-moved colour stops break the even steps; a gradient whose light end is darker than its dark end cannot be corrected (Docs, "Color palette tool", 2022).
22. Cover a wide lightness range. Datawrapper's default sequential gradients span on average 69 points of LCh lightness, and magma spans 14-98. A light-green ramp spanning only 80-95 (15 points) is too short to show small differences (Muth, "Colors in style guides", 2022).
23. Choose each hue's dark end individually: go as dark as the hue can while still reading as a colour, not as black. At 15% lightness, blue can keep over 70% saturation, magenta about 35%, and yellow-green only about 20%, which reads as dirty black; for yellow-green she raises the dark end to 30% lightness (Muth, "Colors in style guides", 2022).
24. Add a subtle hue shift toward the dark end. Every Datawrapper default gradient does it: it helps readers tell similar regions apart, it looks more interesting, and it can buy extra lightness range (her example moves a yellow-green's dark end from hue 100 to 130 degrees, toward green, which stays saturated when dark) (Muth, "Colors in style guides", 2022).
25. Two or three carefully chosen hues in a gradient increase the contrast between its segments; one hue is allowed, but most good examples use several (Muth, "Choosing colors", 2018; "Which color scale to use", 2021). Do not overdo the hues (Muth, "Choropleth maps", 2018, in [maps.md](maps.md)).
26. A diverging scale is two sequential scales joined at their lightest colours: the middle is the lightest step and the two extremes the darkest (Muth, "Colors in style guides", 2022). The 2018 list prefers a light grey to pure white for the centre (Muth, "Choosing colors", 2018), and a Likert scale suits shades of two hues around a neutral grey middle (Muth, "Colors in style guides", 2022).
27. Raising the "contrast" of a gradient pushes its ends toward white and black; pushed far enough, any gradient becomes greyscale (Docs, "Color palette tool", 2022).
28. If unsure, use the presets or proven sets (ColorBrewer, CARTOColors) and check the steps in a tool that displays them as discrete swatches; subtle UI gradients are not distinct enough for data (Muth, "Friendly guide to colors", 2018; Docs, "Color palette tool", 2022).
29. Never drag colour stops to make the data look the way you want; that is what "lying with maps" means (Docs, "Color palette tool", 2022).
30. A gradient that meets the WCAG 2 3:1 contrast rule against a white background covers only about half the lightness range and becomes harder to read; decide deliberately how far data colours must comply (Muth, "Colors in style guides", 2022). See [accessibility.md](accessibility.md).
31. Multi-hue heatmap ramps (light yellow through red to dark purple) let the eye separate more value levels than a grey ramp, which a screen renders in only 256 hard-to-tell steps (Bartusch, "A real heatmap", 2021).

### Table heatmaps

32. In a table heatmap, a higher value gets a darker or more saturated cell. Columns with the same measure share one gradient; different measures in one table get different gradients so readers keep them apart (Muth, "Tables", 2019).
33. By default the gradient stretches from the smallest to the largest value of the selected columns; set min, centre or max yourself when the default range misleads. If you hide the cell values, show them in tooltips instead (Docs, "Create a heatmap", 2024; Muth, "Heatmaps for tables", 2020).

### Classed or unclassed

34. If the data are classed, the scale must be: ordinal data (Likert, sizes, ranks) on a continuous gradient would imply values in between that do not exist (Muth, "Classed vs unclassed", 2021).
35. Class the scale to communicate a statistical bracket: above or below the national average, the lowest tenth, more than two standard deviations above the mean (Muth, "Classed vs unclassed", 2021, citing 1991 map-reading research).
36. Leave it unclassed for nuance and to avoid interpreting for the reader. Unclassed scales reveal outliers, whether transitions between clusters are smooth or abrupt, and how a region compares with its neighbours (Muth, "Classed vs unclassed", 2021).
37. Class the scale when readers must read values: classed maps are measurably better for value estimation. Use only a few classes, because accuracy falls as the class count rises, and class especially for static output (print, PDF) where no tooltip exists (Muth, "Classed vs unclassed", 2021).
38. More classes mean more nuance and less value accuracy: a two-class map is the extreme simplification, and six classes (three each side of an average) sit between that and unclassed (Muth, "Classed vs unclassed", 2021).
39. Whatever the final choice, "you should start your process by looking at an unclassed map" to see the subtle differences before deciding how to simplify them (Muth, "Classed vs unclassed", 2021).

### Interpolation: which values get which colour

40. Look at the distribution first (a histogram plus a strip of every value) and choose the interpolation from it (Muth, "Interpolation", 2022).
41. Linear (equal-interval) steps suit fairly even distributions, or deliberately spotlight outliers. It is the most intuitive cut and the one to start with. With skewed data it fails: in her county example, five linear classes put 70% of regions in the lightest class (Muth, "Interpolation", 2022).
42. Rounded steps are linear steps with readable, round boundaries; same use, same weakness (Muth, "Interpolation", 2022; Docs, "Stepped color scales", 2020).
43. Quantile (equal-count) steps give every colour the same number of regions. They suit data with extreme outliers but hide them: with quintiles, readers believe a full 20% of regions share the most extreme value (Muth, "Interpolation", 2022).
44. Natural breaks (Jenks) put close values together, so dense clusters share a class and sparse outliers get small classes of their own. It is her compromise for skewed data (Muth, "Interpolation", 2022).
45. Custom steps can do anything; beginners should avoid them. Their best use is rounding natural-break cuts for a readable key (in her example 4.1, 5.7, 7.9, 12.3 became 4, 6, 8, 12) with almost no visible change (Muth, "Interpolation", 2022).
46. Unclassed scales take the same choices: linear; median, quartiles, quintiles or deciles, which pin each cut point to an equal share of the gradient and stretch the values between; or natural. Moving from linear to median took the share of regions coloured from the dark half of the gradient from 3% to 50% (Muth, "Interpolation", 2022).
47. The more equal-count cuts, the darker and more dramatic the result, and the more it exaggerates small differences while compressing large ones (two counties 13.6 points apart looked alike, two 6.1 points apart looked far apart). Weigh truthfulness against usefulness; a felt difference (4% versus 10% unemployment) can justify a non-linear cut (Muth, "Interpolation", 2022).
48. The sources give no fixed class count. Their worked examples use four to six classes, and five is the usual demonstration (Muth, "Interpolation", 2022; "Classed vs unclassed", 2021).

### Legends and colour keys

49. First ask whether a key is needed: direct labels or a colour-coded title often do the job better (Muth, "Color keys", 2023).
50. A sequential key shows the colours for the lowest and highest values plus two to four in between, labelled at equal intervals (0, 25, 50, not 0, 15, 50); a diverging key also shows the centre value (Muth, "Choropleth maps", 2018).
51. With many classes, label every other class or only the key values; label only colours that are visibly distinct. In static output, show more values; in interactive output, the exact values can live in tooltips (Muth, "Color keys", 2023).
52. On a continuous key, unlabelled ticks at useful, predictable spacing can replace extra labels. For a metric that needs explaining, "less" and "more" (or "worse" and "better") may be all the key needs (Muth, "Color keys", 2023).
53. Make a non-linear interpolation visible: label the minimum and maximum (and "and up" for an open top class), or draw each class as wide as the range it covers. A histogram or strip plot inside the key shows how the data fall across classes, but sparse classes then become hard to see, so add a plain swatch row (Muth, "Color keys", 2023).
54. Draw the key like the marks: if marks have outlines, outline the swatches too, because a stroke changes how a fill colour looks (Muth, "Color keys", 2023).
55. Classed keys come as a ruler (swatches with boundary values below; the minimum and maximum are not shown), ranges (each swatch with its range) or custom labels; continuous keys show the range, an optional centre value, or custom end and centre labels (Docs, "Color legend", 2021).
56. Set the key's number format to the data's ("0%") rather than adding "in percent" to its title (Docs, "Color legend", 2021).
57. Treat "no data", "other" and "misc." as a de-emphasised extra category in the key, usually grey (Muth, "Which color scale to use", 2021). See [maps.md](maps.md) and [emphasis-and-grey.md](emphasis-and-grey.md).

## Where the advice changed

- **Shades for categories.** The 2018 list says not to use a gradient for categories, because readers infer a ranking (Muth, "Choosing colors", 2018). The 2021 series allows shades for subcategories, for highlight-versus-rest, and for a few categories, with the limits in rules 6-9 (Muth, "Quantitative vs qualitative", 2021). Follow 2021: shades only where an order or grouping is real or intended, and never more than three unlabelled shades.
- **Steps versus continuous, and how to cut.** In 2017 the advice was to choose the number of "stops" and settle on quartiles as a compromise between honesty and drama (Muth, "Choropleth palette", 2017). In 2018 a continuous scale was preferred over discrete steps, with tooltips supplying exact values (Muth, "Choropleth maps", 2018). In 2021: start unclassed, but class when readers must read values or brackets (Muth, "Classed vs unclassed", 2021). In 2022, interpolation became a separate choice for both types: start linear, then move to quantiles or natural breaks according to the histogram (Muth, "Interpolation", 2022). Follow the newest: look at an unclassed linear version first, class only for value reading or brackets, and pick the interpolation from the distribution, natural breaks being the usual compromise for skewed data. Quartiles are no longer a default.
- **Diverging centre.** The 2018 list prefers a light grey over white for the centre (Muth, "Choosing colors", 2018); the 2018 map guide and the 2022 style-guide post only require the centre to be the lightest step (Muth, "Choropleth maps", 2018; "Colors in style guides", 2022). Follow 2022: lightest in the middle; a light neutral grey is allowed and suits a Likert middle category.
- **Key labels.** The 2018 map guide asks for the end colours plus two to four labelled steps (Muth, "Choropleth maps", 2018); the 2023 key post allows fewer labels, skipped classes or just "less/more" when values are not the point (Muth, "Color keys", 2023). Follow 2023, keeping more labels for static output.

## Against measured research

- **Agrees: lightness carries order.** Monotonic light-to-dark gradients that survive greyscale are the core of [viridis](../techniques/viridis-matplotlib-colormap-design.md) (flat lightness derivative) and of [Wijffelaars](../techniques/wijffelaars-intuitive-color-palettes.md) (perceived ordering). Datawrapper's 69-point average lightness span matches viridis using about 70% of the intensity range, and magma, cited as the widest default, is from the same family.
- **Agrees: dark ends where chroma survives.** Rules 23 and 24 (blue stays saturated when dark, yellow cannot; shift the dark end's hue) are the gamut-triangle argument of Wijffelaars and [CuspHanger](../techniques/cusphanger-gamut-triangle-palettes.md): a hue's displayable chroma peaks at its cusp and collapses toward black, which is why viridis runs dark blue to light yellow and never the reverse. CuspHanger can generate such ramps directly.
- **Partial clash: what "even" means.** Datawrapper evens the steps in lightness (LCh lightness, from chroma.js). Viridis requires even perceptual steps in colour as well as lightness, measured in CAM02-UCS, and Wijffelaars deliberately spaces light colours closer together than dark ones, as hand-made ColorBrewer ramps do. Datawrapper's autocorrect is a good first fix, not a measurement of uniformity.
- **Clash: non-linear interpolation.** Quantile, natural and decile cuts (rules 43-47) deliberately make equal data steps look unequal, which is what viridis's perceptual uniformity exists to prevent. Datawrapper knows this (it calls linear "the most honest") and accepts the distortion for visible patterns. This skill follows Datawrapper, but treat any non-linear cut as an editorial distortion that the key must disclose (rule 53).
- **Clash: false-colour heatmaps.** The 2021 heatmap post defends multi-hue ramps and even a rainbow depth image for separating more levels (rule 31). Viridis's case against jet is that rainbow-like ramps invent bands and hide structure; Datawrapper's own 2018 list calls such scales confusing (rule 20). Read rule 31 as "multi-hue, monotonic in lightness", never as permission for a rainbow.
- **Agrees: diverging construction.** Two sequential arms meeting at a light neutral is Wijffelaars's diverging model; CuspHanger adds that an odd class count puts one class on the neutral, while an even count straddles it.

## Cross-references

- [categorical-palettes.md](categorical-palettes.md): choosing the hues themselves once the scale is categorical.
- [emphasis-and-grey.md](emphasis-and-grey.md): highlight-versus-rest shading and grey for "other" and "no data".
- [accessibility.md](accessibility.md): colour-vision checks, WCAG versus APCA for gradient ends.
- [maps.md](maps.md): choropleth and symbol-map application of these rules, normalisation, missing data, borders.
- [dark-mode-and-print.md](dark-mode-and-print.md): which way "darker means more" runs on a dark background, and print limits.
- [beautiful-colours.md](beautiful-colours.md): making a gradient attractive once it is correct.
- [../techniques/viridis-matplotlib-colormap-design.md](../techniques/viridis-matplotlib-colormap-design.md), [../techniques/wijffelaars-intuitive-color-palettes.md](../techniques/wijffelaars-intuitive-color-palettes.md), [../techniques/cusphanger-gamut-triangle-palettes.md](../techniques/cusphanger-gamut-triangle-palettes.md), [../techniques/cubehelix-color-scheme.md](../techniques/cubehelix-color-scheme.md): measured construction of sequential and diverging ramps.
- [../techniques/color-buddy-palette-lint.md](../techniques/color-buddy-palette-lint.md): linting a finished ramp for ordering faults.
