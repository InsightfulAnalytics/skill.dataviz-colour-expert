# Accessibility: Datawrapper's advice

**Sources**

- [How your colorblind and colorweak readers see your colors](https://www.datawrapper.de/blog/colorblindness-part1), Lisa Charlotte Muth, 17 Jun 2020
- [What to consider when visualizing data for colorblind readers](https://www.datawrapper.de/blog/colorblindness-part2), Lisa Charlotte Muth, 23 Jun 2020
- [What's it like to be colorblind](https://www.datawrapper.de/blog/colorblindness-part3), Lisa Charlotte Muth, 30 Jun 2020
- [Datawrapper now checks your colors, so you don't have to](https://www.datawrapper.de/blog/colorblind-check), Gregor Aisch, 5 Feb 2018
- [It's time for a more sophisticated color contrast check for data visualizations](https://www.datawrapper.de/blog/color-contrast-check-data-vis-wcag-apca), Lisa Charlotte Muth, 12 Jan 2022
- [How to use Datawrapper's automatic colorblind check](https://www.datawrapper.de/docs/automatic-colorblind-check), Datawrapper Docs, last updated 11 Sep 2026
- [How we make sure our charts, maps and tables are accessible](https://www.datawrapper.de/docs/how-we-make-sure-our-charts-maps-and-tables-are-accessible), Datawrapper Docs, last updated 8 Oct 2026
- [How to write good alternative descriptions for your data visualization](https://www.datawrapper.de/docs/how-to-write-good-alternative-descriptions-for-your-data-visualization), Datawrapper Docs, last updated 31 Mar 2021
- [What to consider when creating waterfall charts](https://www.datawrapper.de/blog/waterfall-charts-guide), Lisa Charlotte Muth, 23 Jul 2026
- [What to consider when choosing colors for data visualization](https://www.datawrapper.de/blog/colors), Lisa Charlotte Muth, 29 May 2018
- [Your friendly guide to colors in data visualisation](https://www.datawrapper.de/blog/colorguide), Lisa Charlotte Muth, 31 Jul 2018 (edited Aug 2019)
- [What to consider when using text in data visualizations](https://www.datawrapper.de/blog/text-in-data-visualizations), Lisa Charlotte Muth, 28 Sep 2022
- [Remind readers of the colors in your data visualization](https://www.datawrapper.de/blog/remind-readers-of-colors-in-data-vis), Lisa Charlotte Muth, 11 Oct 2023

## Why it's here

Colour-vision deficiency and low contrast are the two ways a chart's colours stop working for a sizeable share of readers, and data colours fail differently from UI text: marks sit side by side, are small or thin, and are matched to a legend. Datawrapper's three-part colour-blindness series, its automatic check and its APCA post are the most practical chart-specific treatment, so they set this skill's accessibility rules for data visualisation.

## The advice

### Who is affected

1. About 8% of men and 0.5% of women of European descent have some red-green deficiency (about 1 in 12 men, 1 in 200 women); among men of Asian descent it is about 4-5%. Of 500 readers, about 24 may struggle with a chart. Sources disagree on per-type figures, so treat them as approximate (Muth, "How your colorblind readers see your colors", 2020; Docs, "Automatic colorblind check", 2026).
2. Most affected readers are colour-weak (protanomaly, deuteranomaly, tritanomaly: about 6-7% of men), seeing colours washed out but mostly distinct; fewer are colour-blind (protanopia and deuteranopia about 1% of men each, tritanopia under 1%, about 2-3% of men in all). Achromatopsia (no colour) is very rare (Muth, "How your colorblind readers see your colors", 2020; Docs, "Automatic colorblind check", 2026).
3. Green-blindness is the commonest type; most of the ten readers interviewed for the series had it (Muth, "What's it like to be colorblind", 2020).
4. For red- and green-blind readers red does not signal danger or urgency, so a red alert colour loses its meaning (Muth, "How your colorblind readers see your colors", 2020).

### Which colour pairs fail

5. Red, green and brown of equal lightness collapse for red- and green-blind readers whatever their saturation; orange and green collapse too (Muth, "How your colorblind readers see your colors", 2020; Aisch, "Datawrapper now checks your colors", 2018).
6. Light green and pink collapse, and greys take on a pink tint for green-blind readers, so pink, turquoise and grey can merge. A colour placed on or beside a grey of the same lightness disappears; coloured marks over grey gridlines may not stand out (Muth, "How your colorblind readers see your colors", 2020; Docs, "Automatic colorblind check", 2026).
7. Red-purple looks blue to red- and green-blind readers at any lightness, so blue and purple are a poor pair; yellow and pink of equal brightness get flagged; blue and green merge for the rare blue-blind reader (Muth, "How your colorblind readers see your colors", 2020; Aisch, "Datawrapper now checks your colors", 2018).
8. Readers name the worst offenders: traffic-light red, yellow and green indicators (one reader put them behind over 90% of the charts he cannot read), tiny legend swatches, pastel and desaturated colours, 8 pt text, and multi-hue sequential ramps (one reader found about 80% of ColorBrewer's multi-hue ramps indistinguishable) (Muth, "What's it like to be colorblind", 2020).
9. Aisch's review of about 1,200 published charts and maps found about 9% used problem colours, and about 1 in 3 stacked column charts (Aisch, "Datawrapper now checks your colors", 2018).

### How to fix colours

10. Vary lightness first. Any hues work if each pair differs enough in lightness; "make sure the colors vary enough in brightness" is the fix the automatic check asks for (Aisch, "Datawrapper now checks your colors", 2018; Docs, "Automatic colorblind check", 2026).
11. Blue is the safest hue: red- and green-blind readers see it much as everyone else does. For a second colour pair blue with orange or red; simulated, that reads as blue and olive (red-blind), blue and orange (green-blind) and teal and pink (blue-blind) (Muth, "Visualizing data for colorblind readers", 2020).
12. Do not pair green with orange or red, green with a blue of the same lightness, or hue neighbours such as blue and purple; complementary pairs survive better (Muth, "Visualizing data for colorblind readers", 2020).
13. Yellow is light enough to contrast with most other primaries; light red text, by contrast, nearly vanishes for red-blind readers (Muth, "Visualizing data for colorblind readers", 2020).
14. Muth's own colour-blind-safe palette is cool against warm: blues #084A96, #586DA6, #8591C8, #B4BAEA and olive-yellows #948B63, #CFB93D, #FAE159. Any blue of the same hue and lightness can be swapped in. Okabe-Ito is the widely cited alternative, though some of its pairs are too close for thin lines (Muth, "Visualizing data for colorblind readers", 2020).
15. For good/bad pairs, give red and green clearly different lightness (they then read as a darker and a lighter olive or orange). In waterfall charts keep three colours only and use lime green with dark red, or teal with red, rather than equal-lightness red and green (Muth, "Visualizing data for colorblind readers", 2020; Muth, "Waterfall charts", 2026).
16. In diverging map palettes darkening one end is not enough: avoid red-green, orange-green, blue-green and yellow-pink gradients altogether. In Aisch's example, shifting the green part of the way towards blue fixed it (Aisch, "Datawrapper now checks your colors", 2018; Docs, "Automatic colorblind check", 2026).
17. For sequential data, readers recommend single-hue ramps or yellow-blue and viridis-style ramps over subtle multi-hue ramps (Muth, "What's it like to be colorblind", 2020).
18. Use fewer colours. Colour only the one or two values that carry the point and grey or group the rest; one reader tunes out once a chart has more than 3 or 4 colours with no other cue. Prefer chart types that rely less on colour, such as directly labelled bars (Muth, "Visualizing data for colorblind readers", 2020).

### Do not rely on colour alone

19. Simulation is approximate; "The only bulletproof solution is to encode your data with a second visual variable: position, shape, patterns." Double-encode whenever lightness contrast is impossible, for example with fixed brand colours (Muth, "Visualizing data for colorblind readers", 2020).
20. Second channels by chart: symbols such as check marks in tables; non-circle shapes in scatterplots, three or four at most (more look like confetti); dashed or dotted lines, or one thick and one thin line, for lines of similar brightness; patterns over choropleth fills. Patterns change perceived brightness, so check the result again (Muth, "Visualizing data for colorblind readers", 2020).
21. Replace colour keys with direct labels on line, area and pie charts; matching a tiny legend swatch to the chart is the difficulty colour-blind readers name first. Put value labels on every column where values must be read, as in waterfall charts (Muth, "Visualizing data for colorblind readers", 2020; Muth, "What's it like to be colorblind", 2020; Muth, "Waterfall charts", 2026).
22. On the web, let hover do the matching: hovering a key highlights its marks, hovering a mark highlights same-colour marks and the key, and tooltips name the category (Muth, "Visualizing data for colorblind readers", 2020).
23. Repeat each colour-category link in the title, annotations, tooltips and surrounding text, so readers are not left to decode colour alone (Muth, "Remind readers of the colors", 2023).

### How to check

24. Simulate red-blindness and green-blindness separately, because each greys colours differently, then blue-blindness. Tools named: Datawrapper's built-in simulator, Coblis, Color Oracle, Sim Daltonism, Chrome DevTools "Emulate vision deficiencies", Firefox's Accessibility Inspector, and Viz Palette, which also shows colours on thin lines and large areas (Muth, "How your colorblind readers see your colors", 2020; Muth, "Visualizing data for colorblind readers", 2020; Muth, "Friendly guide to colors", 2018).
25. Datawrapper's check compares every pair of colours in a chart or map and flags a pair that is easy to tell apart with normal vision but hard in a simulation; a warning sign appears on the simulation's button (deuteranopia, protanopia, tritanopia, achromatopsia). No numeric threshold is published (Aisch, "Datawrapper now checks your colors", 2018; Docs, "Automatic colorblind check", 2026).
26. Greyscale test: "Get it right in black & white." If the chart is still readable printed on a black-and-white printer, colour-blind readers can read it (Muth, "Visualizing data for colorblind readers", 2020; Muth, "What's it like to be colorblind", 2020).
27. Simulators are approximations: ask colour-blind colleagues or forums to look, and check most carefully when every reader must get the message (Muth, "Visualizing data for colorblind readers", 2020; Muth, "What's it like to be colorblind", 2020).

### Contrast for text

28. Meet WCAG 2 where it is required: 4.5:1 for normal text, 3:1 for large text, and 2:1 fails. "Comply with them if you must", but test with APCA too, ignoring the sign of its score (Muth, "A more sophisticated color contrast check", 2022).
29. Datawrapper's APCA guide marks: 45 for large text only (about WCAG 3:1); 60 as the minimum for any normal-size text (about 4.5:1); 75 for long reading text (about 7:1). APCA also weighs size and weight: 14px text needs bold (700), 36px text can be light (300) (Muth, "A more sophisticated color contrast check", 2022).
30. On light backgrounds APCA allows lighter greys: #888888 on white is 3.5:1 in WCAG 2 (fails AA) but 63 in APCA, which Muth accepts for footer and source text. On dark backgrounds APCA asks for brighter text than WCAG, which over-rates dark greys and is unreliable once the background is darker than about #aaa (Muth, "A more sophisticated color contrast check", 2022).
31. Build text hierarchy with contrast: start all text small, thin and grey, then raise only what matters; the most important text gets the highest contrast, body text is near black, and labels use two clearly different levels such as 12px grey and 14px black (Muth, "Text in data visualizations", 2022).
32. Tools named: the APCA calculator (now apcacontrast.com), Chrome and Edge DevTools, Huetone, Accessible Palette, and WebAIM's checker for WCAG 2; Color Review reports which text sizes a text-on-colour pair passes (Muth, "A more sophisticated color contrast check", 2022; Muth, "Friendly guide to colors", 2018).

### Text on coloured backgrounds

33. A category colour that works for bars often fails as thin letters: make the text a little darker than the category colour, or set the colour behind the text as a small background chip (about 3px side padding) (Muth, "Remind readers of the colors", 2023).
34. Use white labels on dark fills in stacked bars, heatmaps and choropleths; Datawrapper does this automatically, darkens label colours that are too light to read, and adds a subtle shadow to text that may land on varying backgrounds (Docs, "How we make sure ... accessible", 2026).
35. Where text crosses gridlines or other marks, give it an outline in the chart's background colour (Muth, "Text in data visualizations", 2022).
36. Avoid blue text where blue is also a category colour, because readers may take it for a link (Muth, "Remind readers of the colors", 2023).

### Contrast for marks

37. The sources set no contrast ratio for marks against the background or against each other, and do not mention WCAG's non-text criterion. For marks the rule is lightness difference between every pair (rule 10), including against greys, plus a second channel (rules 19-21). The 2018 post adds: avoid bright colours for backgrounds (Muth, "Choosing colors for data visualization", 2018).

### Alt text, where colour is involved

38. Datawrapper's alt-text guide says nothing about colour. Its formula is chart type, type of data and the reason for including the chart; without alt text the screen-reader fallback reads the chart type, axes, category legends and annotations (Docs, "Alternative descriptions", 2021; Docs, "How we make sure ... accessible", 2026). It follows (an inference, not stated) that the description should name what the colours encode, such as the highlighted series, rather than the colours themselves.

## Where the advice changed

- **Contrast thresholds.** The 2018 colours post asks only that contrast be "high enough", with a ratio of at least 2.5 for big text and 4 for small text, both below WCAG 2 AA's 3:1 and 4.5:1 (Muth, "Choosing colors for data visualization", 2018). The 2022 post calls WCAG 2's contrast maths flawed (it ignores perception, size and polarity), says to comply with WCAG 4.5:1 and 3:1 where required and to test with APCA as well, which lets lighter greys pass on light backgrounds but asks for brighter text on dark ones (Muth, "A more sophisticated color contrast check", 2022). **Follow 2022**: WCAG 2 AA as the floor, APCA as the second check; drop the 2.5 and 4 figures.
- **Orange and blue.** The 2018 post lists orange with blue, like red with green, as complementary hues to avoid; the 2020 series makes blue with orange or red the safest colour-blind pair. The 2018 line sits in a paragraph on text against backgrounds. **Follow 2020** for data colours; read the 2018 line as "do not set orange text on blue".
- **Fixing flagged colours.** The 2018 launch post and the 2026 docs both stop at "vary brightness". The 2020 series adds that only a second channel is bulletproof. **Follow 2020**: lightness first, then double-encode wherever the chart must work for everyone.
- **Red and green for gain and loss.** The 2020 series says not to pair green with red; the 2026 waterfall guide keeps the green/red convention but shifts it to lime with dark red, or teal with red, and adds value labels. **Follow 2026** where readers expect the convention: keep the hue roles, separate lightness, label values.

## Against measured research

- **Orange-blue: agree.** The opponent-process note explains why blue with orange survives both red-green and yellow-blue loss (it spans both opponent axes), the same pair Datawrapper's simulations land on ([opponent-process-color-blindness.md](../contemporary/opponent-process-color-blindness.md)). Prevalence (8% of men, 0.5% of women) matches [colorandcontrast/accessibility.md](../contemporary/colorandcontrast/accessibility.md).
- **Simulators: agree.** Color & Contrast warns that simulators imply a fixed experience while colour-weak readers vary, so they can mark unsafe colours safe; Datawrapper also calls them approximations and adds testing with colour-blind readers.
- **Greyscale test: partial clash.** Datawrapper treats passing in black and white as enough for colour-blind readers; the skill's SKILL.md ("Legibility = lightness variation") calls greyscale a sanity check for lightness separation, not an accessibility proof, since contrast, size, polarity and CVD still need checking. Use the greyscale test for CVD separation of marks, and still check text contrast by number.
- **APCA thresholds: clash.** Datawrapper's 2022 equivalences (Lc 45 about 3:1, Lc 60 about 4.5:1 and the minimum for normal text, Lc 75 about 7:1) are looser than the skill's APCA reference, where Bridge-PCA puts 3:1 at Lc 58, 4.5:1 at Lc 72 and 7:1 at Lc 85, and the Bronze table sets Lc 75 as the body-text minimum, Lc 60 only for text above about 24px and Lc 90 as preferred ([apca-myndex-contrast.md](../techniques/apca-myndex-contrast.md)). Under that table, #888888 on white (Lc 63) is too light for a 12px footer. Datawrapper's position leads here for small chart furniture such as sources and notes; for running text use Lc 75 or more, where both agree. Note also that APCA has changed since 2022, so recompute scores in a current calculator.
- **"APCA is stricter": no real clash.** SKILL.md's key numbers show fewer colour pairs pass APCA 60 (7.33%) than WCAG 4.5:1 (11.98%) ([accessible-color-combinations-count.md](../contemporary/accessible-color-combinations-count.md)). Datawrapper's "lighter greys pass" is the light-background case; the strictness falls mainly on dark backgrounds and on chromatic pairs, which Datawrapper also says.
- **Border trick: gap, not clash.** SKILL.md's chart rule (WCAG's 3:1 for adjacent non-text elements, met by bordering each mark and testing fill against border, after Ström: [strom-least-wrong-colors-simulated-annealing.md](../techniques/strom-least-wrong-colors-simulated-annealing.md)) has no counterpart in Datawrapper, which relies on lightness difference and double encoding. The two combine: separate fills by lightness, and where a formal 3:1 for marks is required, add the border.

## Cross-references

- [scale-types.md](scale-types.md): lightness-led sequential and diverging ramps, which carry most of the CVD fix.
- [categorical-palettes.md](categorical-palettes.md): palette size and hue choice; the colour-blind-safe palette above.
- [emphasis-and-grey.md](emphasis-and-grey.md): colouring only the key values, and grey of equal lightness as a CVD trap.
- [maps.md](maps.md): diverging map palettes and pattern overlays.
- [dark-mode-and-print.md](dark-mode-and-print.md): text contrast on dark backgrounds, where APCA is stricter.
- [beautiful-colours.md](beautiful-colours.md): palette checking tools.
- [../contemporary/colorandcontrast/accessibility.md](../contemporary/colorandcontrast/accessibility.md), [../contemporary/opponent-process-color-blindness.md](../contemporary/opponent-process-color-blindness.md), [../techniques/apca-myndex-contrast.md](../techniques/apca-myndex-contrast.md), [../techniques/strom-least-wrong-colors-simulated-annealing.md](../techniques/strom-least-wrong-colors-simulated-annealing.md), [../contemporary/accessible-color-combinations-count.md](../contemporary/accessible-color-combinations-count.md).
- SKILL.md, "Accessibility: Key Numbers" and "Legibility = lightness variation" ([../../SKILL.md](../../SKILL.md)).
