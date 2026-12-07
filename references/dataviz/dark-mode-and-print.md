# Dark mode and print: Datawrapper's advice

**Sources**

- [What to consider when choosing colors for data visualization](https://www.datawrapper.de/blog/colors), Lisa Charlotte Muth, 29 May 2018
- [How to pick more beautiful colors for your data visualizations](https://www.datawrapper.de/blog/beautifulcolors), Lisa Charlotte Muth, 4 September 2020
- [It's time for a more sophisticated color contrast check for data visualizations](https://www.datawrapper.de/blog/color-contrast-check-data-vis-wcag-apca), Lisa Charlotte Muth, 12 January 2022
- [New: Dark mode for all Datawrapper visualizations](https://www.datawrapper.de/blog/dark-mode-for-embedded-visualizations), Lisa Charlotte Muth, 26 January 2022
- [A detailed guide to colors in data vis style guides](https://www.datawrapper.de/blog/colors-for-data-vis-style-guides), Lisa Charlotte Muth, 30 March 2022
- [What background color should your data vis have?](https://www.datawrapper.de/blog/background-color-of-data-visualizations), Lisa Charlotte Muth, 30 June 2022
- [Fix my chart: Presidential approval ratings](https://www.datawrapper.de/blog/fix-my-chart-approval-ratings), Gregor Aisch, 25 March 2026
- [How to enable dark mode in embedded Datawrapper visualizations](https://www.datawrapper.de/docs/dark-mode-in-embedded-datawrapper-visualizations), Datawrapper Docs, last updated 17 August 2025
- [How to make articles with Datawrapper embeds print nicely](https://www.datawrapper.de/docs/how-to-make-articles-with-datawrapper-embeds-print-nicely), Datawrapper Docs, last updated 17 March 2025
- [How to download your visualization as a PDF](https://www.datawrapper.de/docs/how-to-download-your-chart-as-a-pdf), Datawrapper Docs, last updated 11 October 2021

## Why it's here

A palette is chosen against one background and one medium, then shipped onto others: a dark theme, a tinted brand background, paper. Datawrapper's advice says which backgrounds work at all, how colours must move when the background goes dark (keep each element's contrast, which means inverting lightness), and what changes in print (CMYK, black text). It is the data-vis layer over the skill's general theming and colour-management references.

## The advice

### Background colour generally

1. "Your background color should be desaturated, and either very bright or very dark." In a survey of professional and amateur charts, not one chart from the advanced organisations used a medium-bright background, because chart colours then cannot get enough lightness contrast against it (Muth, "Background color", 2022).
2. If unsure, choose a warm, very bright, desaturated background. Most bright professional backgrounds in the survey were warm (yellowish or orange-tinted) and low in saturation, because the background should recede rather than shout (Muth, "Background color", 2022).
3. Numbers for the two safe zones: a light background should not go below 95% lightness or above 7% saturation; a dark background should stay below 20% saturation and between 10% and 25% lightness. The post gives these as picker percentages without naming the colour model (Muth, "Beautiful colors", 2020).
4. Do not use pure black (`#000000`). Beginners use it; experienced designers use a dark grey that still reads as black but is less harsh (Muth, "Background color", 2022; Muth, "Beautiful colors", 2020).
5. Avoid bright, saturated background colours, and avoid a background whose hue is complementary to the data colours (red against green, orange against blue) (Muth, "Choosing colors", 2018).
6. A coloured background can be a strong brand signal, but it narrows the palette: every colour must stay darker than an already darker-than-white background, and every colour, including the greys, must harmonise with it. A neutral grey looks wrong on a pink background; a beige-tinted grey works (Muth, "Style guides", 2022).
7. The more saturated the background, the harder colour choice gets; colourful backgrounds also distract from the data (Muth, "Beautiful colors", 2020; Muth, "Background color", 2022).
8. Fit the data colours to a bright background in both directions: not so dark and saturated that they glare, not so pastel and desaturated that they fail to stand out. Fix weak colours by raising saturation, darkening, or both (Muth, "Beautiful colors", 2020).
9. Coloured background bands behind lines add a colour layer that competes with the lines. Remove the background and colour the lines instead (Aisch, "Approval ratings", 2026).

### Dark mode: when and how

1. Show dark charts only to readers who opted in through their system or browser setting, and only when the whole host page has a working dark mode. Otherwise leave the charts light (Muth, "Dark mode", 2022; Muth, "Style guides", 2022).
2. The conversion principle is constant contrast, not colour inversion: "the color contrast of each element against the background is always the same." Colours that are very dark on white become very bright on black, and the reverse. In effect lightness flips around the background while the element keeps its rank (Muth, "Dark mode", 2022).
3. The hierarchy carries over: minor elements such as axis ticks stay low-contrast (light grey on white, dark grey on black), and the most important elements keep the highest contrast (Muth, "Style guides", 2022). Every element converts: marks, gridlines, title, description, source, key, highlight ranges, table text, table heatmaps, annotations (Muth, "Dark mode", 2022).
4. Know where automatic conversion fails. Saturated dark blues and greens lose saturation when they are brightened and turn dull; a bright yellow on a light background becomes brown when darkened for a dark one (Muth, "Style guides", 2022).
5. Fix option 1, a separate dark palette: dark, saturated colours (blue, purple, red) on the light background, bright, saturated colours (yellow, green, orange) on the dark one (Muth, "Style guides", 2022).
6. Fix option 2, one palette for both modes: pick hues that stay saturated when dark and when bright (green and pink do), and test each colour by moving its lightness in an LCh picker (Muth, "Style guides", 2022).
7. Keep the original colours unchanged when they are neither very bright nor very dark (so conversion has nowhere to go), or when the exact colours carry meaning. Text still adapts to the dark background (Docs, "Dark mode", 2025).
8. Define dark mode at theme level, not per chart: a dark background, dark-mode text and gridline colours, and dark versions of each palette colour. A theme whose background is already dark needs no extra dark mode (Docs, "Dark mode", 2025; Muth, "Dark mode", 2022).
9. Colours written by hand into text (coloured title words, inline keys) are not converted automatically; give each a light-mode and a dark-mode version (Docs, "Dark mode", 2025). See [emphasis-and-grey.md](emphasis-and-grey.md) for colour in titles.
10. Embedded charts have a transparent background, and a browser may paint its own solid background behind them; declare the colour scheme on the embed or its container so host and chart agree, and let the host's own mode switch update the chart's mode (Docs, "Dark mode", 2025).
11. Preview every chart in dark mode and check that all elements stay readable before publishing (Muth, "Dark mode", 2022).

### Text and contrast on dark backgrounds

1. Light text on a dark background needs more contrast than dark text on light: "If you're designing visualizations with dark backgrounds, your text will need to be brighter in the future." (Muth, "Contrast check", 2022)
2. WCAG 2 misjudges contrast when the background is darker than about `#aaa`, and it is more lenient than APCA for dark greys on black. Check dark-mode text with APCA as well as WCAG 2 (Muth, "Contrast check", 2022). APCA levels the post uses: about 45 for large text only, 60 as the minimum for normal text, 75 for long text (Muth, "Contrast check", 2022). Details: [accessibility.md](accessibility.md).
3. Screens and projectors are not neutral either: old monitors, poor projector settings and high-contrast browser extensions (one has more than 600,000 users) make bright colours brighter and dark colours darker (Muth, "Style guides", 2022).

### Print

1. Professional print usually means CMYK, and not every screen colour can be printed: bright colours in particular shift. Plan for colour shifts and knock-outs (Muth, "Style guides", 2022).
2. Text: advice like "Use gray for text" may not apply in print; "it's often safest to print text in black." (Muth, "Style guides", 2022)
3. Show the palette and sample charts to professional printers or print designers and ask their opinion before fixing it (Muth, "Style guides", 2022).
4. Know the worst case for your medium: poor newsprint, slides, PDFs that readers print in black and white (Muth, "Style guides", 2022). For black-and-white output, a palette must separate by lightness; a gradient should still read in black and white (Muth, "Choosing colors", 2018).
5. Export in CMYK when the chart will be printed (a magazine, for example) and in RGB for anything read on screen, including downloadable reports and slides (Docs, "PDF download", 2021).
6. Printed charts cannot be recoloured later. In a palette redesign they need no update; charts still read on screen may (Muth, "Style guides", 2022).

### Exporting

1. PDF export is vector: it scales without pixelation and can be finished in a vector editor. PNG suits content management systems, where PDFs embed poorly (Docs, "PDF download", 2021).
2. Raising the scale factor does not enlarge text; output size and scale factor together decide how large text is relative to the chart. Sizes can be set in inches, millimetres or pixels (Docs, "PDF download", 2021).
3. Printing a web page from the browser drops display features of embedded interactive charts, such as background colours and labels. Provide a static fallback image for each chart, hidden on screen and shown in print styles, with the interactive embed hidden in print (Docs, "Print nicely", 2025).

## Where the advice changed

- **Backgrounds.** 2018 says only to avoid bright background colours and complementary hues. 2020 adds numeric zones (light: at least 95% lightness, at most 7% saturation; dark: under 20% saturation, 10-25% lightness, no pure black). The June 2022 survey post gives the rule as desaturated and very bright or very dark, preferring warm and very bright. The 2022 post is the one to follow; the 2020 numbers agree with it and serve as its thresholds.
- **Dark mode.** The January 2022 launch post presents constant-contrast conversion as the whole answer. The March 2022 style-guides post names its failures (dull dark blues and greens, brown yellows) and adds a separate dark palette or a both-modes palette. The 2025 docs add keeping the original colours when they carry meaning. Follow the newest: automatic constant-contrast conversion by default, a separate or tuned palette where it fails, unchanged colours where exact colours matter.
- **Grey text.** The 2018 post sets 2.5:1 (large) and 4:1 (small) and treats text the same on any background. The January 2022 contrast post says light text on dark needs more and that WCAG 2 misjudges dark backgrounds. The March 2022 style-guides post says grey text may not suit print and black is safest. The September 2022 text post (start all text grey, then promote) does not discuss print, so it does not remove that caveat. Follow: grey secondary text on screen, checked with APCA on dark backgrounds; black text in professional print.

## Against measured research

- **Saturation in dark mode.** [ui-design.md](../contemporary/colorandcontrast/ui-design.md) says less saturated tones may suit dark mode better and strain the eyes less. Datawrapper's dark-palette option goes the other way for data marks: bright, saturated yellows, greens and oranges on dark. They agree for the background itself (under 20% saturation). This is a clash for marks; Datawrapper leads for chart colours, while large UI surfaces around the chart can follow the UI advice.
- **Polarity.** [apca-myndex-contrast.md](../techniques/apca-myndex-contrast.md) measures that light-on-dark needs more contrast than dark-on-light at the same size. Datawrapper's 2022 contrast post agrees. Its dark-mode algorithm keeps contrast "the same" without naming the metric; if that metric is symmetric like WCAG 2, converted text and thin marks will be weaker on dark than on light by APCA's measure. Check converted text with APCA rather than trusting the conversion.
- **Lightness corridor.** [color-weight-lightness-hierarchy.md](../techniques/color-weight-lightness-hierarchy.md) puts the background ("field") at the far end of the lightness range and keeps tones inside OKLab L 0.12-0.94, away from pure black and white. That agrees with "very bright or very dark, never pure black" and with the 10-25% dark zone, though the two use different lightness scales, so convert before comparing numbers.
- **60-30-10.** The rule in `SKILL.md` makes the dominant colour the weak, desaturated one. A desaturated background as the dominant area agrees with it.
- **Print conversion.** [icc-profile-color-management.md](../techniques/icc-profile-color-management.md) covers rendering intents and soft proofing; Datawrapper only says to expect shifts and ask a printer. No clash: the ICC note supplies the how.

## Cross-references

- [emphasis-and-grey.md](emphasis-and-grey.md): which greys to define, grey text, colour in titles (which needs its own dark-mode colours).
- [accessibility.md](accessibility.md): WCAG 2 and APCA targets, colour-blind checks.
- [beautiful-colours.md](beautiful-colours.md): saturation and lightness tuning against the background.
- [categorical-palettes.md](categorical-palettes.md): palettes that must also work in dark mode.
- [scale-types.md](scale-types.md) and [maps.md](maps.md): which end of a sequential scale is "more" flips with the background (darker means more only on a light background).
- [ui-design.md](../contemporary/colorandcontrast/ui-design.md): light and dark mode in interfaces.
- [apca-myndex-contrast.md](../techniques/apca-myndex-contrast.md): polarity-sensitive contrast.
- [icc-profile-color-management.md](../techniques/icc-profile-color-management.md): CMYK conversion and proofing.
- [color-weight-lightness-hierarchy.md](../techniques/color-weight-lightness-hierarchy.md): background at the end of a lightness hierarchy.
