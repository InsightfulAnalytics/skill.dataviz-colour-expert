# Categorical palettes: Datawrapper's advice

**Sources**

- [What to consider when choosing colors for data visualization](https://www.datawrapper.de/blog/colors), Lisa Charlotte Muth, 29 May 2018
- [An alternative to pink & blue: Colors for gender data](https://www.datawrapper.de/blog/gendercolor), Lisa Charlotte Muth, 10 Jul 2018
- [Election reporting: Which color for which party?](https://www.datawrapper.de/blog/partycolors), Lisa Charlotte Muth, 28 Aug 2018
- [Election results in pink & blue](https://www.datawrapper.de/blog/weekly42-berlin-election-result-map), Lisa Charlotte Muth, 30 Aug 2018
- [Respect your readers' time](https://www.datawrapper.de/blog/readers-time), Lisa Charlotte Muth, 21 Nov 2017
- [What to consider when creating line charts](https://www.datawrapper.de/blog/line-charts), Lisa Charlotte Muth, 22 Jan 2018
- [A black & white table about parties](https://www.datawrapper.de/blog/eu-election-germany-parties-tables-meps), Lisa Charlotte Muth, 16 May 2019
- [How we at n-tv used HTML to add custom color keys to Datawrapper charts & tables](https://www.datawrapper.de/blog/guestpost-christoph-wolf-ntv-colorful-legend), Christoph Wolf, 17 Jul 2019
- [Which color scale to use when visualizing data](https://www.datawrapper.de/blog/which-color-scale-to-use-in-data-vis), Lisa Charlotte Muth, 16 Mar 2021
- [When to use quantitative and when to use qualitative color scales](https://www.datawrapper.de/blog/quantitative-vs-qualitative-color-scales), Lisa Charlotte Muth, 16 Mar 2021
- [How to visualize polls and results of the German election with Datawrapper](https://www.datawrapper.de/blog/data-visualizations-german-election-2021-with-datawrapper), Lisa Charlotte Muth, 27 Aug 2021
- [10 ways to use fewer colors in your data visualizations](https://www.datawrapper.de/blog/10-ways-to-use-fewer-colors-in-your-data-visualizations), Lisa Charlotte Muth, 16 Feb 2022
- [A detailed guide to colors in data vis style guides](https://www.datawrapper.de/blog/colors-for-data-vis-style-guides), Lisa Charlotte Muth, 30 Mar 2022
- [What to consider when using text in data visualizations](https://www.datawrapper.de/blog/text-in-data-visualizations), Lisa Charlotte Muth, 28 Sep 2022
- [Emphasize what you want readers to see with color](https://www.datawrapper.de/blog/emphasize-with-color-in-data-visualizations), Lisa Charlotte Muth, 24 Jul 2023
- [How to design a useful (and fun!) color key for your data visualization](https://www.datawrapper.de/blog/color-keys-for-data-visualizations), Lisa Charlotte Muth, 28 Aug 2023
- [Remind readers of the colors in your data visualization](https://www.datawrapper.de/blog/remind-readers-of-colors-in-data-vis), Lisa Charlotte Muth, 11 Oct 2023
- [What to consider when choosing colors for race, ethnicity, and world regions](https://www.datawrapper.de/blog/colors-for-race-ethnicity-world-regions), Lisa Charlotte Muth, 9 Oct 2024
- [Fix my chart: Turning donuts into bars](https://www.datawrapper.de/blog/fix-my-chart-donuts-into-bars), Rose Mintzer-Sweeney, 14 May 2025
- [Fix my chart: Presidential approval ratings](https://www.datawrapper.de/blog/fix-my-chart-approval-ratings), Gregor Aisch, 25 Mar 2026
- [What to consider when creating dual-axis charts](https://www.datawrapper.de/blog/dual-axis-charts-guide), Lisa Charlotte Muth, 23 Jul 2026
- [What to consider when creating waterfall charts](https://www.datawrapper.de/blog/waterfall-charts-guide), Lisa Charlotte Muth, 23 Jul 2026
- [How to color tables by categories (conditional formatting)](https://www.datawrapper.de/docs/how-to-color-code-tables-using-conditional-formatting), Datawrapper Docs, last updated 13 Apr 2021
- [How to turn your title into a color key](https://www.datawrapper.de/docs/how-to-turn-your-title-into-a-color-key), Datawrapper Docs, last updated 4 Oct 2023
- [How to create a custom color key](https://www.datawrapper.de/docs/how-to-create-a-custom-color-key), Datawrapper Docs, last updated 2 Nov 2024

## Why it's here

Most chart colour decisions are categorical: which hues for which series, how many, in what order, and how readers learn them. Datawrapper has written more on this than on any other colour topic, from the count of colours to the politics of colouring parties, genders and races. This note gathers it into rules; how to make the hues themselves look good is in [beautiful-colours.md](beautiful-colours.md).

## The advice

### Hues or shades

1. Use different hues for categories with no inherent order (countries, industries, genders); use shades of one hue, or a gradient, whenever the values can be ordered, including ordinal text such as Likert answers or clothing sizes (Muth, "Quantitative vs qualitative color scales", 2021).
2. Shades of one hue are acceptable for categories in four cases: to show an underlying order, to separate subcategories inside a hue, to split highlighted from unhighlighted, and to make a few categories calmer and easier for colour-blind readers (Muth, "Quantitative vs qualitative color scales", 2021).
3. Expect readers to read meaning into shades: darker reads as more, higher or more important, so the shade order must mean something. "Don't color randomly." (Muth, "Quantitative vs qualitative color scales", 2021)
4. Readers can tell two or three shades of one hue apart; at four to six unordered, unlabelled shades they give up. Stay within one hue unless a second hue carries meaning, because a second hue in a shaded set reads as a separate group (Muth, "Quantitative vs qualitative color scales", 2021).
5. For two binary categories, make the more important one darker; if neither matters more, use two hues with only a slight lightness difference (Muth, "Quantitative vs qualitative color scales", 2021, citing a cartographic colour guideline).
6. Switching a stacked chart from hues to shades moves the reader's focus from the parts to the totals, so keep hues when the parts matter as much as the totals (Muth, "10 ways to use fewer colors", 2022).
7. Hues still beat shades when the job is to follow tangled lines; optimise for the task the reader must do, not for the encoding's purity (Muth, "Quantitative vs qualitative color scales", 2021).
8. Do not use colour to add a variable the chart does not already show by position, length or order, because a hue that names the series should not also encode a value; scatter plots are the main exception, and then only with a prominent key (Muth, "Quantitative vs qualitative color scales", 2021).

### How many colours

9. Avoid more than about seven colours in one chart; beyond that readers keep consulting the key. Group categories or change the chart type instead (Muth, "What to consider when choosing colors", 2018).
10. An organisational palette needs 3-10 colours; a team that shows four categories at most can live with a minimal palette. Every extra colour in the palette invites a chart with that many categories, so offering 12 colours encourages 12-category charts (Muth, "Colors in data vis style guides", 2022).
11. To size a palette, audit the last 30-50 charts: count the colours each needed and ignore the outliers rather than designing for them (Muth, "Colors in data vis style guides", 2022).
12. Before adding colours, work through the reduction checklist: drop colour where position already separates the marks; use shades; colour only the key categories; label directly; merge minor categories; keep same-coloured groups visible with white strokes between members; change chart type (for example split bars instead of stacked); use small multiples; add symbols, patterns, widths or dashes; and leave minor categories to tooltips (Muth, "10 ways to use fewer colors", 2022).
13. Non-colour indicators (symbol shape, pattern, line width, dashes, opacity) run out quickly: no more than three or four distinct ones per chart, best combined with colour (Muth, "10 ways to use fewer colors", 2022).
14. Small multiples remove the need for a colour per series but make cross-category comparison harder; choose them when within-category trends matter more (Muth, "10 ways to use fewer colors", 2022).
15. Where lines sit on coloured background bands (for example party periods), remove the bands and colour the lines instead; avoid a muddled in-between colour (such as purple between red and blue) for a series that spans both groups (Aisch, "Fix my chart: approval ratings", 2026).

### Grouping into "other"

16. Group the smallest pieces into "Other", or roll members up into a bigger category (countries into a continent), in pie, stacked bar and area charts; fewer categories raise the chance the chart gets read (Muth, "10 ways to use fewer colors", 2022). Waterfall charts likewise group minor columns into "Other" when labels would overlap (Muth, "Waterfall charts", 2026).
17. Grey suits "other", "no data", "don't know" and "miscellaneous" because they are almost always the least important; but do not use grey as an ordinary category colour when you have run out of hues, since readers now read grey as "unimportant" (Muth, "Emphasize with color", 2023).
18. For categories of people, grey for "other" or "multiracial" can say those people matter less; give such categories the same visual weight as the rest. Ask whether a data point in the chart would feel offended (Muth, "Colors for race, ethnicity, and world regions", 2024, quoting a "do no harm" guide).

### Distinguishability

19. Give categorical hues different lightness so the palette survives greyscale; it looks better and helps colour-blind readers (Muth, "Which color scale to use", 2021; "Colors in data vis style guides", 2022).
20. The three checks for any categorical palette are different lightness, distinguishable at every mark size used (3-10 px for lines and dots, 30-50 px for areas and columns), and distinguishable under colour-blindness simulation (Muth, "Colors in data vis style guides", 2022).
21. Colours are easier to tell apart over big areas than small ones. Raise contrast in lightness, hue and saturation; saturation is the most underrated of the three. Small, distant marks need high hue or lightness contrast; large adjacent areas tolerate toned-down colours (Muth, "Colors in data vis style guides", 2022; "What to consider when choosing colors", 2018).
22. Optionally define a more saturated variant for lines and dots and a less saturated one for areas, close enough that readers see one colour; this costs documentation and tool complexity, so think twice (Muth, "Colors in data vis style guides", 2022).
23. Two colours too close in hue (a dark green next to a green) imply related categories; nudge the hue apart if they are not related (Muth, "Colors in data vis style guides", 2022).
24. Prefer colours with distinct everyday names (red, blue, orange, yellow, green, purple) so presenters and readers can refer to them; colours sharing one name are judged more similar and confused more in memory (Muth, "Colors in data vis style guides", 2022, citing a 2007 study of Russian blue terms).
25. Waterfall charts take exactly three colours: green for gains, red for losses and a neutral grey or blue for totals; use colour-blind-safe pairs such as lime green with dark red or teal with red (Muth, "Waterfall charts", 2026).
26. In dual-axis charts, colour each axis's series in one hue family (warm on one side, blue on the other), colour the axis ticks and labels like their series, make areas and columns lighter and less saturated and lines darker and more saturated so the layers separate (Muth, "Dual-axis charts", 2026).

### Semantic and intuitive colours

27. Use colours readers already associate with the data: party colours, natural colours (forest green, lake blue) and learned colours (red for stop or bad, green for good) (Muth, "What to consider when choosing colors", 2018).
28. For parties, start from the parties' own colours; when two big parties share a colour, fall back to political colour families (red socialist, yellow liberal, green environmental, blue or black conservative). What matters in the end is that each colour is clearly different from the others and consistent across publications, not the exact shade (Muth, "Which color for which party?", 2018).
29. A party's colour weight follows its news weight: as a minor party becomes major, darken and saturate its colour; minor parties can stay muted (Muth, "Which color for which party?", 2018).
30. Party colours that are too loud can be softened (a near-black for a conservative party need not be full black on a map) or, for a table, dropped entirely in favour of logos (Muth, "German election 2021", 2021; "A black & white table about parties", 2019).
31. A strong convention needs only a light touch: a stoplight palette still reads as good, fair, poor when it is much softer and less saturated (Mintzer-Sweeney, "Fix my chart: donuts into bars", 2025).
32. Avoid pink and blue for gender: it reads fastest and can skip the key, but it endorses stereotypes. Never flip it (pink for men), because readers who see pink and blue do not check the key and will misread the chart. Choose a deliberate pair, give it a reason you can state (one newsroom used purple and green from the suffrage movement, with the higher-contrast purple for women), and keep it consistent (Muth, "An alternative to pink & blue", 2018).
33. For race and ethnicity, avoid stereotypical skin colours (black, white, yellow, brown), avoid brown and olive in general, and avoid strong blue for Europe or white people because blue connotes competence and status; if blue is needed, shift it towards purple or turquoise. White, grey or black are acceptable only when that group is the backdrop of the story (Muth, "Colors for race, ethnicity, and world regions", 2024).
34. For sensitive people categories, tone colours down: saturated crayon colours carry strong meanings (red danger, green right). Pale colours lose colour-blind separation and contrast, so add darker or more saturated outlines (Muth, "Colors for race, ethnicity, and world regions", 2024).
35. Check cultural meaning for the audience: red can mean celebration or market gains in parts of East Asia, and positive and negative are often coloured blue and red instead of green and red to avoid colour-blindness problems (Muth, "Colors in data vis style guides", 2022).

### Consistency across charts

36. Within an article, the same colour means the same thing. A single-colour series may reuse one colour across unrelated charts, but once a chart uses several colours those colours are "taken" for those categories in later charts (Muth, "What to consider when choosing colors", 2018; "An alternative to pink & blue", 2018).
37. For categories an organisation shows repeatedly (parties, genders, "no data", "other", Likert answers, positive and negative, warm and cold, energy sources, continents), fix colours in the style guide; colours that appear together should carry equal visual intensity, and a category may need two shades (whole and subset) (Muth, "Colors in data vis style guides", 2022).
38. Likert scales take shades of two hues with a neutral grey in the middle (Muth, "Colors in data vis style guides", 2022).
39. When migrating to a new palette, sort colours into three levels: exact colours that must not change (a company's own brand colour), roughly semantic colours that may move within their hue (hydro blue, solar yellow), and meaningless colours that may be replaced in any order (Muth, "Colors in data vis style guides", 2022).
40. For race categories only, do the opposite across projects: rotate the colour set so no group is permanently tied to one colour (Muth, "Colors for race, ethnicity, and world regions", 2024).

### Order

41. Define the order in which palette colours are used (first colour for one-series charts, then two, three, four), or define fixed combinations per count; the order must yield when it would clash with intuitive or sensitive colouring (gender, deaths, disasters) (Muth, "Colors in data vis style guides", 2022).
42. Sort key items to match the chart: the item at the top left of the chart comes first; for marks of different sizes (pie slices, bubbles) the largest comes first; a natural order (left, centre, right; 2015, 2020, 2025) overrides both (Muth, "Color keys", 2023).
43. A single-series chart can use a brand-adjacent "primary" colour that is then left out of multi-series charts, so no category looks more brand-related than the others (Muth, "Colors in data vis style guides", 2022).

### Keys, labels and label colours

44. First ask whether a key is needed: direct labels beat a key, and a key far from the data forces eye travel. Datawrapper labels lines, pies and donuts directly on desktop and falls back to a key on narrow screens (Muth, "Color keys", 2023; "Text in data visualizations", 2022; "Respect your readers' time", 2017).
45. Colour labels like their elements (Muth, "Line charts", 2018; "Respect your readers' time", 2017).
46. Text in a category colour needs reading contrast; make the text slightly darker than the fill colour, or put the category colour behind the text as a background and switch to white text on dark fills (Muth, "Remind readers of the colors", 2023; Datawrapper Docs, "Title into a color key", 2023).
47. A title or description can serve as the key, but more than two coloured words looks too playful for serious topics; then underline instead, and since thin underlines are hard to tell apart, the underline colours must differ strongly in lightness or hue (Datawrapper Docs, "Title into a color key", 2023).
48. Blue text reads as a link, so be wary of a blue category used as text colour (Muth, "Remind readers of the colors", 2023).
49. Keep the key close: in print on the same page as its chart; online never more than about one screen height of scrolling away, using a sticky or repeated key. Repeating the key annoys nobody (Muth, "Remind readers of the colors", 2023).
50. Reinforce colours in annotations (colour only the category word, not the claim), in tooltips (category named and coloured), in interactive keys that fade other categories on hover, and in the surrounding text (Muth, "Remind readers of the colors", 2023).
51. In categorical keys, use a grid for many or long items, group items where possible, and show each mark's form (thick, thin, dashed line, outlined area) in the key, not only its colour (Muth, "Color keys", 2023).
52. HTML snippets in titles, descriptions, tooltips and table cells can build rectangle, circle or background-fill keys anywhere, and a coloured column can act as an in-table key; table cells can be coloured by a category held in a hidden helper column (Datawrapper Docs, "Custom color key", 2024; Wolf, "n-tv colour keys", 2019; Datawrapper Docs, "Color tables by categories", 2021).

### Brand colours as category colours

53. Logo colours raise brand recognition but may carry unwanted associations, be too bright for small marks or too saturated for big areas. Datawrapper lists six ways out: use the logo colour only for the categories it already means; only in one-colour charts; only for the most important category (and use another palette when all categories are equal); use only neighbouring hues of the logo colour; darken and desaturate the logo colour for charts; or skip it and match its "vibe" (Muth, "Colors in data vis style guides", 2022).
54. A brand-only palette (everything in the brand hue) makes a long report monotonous; varied hues keep readers moving through many charts, while a narrow palette works when chart types themselves vary (Muth, "Colors in data vis style guides", 2022).
55. Using only one region of the wheel for many categories hurts accessibility and the ability to name colours (Muth, "Colors in data vis style guides", 2022).

## Where the advice changed

- **Colour count.** The 2018 do's and don'ts set a cap of about seven colours per chart. The 2022 style-guide post gives 3-10 colours for a palette, and the 2022 "10 ways" post gives no number but treats twelve to fifteen as confetti. These do not conflict (one counts a chart, the other a palette). Follow: at most about seven in one chart, 3-10 in the palette.
- **Shades for categories.** The 2018 post said not to use a gradient for categories at all, because shades imply a ranking. The 2021 scales series and the 2022 "10 ways" post allow shades for order, subcategories, highlighting and a few (two or three) categories, provided the shade order means something. Follow the 2021-2022 position.
- **Gender colours.** The May 2018 post suggested a cold colour for men and a warm one for women "to not confuse" readers. The July 2018 gender post praised newsrooms that gave women the cooler colour and warned only against flipping pink and blue. Follow the July 2018 post: avoid pink and blue, choose a deliberate, explained, consistent pair; which one is warmer is free.
- **Grey for "other".** The 2021 scales opener, the 2022 style guide and the 2023 emphasis post treat grey as the default for "others" and "no data". The 2024 race post says grey for "other" or "multiracial" people can diminish them. Follow both, split by subject: grey "other" for things, equal-weight colour for groups of people.
- **Consistency.** The 2018 posts ask for one colour per category everywhere; the 2024 race post asks to rotate race colours between projects. Follow: consistent within a piece and for most recurring categories; rotate only for race and ethnicity.

## Against measured research

- **Equal difference and the border trick agree.** Ström's optimiser rewards both a large average distance and a small range of pairwise distances, so no two categories look related ([../techniques/strom-least-wrong-colors-simulated-annealing.md](../techniques/strom-least-wrong-colors-simulated-annealing.md)). That is Datawrapper's rules 19, 23 and "equally important" colours. Ström's border trick for WCAG 3:1 matches Datawrapper's outlines and darker strokes. Both use Viz Palette's size-aware JND check.
- **Count.** Ström reaches twelve colours with few JND collisions only by lowering the "nice-looking" weight. Datawrapper's cap of about seven per chart is a readability limit (key look-ups), not a discriminability limit, so the two answer different questions; the cap still leads here.
- **Method clash.** The 2022 style-guide post says categorical palettes need no perceptual colour space and to trust your eyes. The measured references score distinctness in CIEDE2000 or OKLab under CVD simulation. The clash is real: trust-your-eyes is a workflow, not a guarantee; run a measured check (Viz Palette, Color Buddy, `categorycolors report`) before shipping.
- **Semantic colour.** Datawrapper's "intuitive colours" rule agrees with concept-association research ([../contemporary/gencolor-color-concept-association.md](../contemporary/gencolor-color-concept-association.md)). For people categories Datawrapper deliberately rejects the first association (skin tones, blue for Europe). A concept-association generator would reproduce exactly those associations, so do not use one for race, ethnicity or gender.
- **Character over hue.** Toning colours down to drop loaded meanings (rule 34) and softening a stoplight palette (rule 31) agree with Ellen Divers' finding, in the skill's character-first harmony section ([../../SKILL.md](../../SKILL.md), [../techniques/youre-wrong-about-color-harmony.md](../techniques/youre-wrong-about-color-harmony.md)), that chroma and lightness drive response more than hue.

## Cross-references

- [beautiful-colours.md](beautiful-colours.md): making the hues themselves pleasing; palette sources and tools.
- [emphasis-and-grey.md](emphasis-and-grey.md): grey, desaturation and highlighting a few categories.
- [accessibility.md](accessibility.md): colour-blind checks, contrast ratios, double encoding.
- [scale-types.md](scale-types.md): choosing categorical versus sequential or diverging, and quantitative keys.
- [maps.md](maps.md): categorical choropleths and pattern overlays.
- [dark-mode-and-print.md](dark-mode-and-print.md): palettes for dark backgrounds and print.
- [../techniques/strom-least-wrong-colors-simulated-annealing.md](../techniques/strom-least-wrong-colors-simulated-annealing.md): optimised categorical palettes and the border trick.
- [../techniques/color-buddy-palette-lint.md](../techniques/color-buddy-palette-lint.md): lint a palette for fairness and CVD collisions.
- [../contemporary/kim-heer-color-naming-across-languages.md](../contemporary/kim-heer-color-naming-across-languages.md): colour names, relevant to rule 24.
- [../contemporary/gencolor-color-concept-association.md](../contemporary/gencolor-color-concept-association.md): semantic colour assignment.
