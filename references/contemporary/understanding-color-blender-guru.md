# Understanding Color: Blender Guru (Andrew Price, 2014)

**Source:** [YouTube: "Understanding Color"](https://www.youtube.com/watch?v=Qj1FK8n7WgY) (23 min, 27 February 2014)
**Author:** Andrew Price, on his Blender Guru channel.
**Format:** narrated slides of paintings and 3D renders, no presenter on screen. These are notes from the captions and the slides, not a transcript.

## Why It's Here

This is the colour primer a generation of 3D artists and illustrators learned from. It is a clear example of the tidy model: saturation and value come first, then six hue harmonies picked off a 12-hue painter's wheel. Its first half holds up and matches the skill's character-first advice. Its second half is the RYB harmony canon that the skill corrects (see "Where it breaks"). Its most useful point is about proportion. One colour dominates, it is the weaker or more desaturated one, and the saturated colour comes in small splashes. A 60-30-10 split alone does not say which colour should take the 60.

## The Argument, Condensed

**1. Why colour matters (0:32).** Colour steers the eye, tells the story and sets the mood. Used badly it leaves viewers "lost, nauseous or even irritated". In CG it is the biggest giveaway that a render is fake.

**2. Saturation and value, not hue, make colour work look good or ugly (1:38-7:30).**
- Saturation is "the intensity of the color" and value is "the brightness/darkness of the color". Pure red at full saturation is "really hard to look at". At 20% saturation the same hue becomes a fleshy pink, and at 20% value a muddy brown. One raw colour gives a whole range of shades. Alfred Stevens' *Portrait of Mrs. Howe* is painted, he believes, from red with white and black alone.
- The colours we learn first (pure red, blue, yellow) look ugly when used raw. The cause is their saturation and value, not their hues.
- Saturation is "the biggest offender" in CG. Saturated colour everywhere looks fake and gives the eye "nowhere to rest".
- He lists the deliberate uses of saturation:
  - guiding the eye along a path (Parrish, *Salt Caravan at the Dead Sea*);
  - making one element memorable (Monet, *Wild Poppies*);
  - marking the subject of a story (Copley, *The Tribute Money*: Jesus in red);
  - signalling the unreal in cartoons;
  - setting mood. The opening of Pixar's *Up* runs vibrant through the happy years, then desaturated in grief. *The Incredibles*, *The Matrix* and *Call of Duty* use desaturation the same way.
- The slide "in a nutshell": don't overdo it; use it to guide the viewer, tell the story, change the mood and draw attention.
- From the summary slide: "Use values of high contrast to draw attention."

**3. Six harmonies on a 12-hue wheel (7:30-21:15).** The wheel is the painter's RYB circle: red sits opposite green, and red, yellow and blue sit 120 degrees apart. Each segment runs from a dark saturated rim to a pale centre.

| Scheme | Wheel placement | His verdict |
| --- | --- | --- |
| Monochromatic | one hue, its full value and saturation range | easiest; puts the focus on detail, value and story; "striking atmospheric effect" |
| Analogous | three neighbours, about a quarter of the wheel | easy on the eyes, peaceful, "seen in nature" |
| Triadic | three hues 120 degrees apart | "one of the hardest to pull off"; playful, suits cartoons and surreal scenes |
| Complementary | two opposite hues | the most popular scheme; warm against cool is built in |
| Split complementary | one hue plus the two beside its opposite | more freedom than complementary; "lively, joyous" |
| Double complementary (tetradic) | two opposite pairs | "hard, but pleasing" |

**4. Proportion, the point "a lot of people don't mention" (11:39).**
- Never split a complementary pair 50/50, and never use a tetradic set at 25% each ("just chaos").
- One colour predominates. It is generally the weaker one, often desaturated, and the other comes in saturated splashes. His examples: Dicksee's *Chivalry*, mostly green with a red shawl and red hair; Kuwasseg's *Fisherfolk at Sunrise*, almost all yellow with a little violet; a *Game of Thrones* portrait, mostly yellow-orange with a subtle blue rim light.
- With four colours, keep one pair in the foreground and the other in the background, rather than mixing all four in one area.
- Even a highly saturated split-complementary scheme keeps large areas that are dark and desaturated.

**5. Closing (21:59).** Don't stress: an eye for colour takes practice. In 3D, shading and bounce light can upset a planned scheme.

## Where it breaks

- **The wheel.** Every harmony on the slides is placed on the RYB painter's wheel. On a perceptual hue circle (OKLCH), red's opposite is cyan, not green, and green's opposite is magenta. So "complementary red and green" is a convention of that wheel, not a measurement. Compute any partner from the actual colour: OKLCH hue plus 180 for the complement, plus or minus 150 for a split, plus 120 and 240 for a triad, and within about 30 either side for analogous. Then check the result by eye, because equal hue angles do not give equal perceptual weight. See [color-theory-dogma-problem.md](color-theory-dogma-problem.md) and the skill's "Hue-first harmony is a weak standalone heuristic".
- **Harmony as the goal.** The video treats the six schemes as the route to pleasing colour. The skill's evidence (Ellen Divers; Schloss and Palmer) says chroma and lightness predict the response more than the hue interval. The first half of the video says the same thing, and that half is the stronger one.
- **Saturation, chroma and value.** "Saturation" and "value" here are HSV-style artist terms. In OKLCH the controls are chroma and lightness, and the same "20% saturation" means different things at different hues. See [chroma-vs-saturation.md](chroma-vs-saturation.md).
- **What it does not cover:** colour-vision deficiency, contrast ratios, perceptual uniformity, and data palettes (sequential, diverging, categorical).

## Cross-references

- [colour-in-storytelling-lewis-bond.md](colour-in-storytelling-lewis-bond.md): the same "one saturated outlier is a focal point" device, and saturation as a transition (*Blue Is the Warmest Colour*), from film.
- [color-theory-dogma-problem.md](color-theory-dogma-problem.md): why the 12-hue RYB wheel misplaces complements.
- The skill's "The 60-30-10 rule": this video adds which colour takes the 60.
