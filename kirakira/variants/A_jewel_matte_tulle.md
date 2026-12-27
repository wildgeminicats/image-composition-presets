# Kirakira A — Jewel concentration / matte tulle（宝飾集中・マットチュール）

Optional variant **A_jewel_matte_tulle v1.0.0** · 2026-12-28 · base: [A_stained_glass_jewel v5.3.0](../kirakira_parameter_set.md#a_stained_glass_jewel--stained-glass-and-jewels)

[English guide](../README.md) · [日本語ガイド](../README.ja.md) · [実生成プロンプト：菫「青の光に誘われて」](../examples/20261228_sumire_A_jewel_matte_tulle.txt)

## Intended use / 用途

Select this variant when the intended focal point is sharp reflections on attached gems and pearls, with broad, subdued highlights on the folds of matte tulle. It is an optional derivative, not the default A preset or a replacement for v5.3.0. Retain the original A when sparkling fabric itself is an intended visual feature.

宝石・真珠の装飾に鋭い反射を集中し、布のひだには穏やかな面光沢を残す用途。旧A型は維持し、グリッターチュールそのものが主役となる場合は旧型を選ぶ。A型の成人一人、縦3:4、上半身の主役高70–95%、寒色基調・差し色1色、全面密度、顔の判読性、型別Direction、虹色・プリズム禁止、共通ネガティブ指定は維持する。宝飾は衣装に取り付けられたものを基本とする。既存キャラクターにアクセサリーの固定条件がある場合は、題材の設定に従う。

## Exact change / 正確な変更箇所

```diff
- glitter tulle and pearl beading on the dress
+ matte tulle with broad subdued sheen following the fabric folds and no scattered pointlike fabric glitter; preserve the pearl beading and confine its crisp small highlights to the attached ornaments on the dress
```

布の折り目に沿う幅広く抑えた光沢を指定し、布面に散る点状のきらめきを抑える。真珠の装飾は残し、鋭い小さな反射を衣装に取り付けた装飾部へ限定する。他の光源や布の面光沢を消す指定ではない。

## English parameter prompt / 英文パラメータ

Replace the placeholders in English; do not combine the original glitter-tulle wording with this variant.

```text
{subject}, upper body, {dress_color} gothic dress with lace, dense stained-glass background, luminous blue butterflies and roses, jewel-like sparkles, deep indigo and violet palette, intricate details filling the entire frame, radiant backlight, rim light outlining the silhouette and hair, volumetric light rays, colored caustics from the stained glass, chandelier-like bokeh in the background, matte tulle with broad subdued sheen following the fabric folds and no scattered pointlike fabric glitter; preserve the pearl beading and confine its crisp small highlights to the attached ornaments on the dress, crystal tiara, large eyes with a round highlight and a cross-shaped glint, fine glowing stray strands, sparkles kept away from the face
```

### Direction (unchanged from A v5.3.0) / 型別Direction（変更なし）

```text
Keep one focal idea; props support it. Keep the area around the face brightest locally, and keep sparkles away from the face, larger and more numerous near the focal point, smaller and sparser at the edges.
Keep the facial planes clear and smoothly shaded, with no decorative fragments crossing the eyes or mouth. Concentrate crisp jewel glints at a few attached ornaments; let smaller, lower-contrast repetitions recede behind the silhouette. Separate a broad foreground shape, the readable upper-body silhouette and the finer background lattice. Let the main cool light establish one consistent rim-light direction; place highlights only on surfaces facing it.
```

Follow the base A palette, scale, shared restrictions and negative prompts. If the subject needs a different accessory treatment, state it explicitly rather than silently changing the subject identity.

## Evidence and limitations / 検証範囲

- 2026-12-28 JST, exploratory Q03 comparison: five baseline and five replacement images, independent generation using ChatGPT's built-in image generation, two independent AI visual reviewers. The only change to the fixed Q03 input was the exact phrase shown above. Main material-reflection score (0–4) was 2.0 → 4.0; all five replacement images scored 4, and both conditions passed the defined visible mandatory and composition gates (5/5 each). Seed and generator model version were not exposed. This is a narrow observation, not a statistical or aesthetic superiority claim.
- 2026-12-28 JST, Sumire example: one additional original image generated with a new subject and framing. See the [exact generation prompt](../examples/20261228_sumire_A_jewel_matte_tulle.txt). Original PNG (1086 × 1448; 2,692,537 bytes) SHA-256: `5432cfce059dac009a2064fe2f36066116ecc07dd9b60680c38b7b8732ae84db`. The example is a single demonstration, not a controlled comparative trial or independent evaluation. The prompt text was preserved as actually sent; no post hoc rewriting. The example modifies the tiara and other accessory treatment for the character's fixed identity. No image is included in this repository entry.
- The user approved registration of the optional variant and actual prompt on 2026-12-28 JST. The original A, B–E and historical examples remain unchanged. Other themes, materials, color palettes, generators, long-term reproducibility and aesthetic preference require separate assessment.

## License / ライセンス

[CC BY-NC 4.0](../../LICENSE), credit Doraneko840.
