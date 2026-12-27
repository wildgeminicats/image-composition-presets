# Kirakira · Illustration composition presets

**English** · [日本語](README.ja.md) · Version 5.3.0

Create luminous illustrations of adult women in ChatGPT. Choose a layout, set the palette and direct the light toward the subject. Use these presets for original designs. Do not copy specific works, characters or costumes, or use these presets to sexualize minors or anyone who appears underage.

[Open the presets and English template](kirakira_parameter_set.md) · [See the historical v5 example](examples/eternal_night_A.md) · [v5.3 comparison record](validation/v5.3.0-comparison.md)

## Choose a preset

| Preset | Composition |
|---|---|
| A | Upper-body portrait surrounded by stained glass and jewels |
| B | Small silhouette and a large geometric diagram on white |
| C | Diagonal monochrome crop with color confined to the eyes |
| D | Floral kimono framed by an ornate arch |
| E | Full-length figure with butterfly wings on white |

## Quick start

Describe your idea in your preferred language. For example, ask ChatGPT to use preset A for an adult woman smiling under the stars, with gold as the only accent, and to prepare the image prompt in English.

1. Choose a preset in the [parameter guide](kirakira_parameter_set.md).
2. Fill in the English template with the subject, scale, layout, palette and a single accent. Follow the preset's color rules.
3. For A, C and E, use the new preset-specific Direction block from the guide instead of generic geometry instructions. For B and D, keep the existing v5.2 direction. For D, include the last two sentences of its prompt in [Direction] once. They confine iridescence to the arch inlay and soften highlights on any visible flame or handheld glass.
4. Apply the appropriate negative prompts, replace all placeholders in English and ask ChatGPT to generate the image.

## v5.3 tested prompts

[A · Stained glass and jewels](examples/v5.3_A.md) · [C · Diagonal eye detail](examples/v5.3_C.md) · [E · Butterfly wings and white frame](examples/v5.3_E.md)

A, C and E were adopted after the comparison. B and D remain unchanged. The trial scores do not establish all-condition compliance.

## Optional A variant (2026-12-28)

[Jewel concentration / matte tulle](variants/A_jewel_matte_tulle.md) · [Sumire: exact generation prompt](examples/20261228_sumire_A_jewel_matte_tulle.txt). The original A v5.3.0 remains the default; the optional variant has its own version and comparison scope.

## Eternal Night · Preset A (historical v5 example)

![An adult woman smiling in starlight, surrounded by stained glass and jewels](examples/eternal_night_A.png)

[Read the English prompt and bilingual notes](examples/eternal_night_A.md)

## License

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Credit **Doraneko840** when sharing or adapting the material for noncommercial use. See the [license](../LICENSE).
