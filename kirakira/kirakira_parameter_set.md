# Kirakira composition presets v5.2

**English** · [日本語](kirakira_parameter_set.ja.md) · [Quick start](README.md)

Version 5.2.0 · 2026-12-23

Use these presets to compose original illustrations of adults. Do not use them to sexualize minors or anyone who appears underage, or to replicate specific works, characters or costumes.

## Shared settings

- Use a portrait 3:4 canvas with one adult subject on the vertical centerline, slightly below center.
- For white backgrounds, leave 35–65% of the canvas empty. Place one large ring, triangle or diamond behind the subject.
- Use fine drafting lines, concentric circles, orbital paths, targeting crosses, small diamonds and dots.
- Keep the area around the face brightest. Place sparkles away from the face, larger and more numerous near the focal point, smaller and sparser at the edges.
- The shared palette includes white, indigo, sky blue, cyan, blue-gray and black. Choose one accent from gold, red, violet or yellow-green. Follow the individual preset where it gives a more specific palette or layout.
- Motifs include rings, crescent moons, four-pointed cross-shaped glints, orbital paths, butterflies, roses, stained glass and silhouettes of castles and cats. Keep the glints distinct from six-pointed stars.
- Avoid text, signatures, logos, red cross emblems, photographic backgrounds, multiple subjects and excessive green or yellow.

Replace `{subject}` with an English description of the adult subject. For preset A, replace `{dress_color}` with a color, using black by default.

## A_stained_glass_jewel · Stained glass and jewels

- **Composition** — Fill the frame with an upper-body portrait against stained glass, butterflies, roses and specks of light.
- **Scale** — 70–95% of image height.
- **Palette** — Deep blue, violet and cyan. Start with a black dress, or choose white, navy or deep violet to suit the subject. Use vivid cyan eyes unless the subject specifies another color.

`{subject}, upper body, {dress_color} gothic dress with lace, dense stained-glass background, luminous blue butterflies and roses, jewel-like sparkles, deep indigo and violet palette, intricate details filling the entire frame, radiant backlight, rim light outlining the silhouette and hair, volumetric light rays, colored caustics from the stained glass, chandelier-like bokeh in the background, glitter tulle and pearl beading on the dress, crystal tiara, large eyes with a round highlight and a cross-shaped glint, fine glowing stray strands, sparkles kept away from the face`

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
[Direction] Use fine drafting lines, concentric circles, orbital paths, small diamonds and dots. Keep one focal idea and use props only to support it.
Avoid: Text, signatures, watermarks, red cross emblems, real-world insignia, photorealistic backgrounds and multiple subjects. When regenerating, choose a new subject and focal idea. Shared motifs may recur.
```

You can describe the scene in your preferred language. Have ChatGPT fill every placeholder in English before generating the image. See the [completed example for A](examples/eternal_night_A.md).

1. State the scene in one sentence under Goal. Describe the adult subject, clothing and expression under [Subject].
2. Set empty space and scale under Canvas, layout and visual flow under [Composition], and base colors and one accent under [Palette].
3. Adapt [Direction] to the preset and combine the applicable negative prompts under Avoid. Follow preset-specific instructions where they differ from the shared settings.
4. For D, include the last two sentences of the D prompt in [Direction] once. They apply to the arch inlay and any visible flame or handheld glass. There is no need to add a flame or glass.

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
