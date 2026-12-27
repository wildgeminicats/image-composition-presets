# Kirakira composition presets v5.3

**English** · [日本語](kirakira_parameter_set.ja.md) · [Quick start](README.md)

Version 5.3.0 · 2026-12-26

Use these presets to compose original illustrations of adults. Do not use them to sexualize minors or anyone who appears underage, or to replicate specific works, characters or costumes.

## Shared settings

- Use a portrait 3:4 canvas with one adult subject on the vertical centerline, slightly below center.
- For white backgrounds, leave 35–65% of the canvas empty. Place one large ring, triangle or diamond behind the subject.
- Use fine drafting lines, concentric circles, orbital paths, targeting crosses, small diamonds and dots.
- Keep the area around the face brightest. Place sparkles away from the face, larger and more numerous near the focal point, smaller and sparser at the edges.
- The shared palette includes white, indigo, sky blue, cyan, blue-gray and black. Choose one accent from gold, red, violet or yellow-green. Follow the individual preset where it gives a more specific palette or layout.
- Motifs include rings, crescent moons, four-pointed cross-shaped glints, orbital paths, butterflies, roses, stained glass and silhouettes of castles and cats. Keep the glints distinct from six-pointed stars.
- Avoid text, signatures, logos, red cross emblems, photographic backgrounds, multiple subjects and excessive green or yellow.

For A, C and E, use the preset-specific Direction block instead of the generic drafting-line direction. Preset-specific layout, focal treatment and palette take precedence over shared settings. For B and D, retain the v5.2 shared direction and their existing exceptions.

Replace `{subject}` with an English description of the adult subject. For preset A, replace `{dress_color}` with a color, using black by default.

## A_stained_glass_jewel · Stained glass and jewels

- **Composition** — Fill the frame with an upper-body portrait against stained glass, butterflies, roses and specks of light.
- **Scale** — 70–95% of image height.
- **Palette** — Deep blue, violet and cyan. Start with a black dress, or choose white, navy or deep violet to suit the subject. Use vivid cyan eyes unless the subject specifies another color.

`{subject}, upper body, {dress_color} gothic dress with lace, dense stained-glass background, luminous blue butterflies and roses, jewel-like sparkles, deep indigo and violet palette, intricate details filling the entire frame, radiant backlight, rim light outlining the silhouette and hair, volumetric light rays, colored caustics from the stained glass, chandelier-like bokeh in the background, glitter tulle and pearl beading on the dress, crystal tiara, large eyes with a round highlight and a cross-shaped glint, fine glowing stray strands, sparkles kept away from the face`

**Direction (v5.3; tested wording)**

```text
Keep one focal idea; props support it. Keep the area around the face brightest locally, and keep sparkles away from the face, larger and more numerous near the focal point, smaller and sparser at the edges.
Keep the facial planes clear and smoothly shaded, with no decorative fragments crossing the eyes or mouth. Concentrate crisp jewel glints at a few attached ornaments; let smaller, lower-contrast repetitions recede behind the silhouette. Separate a broad foreground shape, the readable upper-body silhouette and the finer background lattice. Let the main cool light establish one consistent rim-light direction; place highlights only on surfaces facing it.
```

Keep the 70–95% scale, full-frame density, cool palette and one accent. Do not introduce rainbow or prismatic effects (the existing D-only exception is unchanged); keep stained-glass reflections within the prescribed palette. This latter restriction restates the existing rule, not a separate trial result.

**Optional derivative:** [A · Jewel concentration / matte tulle (v1.0.0)](variants/A_jewel_matte_tulle.md). Select this instead of the glitter-tulle clause when crisp jewel reflections and subdued fabric sheen are intended. Original A remains the default.

## B_white_geometry · Geometric drawing on white

- **Composition** — Center a large ring or triangle on the vertical axis. Place a small silhouette inside it or just below it. Suspend fine lines and small geometric symbols above and below.
- **Scale** — 25–55% of image height.
- **Palette** — 70% white, 25% indigo or blue-gray and 5% accent. These percentages describe color coverage, independently of the empty area.
- Omit glow, shafts of light and bokeh to keep the white space clear.

