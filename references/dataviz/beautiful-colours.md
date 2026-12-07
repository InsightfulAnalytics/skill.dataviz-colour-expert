# Beautiful colours: Datawrapper's advice

**Sources**

- [What to consider when choosing colors for data visualization](https://www.datawrapper.de/blog/colors), Lisa Charlotte Muth, 29 May 2018
- [Your friendly guide to colors in data visualisation](https://www.datawrapper.de/blog/colorguide), Lisa Charlotte Muth, 31 Jul 2018 (edited Aug 2019)
- [How to pick more beautiful colors for your data visualizations](https://www.datawrapper.de/blog/beautifulcolors), Lisa Charlotte Muth, 4 Sep 2020
- [Watch Lisa write our book on how to use colors in data vis](https://www.datawrapper.de/blog/book-about-colors-in-data-vis), Lisa Charlotte Muth, 5 Jan 2022
- [A detailed guide to colors in data vis style guides](https://www.datawrapper.de/blog/colors-for-data-vis-style-guides), Lisa Charlotte Muth, 30 Mar 2022
- [What background color should your data vis have?](https://www.datawrapper.de/blog/background-color-of-data-visualizations), Lisa Charlotte Muth, 30 Jun 2022
- [What to consider when choosing colors for race, ethnicity, and world regions](https://www.datawrapper.de/blog/colors-for-race-ethnicity-world-regions), Lisa Charlotte Muth, 9 Oct 2024
- [How to find & create good color palettes](https://www.datawrapper.de/blog/create-good-color-palettes), Lisa Charlotte Muth, 11 Dec 2024
- [Fix my chart: Turning donuts into bars](https://www.datawrapper.de/blog/fix-my-chart-donuts-into-bars), Rose Mintzer-Sweeney, 14 May 2025
- [How to pick colors in Datawrapper](https://www.datawrapper.de/docs/how-to-pick-colors-in-datawrapper), Datawrapper Docs, last updated 25 Jul 2023

## Why it's here

Distinguishable is not enough: a palette that passes every check can still look garish, childish or off-brand, and readers judge trustworthiness partly by looks. Datawrapper's posts give concrete, numeric rules of thumb for saturation, lightness and hue, plus a working method for finding, building, extending and testing palettes. This note is the "make it look good" half of categorical colour; the functional half is [categorical-palettes.md](categorical-palettes.md).

## The advice

### What a good palette must do first

1. The palette's colours must stand out from the background (a pastel yellow fails on white), be distinct from each other at the sizes used, stay distinct for colour-blind readers, and, depending on use, differ in lightness, suit the topic (or carry no loaded meaning) and look roughly equally important (Muth, "How to find & create good color palettes", 2024).
2. Palettes built for interiors or UI pair a few muted base colours with loud accents. That unequal importance is wrong for categories, so most general-purpose palette collections are only partly usable for charts (Muth, "How to find & create good color palettes", 2024).
3. A palette designed for lines and points may be too saturated for large areas (Muth, "How to find & create good color palettes", 2024).

### Hue: stay in a small region of the wheel

4. There are far more colours than the crayon set; yellowish and bluish reds, warm and cold greys and many blues give enough variety without travelling round the wheel (Muth, "How to pick more beautiful colors", 2020).
5. Do not spread hues all over the wheel: a few hues and their neighbours look more professional and so more trustworthy. Never use the square (tetradic) harmony; complementary colours and their neighbours are the safe choice (Muth, "How to pick more beautiful colors", 2020).
6. Warm colours (yellow, orange, red) with blue are the most versatile categorical set: the warm hues look good together yet read as different, almost any blue looks calm and professional, and blue against orange or red survives colour blindness. "When in doubt, use an orange/red with blue." (Muth, "How to pick more beautiful colors", 2020)
7. Forest green (about 90-150 degrees HSB) looks either too dark or neon; use a yellow-green (below 60 degrees) or blue-green (above 160 degrees), or desaturate heavily: a well-judged chart green sat at 142 degrees with only 14% saturation. A yellow-green and a blue-green can serve as two different categories (Muth, "How to pick more beautiful colors", 2020).
8. Avoid pure hues, those at exactly 0, 60, 120, 180, 240 or 300 degrees (in RGB, two channels equal). Darken or desaturate them, or move 5-10 degrees off for bright saturated colours; at equal saturation and brightness pure hues look more intense than mixed ones (Muth, "How to pick more beautiful colors", 2020).
9. Mixed rather than pure colours also avoid loaded meanings (intense red for danger, grass green for good) when the topic is uncertain (Muth, "How to find & create good color palettes", 2024).

### Saturation and lightness do most of the work

10. If a combination does not look right, change saturation and lightness before adding or changing a hue; the same hue at different saturation and lightness gives new colours, and a slight hue nudge improves it further (Muth, "How to pick more beautiful colors", 2020).
11. Avoid 100% saturation with 100% brightness: neon stresses readers, and highly saturated light colours do not convey serious, trustworthy or calm (Muth, "How to pick more beautiful colors", 2020, citing the 2017 paper "Affective Color in Visualization"). Lively palettes that work are less saturated or darker than neon.
12. Give neighbouring categories different lightness ("get it right in black and white"); separating same-lightness areas with white borders is the weaker fix. Picking categorical colours from a smooth light-to-dark gradient is a valid method (Muth, "How to pick more beautiful colors", 2020).
13. Make colours similarly "colourful": colours stand out by being darker, lighter, more saturated or purer, and usually only one or two should. Balance a lightness spread by desaturating the light colours and saturating the dark ones, or by choosing a less pure hue (Muth, "How to pick more beautiful colors", 2020).
14. Too little contrast with the background (pale, desaturated pastels on white) makes small marks hard to tell apart and the chart timid; raise saturation, darken, or both. Too much (very dark, saturated colours on white) is the opposite error; lighten and desaturate (Muth, "How to pick more beautiful colors", 2020).
15. Lower saturation reads as more professional, calm and serious; higher chroma reads as playful, exciting or disturbing. Choose saturation by how much attention the charts should claim: high contrast and saturation for social media or essential charts, low for "nice to have" charts so they sit level with the text, and easy-on-the-eye colours for dashboards people watch for hours (Muth, "Colors in data vis style guides", 2022).
16. Toning a palette down keeps its meaning when the convention is strong: a much softer stoplight palette still reads as good, fair, poor (Mintzer-Sweeney, "Fix my chart: donuts into bars", 2025), and pale, slightly hue-shifted colours carry fewer loaded associations for sensitive categories (Muth, "Colors for race, ethnicity, and world regions", 2024).

### Backgrounds and greys

17. Backgrounds should be desaturated and either very bright or very dark; no professional chart in a 2022 survey used a medium-bright background, and most bright backgrounds were warm. The safest choice is warm, very bright and desaturated (Muth, "What background color should your data vis have?", 2022).
18. In HSB terms: a light background needs at least 95% brightness and at most 7% saturation; a dark one at most 20% saturation and 10-25% brightness, never full black (Muth, "How to pick more beautiful colors", 2020). Learners use pure black; experienced designers use a dark grey that still reads as black (Muth, "Background color", 2022).
19. A tinted background narrows the usable palette: every data colour must be darker than it, and neutral grey looks off on it, so use a grey tinted towards the background (Muth, "Colors in data vis style guides", 2022).
20. Tint greys to match the palette: add yellow, orange or red for a warm palette (a sepia grey also reads as "historic" for past data), blue for a cold one, and keep the tint weak enough that the grey still reads as grey. Pure grey suits a neutral or cold palette (Muth, "Colors in data vis style guides", 2022; "What to consider when choosing colors", 2018).

### Brand colours

21. Logo colours may be too bright for small marks or too saturated for areas; darkening and desaturating them for charts is fine. If the logo colour cannot be used, match its "vibe" instead: a dark, muted brand should not get a neon chart palette (Muth, "Colors in data vis style guides", 2022). Category assignment of brand colours is in [categorical-palettes.md](categorical-palettes.md).
22. To learn which colours suit an organisation, audit its brand guide and published material with a colour picker, describe its style (businesslike cold, retro warm, pastel, neon), run a short workshop on what it stands for and which colours convey that, or gather images that feel right and find what they share (Muth, "Colors in data vis style guides", 2022).

### Where to find palettes

23. In order of effort: use the charting tool's defaults (most put a medium-dark blue first and orange second or third, a colour-blind-safe pair); use palettes made for data visualisation (ColorBrewer, though its colour-blind-safe qualitative sets stop at four colours; collections of themed palettes); pick from general palette sites with care; pick from well-made charts; pick from art, design and film stills (Muth, "How to find & create good color palettes", 2024; "Your friendly guide to colors", 2018).
24. When copying another designer's palette, ask them and credit them, or borrow the vibe instead of the hex codes (Muth, "How to find & create good color palettes", 2024).
25. Nature photos give natural-looking colours: landscapes for desaturated ones, tropical fish and sunsets for saturated ones. Automatic extraction from photos returns greyer colours than you perceive, so pick by eye (Muth, "How to find & create good color palettes", 2024; "Your friendly guide to colors", 2018).
26. Printed palette books are CMYK; their RGB equivalents look more saturated on screen (Muth, "How to find & create good color palettes", 2024).

### How to create a palette

27. Categorical generators exist (Colorgorical, Leonardo); colour-wheel generators (Adobe Color, Paletton) are a starting point, then switch to a custom harmony in HSB mode and tune saturation and brightness. Higher saturation and more varied brightness make colours easier to tell apart (Muth, "How to find & create good color palettes", 2024).
28. An LLM can draft a palette: state the count, the mood, equal visual importance, distinguishability at small sizes and a contrast floor such as 3:1 against white, then rerun for alternatives (Muth, "How to find & create good color palettes", 2024).
29. Random cyclers (Coolors, Colormind) work by locking colours you like and cycling the rest; they are a gamble without an understanding of lightness, saturation and hue (Muth, "How to find & create good color palettes", 2024; "Colors in data vis style guides", 2022).
30. Gradient picking: take a few colours from a generated gradient, starting bright and ending dark and saturated (or dark to a bright, saturated orange or sunflower yellow). Interpolate in OKLCH or LCH, not RGB, HSL or Lab; make sure the lightest colour still meets the contrast you need (Muth, "How to find & create good color palettes", 2024).
31. Lightness-first method: fix a distinct lightness per colour first (for six colours, OKLCH lightness 40, 48, 56, 64, 72 and 80%), lower the saturation a little with each step darker because darker colours draw more attention, then choose hues from what each lightness and saturation row offers (Muth, "How to find & create good color palettes", 2024).
32. To add a third colour to two, mix them: a one-step gradient between them gives a colour whose lightness, saturation and hue all sit in between (Muth, "How to find & create good color palettes", 2024).
33. To unify a palette, lay a low-opacity layer set to the "Hue" (or "Overlay") blend mode over it in an image editor; it pulls hues together while keeping lightness and saturation, so recheck distinguishability afterwards (Muth, "How to find & create good color palettes", 2024).
34. For shades of each palette hue: increase saturation (and shift hue slightly if needed) going darker, decrease saturation going lighter, use equal perceptual lightness steps (for example 15 units), and give dark hues more light steps than bright hues (Muth, "Colors in data vis style guides", 2022).
35. Each hue has its own darkest usable lightness before it turns to black: at 15% lightness a blue can keep over 70% saturation, a magenta only about 35% and a yellow-green about 20%. A sequential gradient from a palette colour should span a wide lightness range (Datawrapper's defaults average 69 points; the widest runs 14-98) and may shift hue towards the dark end to stay attractive (Muth, "Colors in data vis style guides", 2022).

### Test, show, then give it time

36. Test with Viz Palette (looks in real charts, CVD simulation, size-dependent distinguishability, name conflicts), Color Buddy (a lint for palette flaws), a colour-blindness simulator and a text contrast checker (Muth, "How to find & create good color palettes", 2024; "Your friendly guide to colors", 2018).
37. Show charts in the new colours to colleagues, future users and readers early, ideally with tasks; most people like saturated blues and cyans and dislike dark oranges (browns) and dark yellows (olives), so listen to majorities, not single dislikes (Muth, "Colors in data vis style guides", 2022).
38. Budget 20-60 minutes for a palette, not three, and look again with fresh eyes the next day (Muth, "How to find & create good color palettes", 2024).
39. Build an eye by analysing colours you like: eyedropper a painting or photo, capture colours from your surroundings and notice how desaturated most real colours are, and ask of any palette how saturated, how bright and how close in hue its colours are (Muth, "How to pick more beautiful colors", 2020).

### Colour pickers and colour spaces

40. Datawrapper's own picker works in LCH: lightness from near black to white, chroma relative to the chosen hue, and a hue strip that wraps round. Set lightness first, then find the hue (a medium-dark blue: set lightness, then pick blue; a pastel: high lightness, low chroma, then hue); some hues, such as yellow, appear only at high lightness (Datawrapper Docs, "How to pick colors", 2023).
41. Opacity can be added as two hex digits after a six-digit code: multiply 255 by the opacity fraction and convert to hex (80% gives CC; 95% gives F2) (Datawrapper Docs, "How to pick colors", 2023).
42. Tools Datawrapper recommends across the posts: Adobe Color and Paletton (wheel harmonies), Colorgorical and Leonardo (data-vis generators), ColorBrewer and CartoColor (ready palettes), the chroma.js palette helper (gradients with visible steps), an OKLCH picker and Gradient Generator (perceptual building), Rampensau and Poline (more generative control), Viz Palette and Color Buddy (checks), and Adobe Capture or an image eyedropper (sampling) (Muth, 2018-2024 posts above).

## Where the advice changed

- **Colour space.** The 2020 "beautiful colours" post states every number in HSB/HSV because common tools lack HCL, while noting HCL is closer to perception and already drives Datawrapper's picker. The 2022 style-guide post says for categorical colours the space hardly matters (HSL, HSV, HSB or HCL), with Oklab only for those going deep, yet builds shades in LCh. The June 2022 background post switches its analysis to OKLCH. The 2023 Docs describe the picker as LCH. The 2024 palettes post builds the structured method and gradients in OKLCH or LCH but still tweaks in Adobe Color's HSB mode. Follow the newest position: build and check in a perceptual space (OKLCH, or LCH), and treat the 2020 HSB thresholds (rules 7, 8, 11, 18) as rules of thumb to translate, not specifications.
- **Harmonies.** The 2020 post says to keep to complementary colours and neighbours and never use tetradic schemes. The 2022 style guide adds that a long report benefits from more hue variety than one brand hue. The 2024 post lists complementary, triad, square and compound generators as starting points before a custom tune. Follow 2024: any harmony may seed a palette, but the result is judged on saturation, lightness and equal importance, with few hues as the default.
- **Copying.** The 2018 and 2020 posts say there is no shame in stealing colours. The 2024 post adds: ask the designer and credit them. Follow 2024.
- **Backgrounds.** The 2020 HSB thresholds and the 2022 survey agree (desaturated, very bright or very dark, no pure black); 2022 adds the warm preference. No conflict.

## Against measured research

- **Character first: agrees.** "Change saturation and lightness before hue", "make colours equally colourful" and "less saturated reads as professional" all match Ellen Divers' finding, in the skill's character-first harmony section, that chroma and lightness predict response more than hue ([../../SKILL.md](../../SKILL.md), [../techniques/youre-wrong-about-color-harmony.md](../techniques/youre-wrong-about-color-harmony.md)).
- **Complementary harmony: clashes.** Rule 5 is a hue-first harmony move, which the skill rates as a weak standalone heuristic. Worse, a wheel tool's "complementary" is only as good as its wheel: many harmony wheels are painter's (RYB-style) wheels, whose opposites are not opposite in perceptual hue (check which wheel a tool such as Adobe Color or Paletton is using) ([../contemporary/color-theory-dogma-problem.md](../contemporary/color-theory-dogma-problem.md)). Datawrapper's advice still leads (few hues, neighbours plus one opposite), but compute any opposite in OKLCH (hue plus 180) and judge the result by eye.
- **Pure hues and HSB numbers: partly clashes.** The pure-hue and green rules are defined on the HSV wheel, whose degrees are not perceptually even and whose saturation is not chroma ([../contemporary/chroma-vs-saturation.md](../contemporary/chroma-vs-saturation.md)). The underlying point (sRGB gamut-corner colours at full saturation look harsh) survives; the 5-10 degree margin does not transfer to OKLCH as is.
- **Preference: agrees.** Liked blues and cyans, disliked browns and olives, is the same finding as [../contemporary/schloss-palmer-color-combinations.md](../contemporary/schloss-palmer-color-combinations.md).
- **Distinctness by eye versus by metric.** The 2022 "trust your eyes" stance conflicts with Ström's measured approach ([../techniques/strom-least-wrong-colors-simulated-annealing.md](../techniques/strom-least-wrong-colors-simulated-annealing.md)), which scores "nice" as distance to a reference palette and separation in CIEDE2000. Datawrapper's own testing step (Viz Palette, Color Buddy) closes most of the gap; do not skip it.

## Cross-references

- [categorical-palettes.md](categorical-palettes.md): counts, semantic colours, keys, brand colours as categories.
- [emphasis-and-grey.md](emphasis-and-grey.md): grey and desaturation as emphasis tools.
- [accessibility.md](accessibility.md): WCAG and APCA contrast, colour-blind checks.
- [scale-types.md](scale-types.md): gradients and their lightness ranges.
- [maps.md](maps.md): palettes on choropleth and locator maps.
- [dark-mode-and-print.md](dark-mode-and-print.md): dark backgrounds, which hues stay saturated when light or dark, CMYK.
- [../contemporary/understanding-color-blender-guru.md](../contemporary/understanding-color-blender-guru.md): the video the 2018 tool guide opens with; saturation and value first.
- [../techniques/rampensau-palette-generation.md](../techniques/rampensau-palette-generation.md), [../techniques/poline-esoteric-palette-generator.md](../techniques/poline-esoteric-palette-generator.md), [../techniques/coolors-co-not-generative.md](../techniques/coolors-co-not-generative.md): generators named in rules 29-30 and 42.
- [../techniques/color-buddy-palette-lint.md](../techniques/color-buddy-palette-lint.md): the palette lint Datawrapper recommends.
- [../techniques/image-color-extraction-tools.md](../techniques/image-color-extraction-tools.md): sampling palettes from images.
- [../contemporary/warm-cool-color-temperature.md](../contemporary/warm-cool-color-temperature.md): warm and cool, behind rules 6, 17 and 20.
