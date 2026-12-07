# Maps: Datawrapper's advice

**Sources**

- [How to choose a color palette for choropleth maps](https://www.datawrapper.de/blog/how-to-choose-a-color-palette-for-choropleth-maps), Lisa Charlotte Muth, 27 Oct 2017
- [What to consider when creating choropleth maps](https://www.datawrapper.de/blog/choroplethmaps), Lisa Charlotte Muth, 21 Mar 2018
- [When to use classed and when to use unclassed color scales](https://www.datawrapper.de/blog/classed-vs-unclassed-color-scales), Lisa Charlotte Muth, 16 Mar 2021
- [When to use sequential and when to use diverging color scales](https://www.datawrapper.de/blog/diverging-vs-sequential-color-scales), Lisa Charlotte Muth, 16 Mar 2021
- [Which color scale to use when visualizing data](https://www.datawrapper.de/blog/which-color-scale-to-use-in-data-vis), Lisa Charlotte Muth, 16 Mar 2021
- [How to choose an interpolation for your color scale](https://www.datawrapper.de/blog/interpolation-for-color-scales-and-maps), Lisa Charlotte Muth, 25 Jul 2022
- [More money, more COVID-19 vaccinations? Let's look at the outliers with a bivariate map](https://www.datawrapper.de/blog/bivariate-map-scatter-plot), Lisa Charlotte Muth, 20 Jan 2022
- [Our new choropleth & symbol maps: Easier to use, better-looking, faster](https://www.datawrapper.de/blog/choropleth-symbol-maps-easier-faster-better-looking), Gregor Aisch and Lisa Charlotte Muth, 29 Sep 2020
- [Election results in pink & blue](https://www.datawrapper.de/blog/weekly42-berlin-election-result-map), Lisa Charlotte Muth, 30 Aug 2018
- [Different units, different patterns](https://www.datawrapper.de/blog/weekly-chart-europegrowth), Lisa Charlotte Muth, 22 Mar 2018
- [17 (or so) responsible live visualizations about the coronavirus](https://www.datawrapper.de/blog/coronaviruscharts), Lisa Charlotte Muth, 6 Mar 2020 (its "What we considered" section)
- [New: Add patterns to choropleth maps](https://www.datawrapper.de/blog/pattern-overlay-in-choropleth-maps), Elana Levin Schtulberg, 5 Sep 2024
- [A detailed guide to colors in data vis style guides](https://www.datawrapper.de/blog/colors-for-data-vis-style-guides), Lisa Charlotte Muth, 30 Mar 2022 (its grey, background, outline and map-element passages)
- [Datawrapper now checks your colors, so you don't have to](https://www.datawrapper.de/blog/colorblind-check), Gregor Aisch, 5 Feb 2018 (its "What about maps?" section)
- [How to design a useful (and fun!) color key for your data visualization](https://www.datawrapper.de/blog/color-keys-for-data-visualizations), Lisa Charlotte Muth, 28 Aug 2023
- [How to create a choropleth map](https://www.datawrapper.de/docs/how-to-create-a-choropleth-map), Datawrapper (no author), Docs, last updated 24 Jun 2025
- [How to add a pattern overlay to choropleth maps](https://www.datawrapper.de/docs/pattern-overlay-in-choropleth-maps), Datawrapper (no author), Docs, last updated 5 Sep 2024
- [How to show negative values in symbol maps](https://www.datawrapper.de/docs/how-to-show-negative-values-in-symbol-maps), Datawrapper (no author), Docs, last updated 18 Nov 2024
- [How to use the color palette tool](https://www.datawrapper.de/docs/how-to-use-the-color-palette-tool), Datawrapper (no author), Docs, last updated 25 Jul 2022
- [How to customize stepped color scales](https://www.datawrapper.de/docs/how-to-customize-stepped-color-scales), Datawrapper (no author), Docs, last updated 29 Sep 2020
- [How to customize your color legend](https://www.datawrapper.de/docs/customizing-your-color-legend), Datawrapper (no author), Docs, last updated 9 Mar 2021

## Why it's here

On a choropleth map, colour is the only channel carrying the data, so every scale decision (direction, class count, interpolation, end colours) is magnified across the whole page. Datawrapper's map posts are the clearest record of how one practitioner's view of map colour moved between 2017 and 2022. The general scale rules are in [scale-types.md](scale-types.md); this note adds what is specific to maps.

## The advice

### Whether colour on a map is the right encoding

1. Use a choropleth map for a clear regional pattern (a cluster of high-unemployment counties, a city-countryside split) or for local data readers want to find themselves in. Without a regional pattern, choose another chart, unless the map covers where the readers live (Muth, "Choropleth maps", 2018).
2. A choropleth shows one variable well. That variable may be a difference between two (change since last year), but to show a correlation, use a scatter or dot plot (Muth, "Choropleth maps", 2018).
3. Colour on a map gives the big picture, not subtle differences: readers perceive small colour differences poorly, and colour intervals need not match data intervals. When exact comparisons matter, or the key regions are too small to see, use a chart, a table or text (Muth, "Choropleth maps", 2018).
4. A bivariate map (two variables per region) is hard to read. A 3x3 bivariate legend forced even its author to check the key constantly; it can work for many small regions with very obvious patterns, but a scatter plot usually makes the same points better (Muth, "Bivariate map", 2022).
5. Remember that a choropleth paints area, not people: large, sparsely populated regions dominate. Consider a population cartogram when the number of people affected matters, if readers know the geography well enough to recognise distorted regions (Muth, "Choropleth maps", 2018).
6. A whole region filled with an alarming colour because a few hundred of its millions of residents are affected is out of proportion; for such counts, a symbol map is the calmer choice (Muth, "Coronavirus visualizations", 2020).

### Normalisation and what the colour stands for

7. Colour choropleths by relative values (a rate per 100 residents), not absolute counts; absolute counts belong on a symbol map, which otherwise mostly shows where people live (Muth, "Choropleth maps", 2018).
8. Decide which comparison the colour shows, because each hides something. Colouring by the winner's share inflates polarisation (one vote flips a region) and needs a separate "tied" category; colouring by the percentage-point difference gives 20 versus 0 and 60 versus 40 the same colour; colouring by ratio gives 5 versus 20 and 20 versus 80 the same colour (Muth, "Pink & blue election map", 2018).
9. Use the smallest geographic units available: aggregation washes colours toward the middle and hides local extremes (Muth, "Choropleth maps", 2018). Showing one dataset at five levels with the same palette made the nuance vanish step by step, though the coarsest level answered a different question well (Muth, "Different units", 2018).
10. Some topics carry sentiment: avoid alarm red for case counts, and a respectful black reads better than red for deaths (Muth, "Coronavirus visualizations", 2020).

### Scale type and direction

11. Numeric columns get a gradient and text columns get hues by default; on a light background, darker means higher (Docs, "Create a choropleth map", 2025).
12. Sequential when the story is the high values; diverging when it is both extremes, such as two competing parties (Muth, "Choropleth maps", 2018), or when there is a meaningful midpoint (Muth, "Diverging vs sequential", 2021). A diverging map makes low values visible that a sequential map leaves pale (Muth, "Diverging vs sequential", 2021).
13. For data with both negative and positive values, set 0 as the centre of the scale; by default the tool spans minimum to maximum with no centre (Docs, "Create a choropleth map", 2025).
14. Every sequential or diverging map scheme needs a lightness difference; extra hues add contrast but should not be overdone. In a diverging scheme the middle is the lightest colour and the extremes the darkest (Muth, "Choropleth maps", 2018).
15. Reverse a diverging palette when its ends do not match the meaning (for example, party colours on the wrong side); the tool cannot know which end is which (Docs, "Color palette tool", 2022).
16. Diverging map palettes must avoid red-green, orange-green, blue-green and yellow-pink pairs altogether, because darkening one end does not rescue them for colour-blind readers; shifting the green toward blue usually fixes the map (Aisch, "Colorblind check", 2018).
17. Categorical maps: use as few colours as possible, ideally three, so readers rarely need the key. More is fine when readers already know the code (party colours). Unordered categories must not look sequential or diverging (Muth, "Choropleth maps", 2018).
18. Regions with different underlying values should get different colours, and the brightest and darkest colours are reserved for the extremes (Muth, "Choropleth maps", 2018).

### Classes, steps and interpolation on maps

19. Start by looking at the unclassed map; Datawrapper's maps default to a continuous scale for that reason (Muth, "Classed vs unclassed", 2021).
20. Keep it unclassed to let readers compare a region with its neighbours and spot outliers; class it to show which regions fall into a statistical bracket, or so readers can read value ranges, then with few classes, especially for print and PDF maps without tooltips (Muth, "Classed vs unclassed", 2021).
21. Stepped scales put every value in a range into the same colour (a region at 20.4 and one at 39 look identical in a 20-40 step). The step count and the step sizes are set separately: linear, quantile, rounded, natural breaks or custom (Docs, "Stepped color scales", 2020).
22. Choose the interpolation from the histogram. Linear is the default and the start; with skewed data it leaves most regions in the lightest colour (70% of US counties in her example) and only spotlights outliers. Quantiles spread the colours but imply that a full class of regions is extreme. Natural breaks are the compromise for skewed data, and rounding their cuts gives a readable key (Muth, "Interpolation", 2022). The full procedure is in [scale-types.md](scale-types.md) rules 40-47.
23. The number of steps or cuts decides how dramatic the map looks. More cuts darken more regions and raise contrast, which tempts, but it exaggerates small differences and compresses large ones: in the 2017 decile map, two counties 13.8 points apart looked alike while two 5.3 points apart looked unrelated (Muth, "Choropleth palette", 2017; "Interpolation", 2022). Make patterns visible without inflating differences (Muth, "Choropleth maps", 2018).
24. Do not drag gradient stops to manipulate how a map looks; this is the classic way of lying with maps (Docs, "Color palette tool", 2022).
25. To compare several maps, give them the same palette, for example by exporting the hex list from one map and importing it into the next (Docs, "Color palette tool", 2022; Muth, "Different units", 2018).

### Missing data, borders and background

26. Show "no data" as a de-emphasised category, usually grey, with its own entry in the key (Muth, "Which color scale to use", 2021; "Colors in style guides", 2022).
27. That grey must harmonise with the background: a neutral grey looks wrong on a tinted background, where a grey shifted toward the background's hue (a beige grey on a warm tint) fits better. Keep data greys low in saturation so they never read as a category (Muth, "Colors in style guides", 2022).
28. When the data cover only part of the map, the view can be cropped to the regions with data, with the option to hide the rest (Docs, "Create a choropleth map", 2025).
29. Use a pattern overlay, not another colour, to flag regions whose data are special: incomplete counts, a different source or date, or another category worth highlighting (Levin Schtulberg, "Patterns in choropleth maps", 2024; Docs, "Pattern overlay", 2024).
30. Pattern colour: auto-contrast (darker stripes on light fills, lighter stripes on dark fills) suits most maps; a fixed black, grey or white suits maps whose fills vary little in lightness. Keep pattern opacity at the default 50% or lower, because any pattern shifts the apparent lightness of the fill beneath (Docs, "Pattern overlay", 2024).
31. Pattern form: diagonal stripes, because they do not clash with horizontal and vertical boundaries; one or two pattern categories at most; vary stripe width or gap to show an ordered category (low, medium, high); always give patterns a legend entry (Docs, "Pattern overlay", 2024).
32. Region borders are white outlines by default. Hiding them gives a cleaner map for labels, patterns and annotations, but neighbours with similar values become hard to tell apart (Docs, "Create a choropleth map", 2025). White outlines are also the common way to separate adjacent fills that lack contrast with each other (Muth, "Colors in style guides", 2022).
33. If regions or symbols are outlined, outline the key's swatches too: a stroke changes how a fill looks (Muth, "Color keys", 2023).
34. A tinted background shrinks the usable lightness range, because every data colour must be darker than the background (Muth, "Colors in style guides", 2022). See [dark-mode-and-print.md](dark-mode-and-print.md).

### Symbol maps

35. On symbol maps, size and colour can carry different variables (Aisch and Muth, "New choropleth & symbol maps", 2020). The usual pairing is an always-positive quantity for size and a signed or relative value for colour (Docs, "Negative values in symbol maps", 2024).
36. Symbols cannot have a negative size. To show change that can be negative: size by a positive variable (population) and colour by the change; or size by the absolute change and let colour and tooltips carry the sign; or use an arrow map, which allows only one colour for all positives and one for all negatives (Docs, "Negative values in symbol maps", 2024).
37. Overlapping symbols: a multiply blend makes overlaps visible but degrades how well colours can be matched to the key (Aisch and Muth, "New choropleth & symbol maps", 2020); semi-transparent symbols read better with a fully opaque outline (Muth, "Colors in style guides", 2022).
38. The base map under symbols is grey, like other non-data elements (Muth, "Colors in style guides", 2022). Under markers on locator maps, keep map elements light and desaturated so dark, saturated markers stand out, at the cost of a harder-to-read base map and WCAG non-compliance (Muth, "Colors in style guides", 2022).

### Bivariate colour

39. Ask first what the map must emphasise. In her worked example the answer (poor countries, and high vaccination) led to a 2x5 scheme instead of 3x3: five classes varying mostly in hue with only small lightness changes for the emphasised row, and the same five desaturated and darkened for the other row, so that it recedes. Varying lightness within the five classes would have made the bright toned-down colours collide with the dark emphasised ones (Muth, "Bivariate map", 2022).

### Map legends

40. Spend time on the key: for a sequential scheme show the lowest and highest colours plus two to four between, at equal value intervals; for a diverging scheme, show the centre too. Add tooltips for each region's name and value, and labels the less familiar the geography is (Muth, "Choropleth maps", 2018).
41. Place the key where it hides no important regions: above, below, or in an empty corner with offset and padding. Corner keys move below the map on mobile. Highlight-on-hover links key entries and regions both ways (Docs, "Color legend", 2021; Aisch and Muth, "New choropleth & symbol maps", 2020).
42. A key that doubles as a histogram, strip plot or beeswarm of the regions shows how the data fall across classes; add a plain swatch row when some classes hold too few regions to see (Muth, "Color keys", 2023).

## Where the advice changed

- **How many stops, and continuous or stepped.** 2017: compare min/max, median and quantile stops on the histogram, and settle on quartiles as the compromise between honesty and pattern (Muth, "Choropleth palette", 2017). 2018: prefer a continuous scale over discrete steps, since steps sacrifice nuance and tooltips give exact values anyway (Muth, "Choropleth maps", 2018). 2020: stepped scales became a first-class option with their own interpolations (Aisch and Muth, "New choropleth & symbol maps", 2020). 2021: start unclassed, but class when readers need brackets or values, with few classes for static maps (Muth, "Classed vs unclassed", 2021). 2022: interpolation is chosen separately for either type; start linear and move to quantiles or natural breaks according to the distribution (Muth, "Interpolation", 2022). Follow the newest: look at the unclassed linear map first, class only for brackets or value reading, then choose the interpolation from the histogram, natural breaks being the usual compromise for skewed data. The 2017 quartiles default is superseded.
- **Key labelling.** 2018 asks for the end colours plus two to four labelled steps at equal intervals (Muth, "Choropleth maps", 2018). 2023 allows skipped classes or plain "less/more" labels when values are not the point, but asks for more labels on static maps and for visible minimum, maximum and class widths when the interpolation is non-linear (Muth, "Color keys", 2023). Follow 2023.
- **Choropleth or symbol map for counts.** No change, but a sharpening: 2018 sends absolute counts to symbol maps with a warning that they show population (Muth, "Choropleth maps", 2018); 2020 also prefers symbol maps for small rates whose fill would alarm (Muth, "Coronavirus visualizations", 2020), while noting that symbols have their own faults (they must be large, and a country's single dot suggests everyone is in one place).

## Against measured research

- **Clash: non-linear classes.** Quantile, decile and natural-break maps make equal data differences look unequal, the property [viridis](../techniques/viridis-matplotlib-colormap-design.md) was built to avoid. Datawrapper names linear the most honest and accepts the distortion to reveal geographic patterns. This skill follows Datawrapper, but the distortion must be disclosed in the key (rule 42 and [scale-types.md](scale-types.md) rule 53).
- **Agrees: colour-blind-safe diverging maps.** Rule 16's fix (move green toward blue, avoid red-green) matches viridis's reasoning that ramps should vary along the blue-yellow axis, which survives the common deficiencies.
- **Agrees: diverging construction.** A light middle with dark ends is Wijffelaars's and [CuspHanger](../techniques/cusphanger-gamut-triangle-palettes.md)'s two arms joined at a neutral. For classed diverging maps, CuspHanger adds that an odd class count gives one neutral middle class, while an even count (her six-class map, three each side of the average) straddles the midpoint.
- **Gap: borders and patterns.** Rules 30-32 (outlines, pattern opacity shifting perceived lightness) are practitioner observations of simultaneous contrast; the research references here do not measure them. Treat them as tested practice.
- **Gap: bivariate palettes.** Rule 39 varies mostly hue at near-constant lightness, the opposite of [Wijffelaars](../techniques/wijffelaars-intuitive-color-palettes.md)'s lightness-ordered ramps. That is deliberate (the lightness channel is spent on the second variable), and the author calls her own result unsolved; check such schemes with a colour-vision simulator.

## Cross-references

- [scale-types.md](scale-types.md): the general scale, interpolation and legend rules this note applies.
- [categorical-palettes.md](categorical-palettes.md): hues for categorical maps and party colours.
- [emphasis-and-grey.md](emphasis-and-grey.md): greys for no data, base maps and de-emphasised regions.
- [accessibility.md](accessibility.md): colour-blind checks and WCAG contrast for map fills and outlines.
- [dark-mode-and-print.md](dark-mode-and-print.md): map colours on dark backgrounds and in print.
- [beautiful-colours.md](beautiful-colours.md): background choice and making map palettes attractive.
- [../techniques/viridis-matplotlib-colormap-design.md](../techniques/viridis-matplotlib-colormap-design.md), [../techniques/wijffelaars-intuitive-color-palettes.md](../techniques/wijffelaars-intuitive-color-palettes.md), [../techniques/cusphanger-gamut-triangle-palettes.md](../techniques/cusphanger-gamut-triangle-palettes.md): measured ramp construction.