`{subject} as a small elegant silhouette on the central vertical axis, vast white negative space, one huge thin circular ring behind the subject, sacred geometry diagram, fine technical linework, orbital lines, tiny diamonds and dots, crescent moon, indigo and azure-blue gradient, minimalist poster composition, lots of empty space at the top and bottom, delicate, quiet, ethereal, a few four-pointed cross-shaped glints placed only on the orbital lines`

## C_diagonal_slash · Diagonal eye detail

- **Composition** — Reveal the face and eyes only through a diagonal band across white space. Scatter small shards along its edges.
- **Scale** — Show only the portion of the face inside the band.
- **Palette** — White, black and gray with one vivid color confined to the eyes.

`{subject} face revealed only inside a sharp diagonal slash across a white background, monochrome ink illustration, one vivid accent color in the eyes only, crystal shards with bright edge highlights scattering from the slash edges, radial iris pattern, slightly tall oval pupil, round highlight at the top and cross-shaped glint at the center, tiny dot highlights along the iris edge, thick clumped eyelashes, extreme negative space, graphic poster design`

**Direction (v5.3; tested wording)**

```text
Keep one focal idea; props support it. Make the iris the focal contrast rather than the physically brightest area.
Use one continuous diagonal opening with crisp edges. Keep the intended visible eye fully readable within that opening. Keep the strongest local contrast within the iris; restrict the single vivid accent to the iris and nowhere else. Let small monochrome fragments decrease in size and frequency away from the cut, without crossing the pupil. Preserve clean white space outside the band.
```

Do not force drafting lines, orbital paths or geometry beyond the band. The iris is the only accent and the focal contrast; the shared brightest-face rule is superseded here. Specify an adult subject. If a cropped image does not establish apparent adult age, do not treat the visual check as passed merely because the prompt specified an adult.

## D_ornate_arch · Ornate arch and floral kimono

- **Composition** — Frame the subject within an ornate arch. Fill the canvas with floral fabric and background patterns.
- **Scale** — 75–90% of image height.
- **Palette** — Indigo and violet with one shared accent. Only D allows iridescent or prismatic sheen. Keep it within the arch inlay.
- **Lighting** — Keep the area around the face brightest. If a flame or handheld glass is visible, give it a soft, single-hue highlight dimmer than the face.

`{subject} inside an ornate arched frame, floral kimono with dense patterns, stained-glass and mosaic background, iridescent holographic sheen, indigo and violet base palette with jewel accents, symmetrical decorative composition, intricate ornament filling every corner, volumetric light rays, jeweled hair ornaments, faceted gems, pearl beading, bow accents and floral appliques. Confine the iridescent sheen exclusively to the inlay of the arch. Keep iridescent reflections within the arch inlay, and render any visible flame or handheld glass with a softer, single-hue highlight below the brightness of the face.`

## E_wing_frame · Butterfly wings in a white frame

- **Composition** — Center a full-length figure with large butterfly wings on white. Let the feet dissolve into pixel-like squares.
- **Scale** — 70–85% of image height.
- **Palette** — White with a single wing color chosen from blue, violet or red.

`{subject} full body with huge butterfly wings, centered inside a thin ornamental rectangular frame on white background, wings in a single dominant color, lower body dissolving into small square pixels, fine geometric linework in the corners, elegant poster composition, rim light along the wing edges, semi-translucent chiffon, soft mist and a few dust motes, floating water droplets, long flowing hair`

**Direction (v5.3; tested wording)**

```text
Keep one focal idea; props support it. Keep the subject and wing contours visually separated.
Show one coherent paired wing structure attached behind the shoulders; retain a clearly readable torso and limb silhouette. Keep the near and far wing contours separated, using restrained highlights along selected leading edges in the single wing hue. Reduce the square fragments gradually toward the lower silhouette and let them end at a clear baseline; do not dissolve hands, face or wing roots. Keep the thin rectangular frame and surrounding white space clean.
```

Keep the figure at 70–85% of image height. Preserve white space and the thin rectangular frame, confine the fragments to the frame, and use blue, violet or red as the single wing hue with no separate accent. The numerical scale and white-space requirements remain checks, not automatic passes.

## Restrictions and exceptions

- Limit pastels to pale indigo.
- Use violet eyes only with a violet accent. Avoid pink eyes.
- Avoid golden-hour and warm light that would make yellow or orange dominant.
- Reserve rainbow and prismatic effects for the arch inlay in D.
- Avoid photographic treatments such as film grain, lens specifications and shallow depth of field. A permits a very subtle lens flare.

## Negative prompts

All presets

`text, signature, watermark, logo, red cross emblem, multiple subjects, photorealistic background, green-dominant palette, yellow-dominant palette, low contrast muddy colors`

Add the following only for the white-background presets B, C and E. A and D deliberately fill the frame.

`cluttered scenery`

## Building a structured prompt

The following structure adapts principles from publicly shared prompts. Use bracketed headings to separate the subject, objects, composition and direction. Decide which details to fix and which to leave to the model. Let the image communicate one idea without explanatory text. Keep props secondary. Preset C illustrates selective color by reserving the accent for the eyes.

### Common ChatGPT template

```text
Goal: {goal_in_one_sentence}.
Canvas: Portrait, 3:4. {negative_space_and_subject_scale}.
[Subject] {subject}. If a reference image is provided, preserve the subject's identity, facial features, hairstyle and base colors. Change only the expression and pose.
[Composition] {layout_subject_position_and_visual_flow}. Make the relationship between the elements clear at a glance.
[Palette] {preset_palette}. Use {accent_color} as the only accent.
[Direction] {preset_specific_direction}.
Avoid: Text, signatures, watermarks, red cross emblems, real-world insignia, photorealistic backgrounds and multiple subjects. When regenerating, choose a new subject and focal idea. Shared motifs may recur.
```

You can describe the scene in your preferred language. Have ChatGPT fill every placeholder in English before generating the image. See the [v5.3 A](examples/v5.3_A.md), [C](examples/v5.3_C.md) and [E](examples/v5.3_E.md) trial prompts. The [original A example](examples/eternal_night_A.md) is retained as a historical v5 sample.

1. State the scene in one sentence under Goal. Describe the adult subject, clothing and expression under [Subject].
2. Set empty space and scale under Canvas, layout and visual flow under [Composition], and base colors and one accent under [Palette].
3. For A, C and E, insert the corresponding v5.3 Direction block once, instead of the generic direction. Apply the existing restrictions and preset-specific exceptions. For B and D retain the v5.2 Direction exactly: `Use fine drafting lines, concentric circles, orbital paths, small diamonds and dots. Keep one focal idea and use props only to support it.` Combine applicable negative prompts under Avoid. Follow preset-specific instructions where they differ from shared settings.
4. For D, include the last two sentences of the D prompt in [Direction] once. They apply to the arch inlay and any visible flame or handheld glass. There is no need to add a flame or glass.

## Changes in 5.3.0

- Adopted the A, C and E composition Direction blocks used in the 2026-12-25 comparison, following the user's visual acceptance on 2026-12-26. B and D, including D's K10 M2, retain their v5.2 wording and settings.
- Separated preset-specific Direction from generic drafting-line instructions. Kept existing adult-only, aspect ratio, palette, scale and negative-prompt constraints. In controlled comparisons, hold the subject, theme and conditions fixed across variants; the normal rule against repeating subject and focal idea is unchanged.
- Added the three exact tested prompts and a [comparison record](validation/v5.3.0-comparison.md). Adoption is a human design decision, not certification that every generated image meets every constraint.

## Changes in 5.2.0

English and Japanese guides now share one English template and an English example. The five preset prompts, negative prompts and K10 M2 wording are unchanged.

## Changes in 5.1.0

D adopted K10 M2 to confine iridescence to the arch inlay and reduce highlights on flames and handheld glass relative to the face.

## Changes from v4 to v5

1. Removed orange from E's wing colors, clarified D's indigo and violet base with one accent and an iridescence exception, and changed pink eyes to violet.
2. Made [Palette] specific to each preset.
3. Standardized B's glints as four-pointed crosses.
4. Distinguished shared negative space from B's color coverage.
5. Removed faint radial rays from B to preserve the no-glow rule.
6. Restored the rule against repeating a subject and focal idea, allowing shared motifs.
7. Corrected a Japanese typo in the description of C.
