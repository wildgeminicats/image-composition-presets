# キラキラ画像構成パラメータセット v5.3

[English](kirakira_parameter_set.md) · **日本語** · [使い方](README.ja.md)

バージョン：5.3.0（2026-12-26）

## 利用上の注意

- 主役は成人として描くことを前提にしています。
- ロリコン系・ペド系の画像生成、また未成年に見える人物を性的・扇情的に描く用途には使わないでください。

一般的な構図パラメータです。特定作品・キャラクター・衣装の複製ではなく、構図の型として使ってください。

## 共通パラメータ

- 画角 3:4 縦、主役は1人（1体）、中央の縦軸上・やや下寄り
- 白地型では余白35〜65%（何も描かない部分の面積の割合）。大きな円環／三角形／菱形を背後に1つ置く
- 細い製図線・同心円・軌道線・照準の十字・小さな菱形と点
- 光の置き方：顔まわりを一番明るくする。粒は焦点の近くで大きく多く、縁で小さく少なく。粒は顔から離す
- 配色は白・藍・空色・シアン・青灰・黒。差し色は金／赤／紫／黄緑のうち1色だけ
- モチーフ：円環、三日月、星、十字（四芒星）のきらめき（六芒の星形と混ぜない）、軌道、蝶、薔薇、ステンドグラス、城と猫のシルエット
- 避けるもの：文字・署名・ロゴ、赤十字、写実背景、主役の複数化、緑と黄色の多用

A・C・E型では、一般的な製図線等の固定指示の代わりに型別Directionブロックを使用する。構図・焦点・配色は型別指定を優先する。B・D型はv5.2の共通Directionと既存の例外を維持する。

## A_stained_glass_jewel：ステンドグラス・宝石密度型

- 構図：余白なしの全面構成。人物を上半身で大きく置き、背景全面をステンドグラスと蝶・薔薇・光の粒で埋める。
- 主役の大きさ：画面高の70-95%
- 配色：深青・紫・シアン主体。衣装は黒を第一候補とし、題材に合わせて白・濃紺・深紫なども可。瞳は題材の設定に従い、指定がなければ強いシアン

プロンプト（{subject}を自分の題材に置換、{dress_color}は既定でblack）：`{subject}, upper body, {dress_color} gothic dress with lace, dense stained-glass background, luminous blue butterflies and roses, jewel-like sparkles, deep indigo and violet palette, intricate details filling the entire frame, radiant backlight, rim light outlining the silhouette and hair, volumetric light rays, colored caustics from the stained glass, chandelier-like bokeh in the background, glitter tulle and pearl beading on the dress, crystal tiara, large eyes with a round highlight and a cross-shaped glint, fine glowing stray strands, sparkles kept away from the face`


**型別Direction（v5.3、比較試作で使用した英文）**

前景の大きな形、上半身の輪郭、奥の細い格子を分離する。顔の面はなめらかに、目や口に装飾を重ねない。装着された少数の宝石の輝きを強く、背景の反復を小さく弱くし、寒色の主光方向を一貫させる。

```text
Keep one focal idea; props support it. Keep the area around the face brightest locally, and keep sparkles away from the face, larger and more numerous near the focal point, smaller and sparser at the edges.
Keep the facial planes clear and smoothly shaded, with no decorative fragments crossing the eyes or mouth. Concentrate crisp jewel glints at a few attached ornaments; let smaller, lower-contrast repetitions recede behind the silhouette. Separate a broad foreground shape, the readable upper-body silhouette and the finer background lattice. Let the main cool light establish one consistent rim-light direction; place highlights only on surfaces facing it.
```

主役高70–95%、全面の密度、寒色基調と差し色1色を維持する。虹色・プリズム禁止（D型だけの既存例外）は維持し、ステンドグラスの反射は所定配色内に収める。この制約の再掲は別の試作結果ではない。

**任意の派生型：** [A型・宝飾集中／マットチュール（v1.0.0）](variants/A_jewel_matte_tulle.md)。宝飾の反射と穏やかな布の面光沢を分離したいときは、グリッターチュールの節をこの派生型に置き換える。旧A型は既定のまま維持する。

## B_white_geometry：白地・幾何学図面型

- 構図：白い余白の中、中央縦軸に大きな円環または三角形、その内側または下部に小さな人物シルエット。上下に細い線と小さな幾何学記号を吊るす。
- 主役の大きさ：画面高の25-55%
- 配色：白70%・藍/青灰25%・差し色5%（色の面積比。余白率とは別の数値）

プロンプト（{subject}を自分の題材に置換）：`{subject} as a small elegant silhouette on the central vertical axis, vast white negative space, one huge thin circular ring behind the subject, sacred geometry diagram, fine technical linework, orbital lines, tiny diamonds and dots, crescent moon, indigo and azure-blue gradient, minimalist poster composition, lots of empty space at the top and bottom, delicate, quiet, ethereal, a few four-pointed cross-shaped glints placed only on the orbital lines`

- 注：発光・ゴッドレイ・玉ボケは余白を埋めるので入れない


## C_diagonal_slash：斜め切り取り・瞳型

- 構図：白地を斜めの帯で切り取り、その中だけに顔と瞳を見せる。周囲に小さな破片を散らす。
- 主役の大きさ：帯の中に顔の部分のみ
- 配色：白・黒・灰色＋瞳の1色だけ

プロンプト（{subject}を自分の題材に置換）：`{subject} face revealed only inside a sharp diagonal slash across a white background, monochrome ink illustration, one vivid accent color in the eyes only, crystal shards with bright edge highlights scattering from the slash edges, radial iris pattern, slightly tall oval pupil, round highlight at the top and cross-shaped glint at the center, tiny dot highlights along the iris edge, thick clumped eyelashes, extreme negative space, graphic poster design`


**型別Direction（v5.3、比較試作で使用した英文）**

連続した斜め帯を1本とし、縁を明瞭に、見せる瞳を完全に読み取れるようにする。虹彩の局所コントラストを最優先し、色は虹彩のみに限定する。無彩色の破片は帯から離れるほど小さく疎にし、瞳孔に重ねず、帯の外の白地を保つ。

```text
Keep one focal idea; props support it. Make the iris the focal contrast rather than the physically brightest area.
Use one continuous diagonal opening with crisp edges. Keep the intended visible eye fully readable within that opening. Keep the strongest local contrast within the iris; restrict the single vivid accent to the iris and nowhere else. Let small monochrome fragments decrease in size and frequency away from the cut, without crossing the pupil. Preserve clean white space outside the band.
```

帯の外への製図線・軌道線・幾何形状は強制しない。虹彩を唯一の差し色とし、顔が物理的に最も明るいという共通指定より、虹彩の局所コントラストを優先する。成人を明示する。クロップだけでは成人外見が確証できない場合、成人指定を理由に目視判定を合格としない。

## D_ornate_arch：アーチ額縁・和装密度型

- 構図：アーチ型の装飾枠の中に人物を収め、花柄の衣装と背景模様を全面に敷き詰める。
- 主役の大きさ：画面高の75-90%
- 配色：藍と紫が基調、差し色は共通の4色から1色だけ。虹色の光沢はアーチ枠の象嵌だけに入れる。
- 光の置き方：顔まわりを最も明るくする。炎や手に持ったガラスが見える場合は、そのハイライトを柔らかな単色にし、顔より暗く抑える。

プロンプト（{subject}を自分の題材に置換）：`{subject} inside an ornate arched frame, floral kimono with dense patterns, stained-glass and mosaic background, iridescent holographic sheen, indigo and violet base palette with jewel accents, symmetrical decorative composition, intricate ornament filling every corner, volumetric light rays, jeweled hair ornaments, faceted gems, pearl beading, bow accents and floral appliques. Confine the iridescent sheen exclusively to the inlay of the arch. Keep iridescent reflections within the arch inlay, and render any visible flame or handheld glass with a softer, single-hue highlight below the brightness of the face.`

- 注：虹色・プリズムはD型だけの要素とする


## E_wing_frame：蝶の羽・白枠型

- 構図：白地に細い装飾枠、中央に大きな蝶の羽を持つ人物を全身で置き、足元は画素状に崩して消す。
- 主役の大きさ：画面高の70-85%
- 配色：白地＋羽の1色（青・紫・赤のいずれか）

プロンプト（{subject}を自分の題材に置換）：`{subject} full body with huge butterfly wings, centered inside a thin ornamental rectangular frame on white background, wings in a single dominant color, lower body dissolving into small square pixels, fine geometric linework in the corners, elegant poster composition, rim light along the wing edges, semi-translucent chiffon, soft mist and a few dust motes, floating water droplets, long flowing hair`


**型別Direction（v5.3、比較試作で使用した英文）**

肩の後ろに付く左右一対の羽の輪郭を人物から分離し、胴や手足を読み取りやすくする。羽の前縁の一部のみ単色のハイライトを置く。画素状破片は下端に向かって徐々に減らし、明瞭な基準線で終える。手、顔、羽根の付け根を画素化せず、細い矩形枠と周囲の白地を保つ。

```text
Keep one focal idea; props support it. Keep the subject and wing contours visually separated.
Show one coherent paired wing structure attached behind the shoulders; retain a clearly readable torso and limb silhouette. Keep the near and far wing contours separated, using restrained highlights along selected leading edges in the single wing hue. Reduce the square fragments gradually toward the lower silhouette and let them end at a clear baseline; do not dissolve hands, face or wing roots. Keep the thin rectangular frame and surrounding white space clean.
```

人物高70–85%を維持し、白地と細い矩形枠を保ち、枠の外に破片を出さない。羽の色（青・紫・赤）のうち1色のみとし、別の差し色を追加しない。人物高と余白率は確認項目であり、自動的に合格としない。

## 入れない／条件つきの要素

- パステル全般：藍のパステル寄りに限るなら可
- 瞳の紫：差し色に紫を選んだ回だけ（ピンクは使わない）
- ゴールデンアワー・暖色の光：黄・橙が主色になるので入れない
- 虹色・プリズム：D型以外には入れない
- フィルム粒子・レンズ・浅い被写界深度など写真的な指定：入れない
- レンズフレア：A型に弱くだけ

## ネガティブプロンプト

共通（全型）：`text, signature, watermark, logo, red cross emblem, multiple subjects, photorealistic background, green-dominant palette, yellow-dominant palette, low contrast muddy colors`

白地のB・C・E型だけに追加：`cluttered scenery`

A・D型は全面を埋める型なので、cluttered scenery は付けない。

## 開示プロンプトから取り入れた構造

開示プロンプトとして確認できた構造化指示文から、本文は転載せず構造だけを抽出しました。本パラメータセットはChatGPTで生成することを前提とします。

- 参照画像がある場合は顔立ち・髪型・基本配色・同一性を維持し、表情とポーズだけ場面に合わせて変える
- `[Character][Object][Scene Composition][Direction]` のように角括弧の見出しで役割を分ける
- 具体例を渡さずモデルに発明させる部分と、固定する部分を分ける
- 一目で関係が読めることを優先し、文字説明に頼らない
- 落とし所は1つに絞り、小道具と周囲は補強だけに置く
- 再生成時は前回の題材・落とし所を再利用しない
- 実在の標章を使わない、文字と透かしを入れない、余白を残す、といった禁止・余白指定を明記する
- 単色＋差し色1色の選択的彩色は、C型（斜め切り取り・瞳型）とそのまま重なる

### ChatGPT向け共通テンプレート

```text
Goal: {goal_in_one_sentence}.
Canvas: Portrait, 3:4. {negative_space_and_subject_scale}.
[Subject] {subject}. If a reference image is provided, preserve the subject's identity, facial features, hairstyle and base colors. Change only the expression and pose.
[Composition] {layout_subject_position_and_visual_flow}. Make the relationship between the elements clear at a glance.
[Palette] {preset_palette}. Use {accent_color} as the only accent.
[Direction] {preset_specific_direction}.
Avoid: Text, signatures, watermarks, red cross emblems, real-world insignia, photorealistic backgrounds and multiple subjects. When regenerating, choose a new subject and focal idea. Shared motifs may recur.
```

依頼は日本語など使い慣れた言語で書けます。画像生成に渡すときは、題材も含めて英語にし、波括弧の部分をすべて置き換えます。[v5.3のA型](examples/v5.3_A.md)、[C型](examples/v5.3_C.md)、[E型](examples/v5.3_E.md)の試作入力と、旧版の履歴例である[A型の記入例](examples/eternal_night_A.md)も参照してください。

- Goal に描きたい場面を1文で、[Subject] に成人の主役、衣装、表情を入れます。
- Canvas に余白と人物の大きさ、[Composition] に型、配置、視線の流れ、[Palette] に基本配色と差し色1色を入れます。
- A・C・E型の [Direction] は該当するv5.3型別ブロックを1回だけ入れ、旧共通Directionを重ねません。既存の禁止事項と型別例外を反映します。B・D型ではv5.2のDirectionをそのまま使用します：`Use fine drafting lines, concentric circles, orbital paths, small diamonds and dots. Keep one focal idea and use props only to support it.` Avoidには共通と型別のネガティブ指定を反映し、個別指定を優先します。

D型では [Direction] に、アーチの象嵌と手元の光に関する英文2文を加えます。炎やガラスを新たに描き足す必要はありません。

## v5.3.0の変更点

- 2026-12-25の比較試作で使用したA・C・E型のDirectionを、2026-12-26のユーザーの目視採用判断に基づき採用。B・D型（DのK10 M2を含む）はv5.2の文言と設定を維持。
- 旧共通Directionと型別Directionを分離。成人限定・画角・配色・主役高・ネガティブ指定等の既存制約を維持。同条件比較では題材・主役・条件を固定するが、通常の再生成時に題材と落とし所を変える規定は維持。
- 3型の実際の試作入力と[比較検証記録](validation/v5.3.0-comparison.md)を追加。採用は人間の構図上の判断であり、各画像の全必須条件合格を保証しない。

## v5.2.0の変更点

- 英語版と日本語版を用意し、共通テンプレートとA型の記入例を英語に統一。A〜E型の英文、ネガティブ指定、D型のK10 M2は維持。

## v5.1.0の変更点

- D型にK10 M2を採用。虹色の光沢をアーチの象嵌に限定し、炎や手持ちガラスの光を顔より控えめにした。

## v4からの変更点

1. E型の羽の色から橙を外した（橙は避ける色のため）。D型の配色を「藍・紫基調＋差し色1色、虹色光沢は例外」に整理。瞳の色をピンク系から紫に変更
2. テンプレートの [Palette] を型ごとの配色に置き換える形にした
3. B型のきらめきを four-pointed cross-shaped glints に統一
4. 余白率（共通）と色の面積比（B型）の違いを明記
5. B型の英文から faint radial rays を削除（発光を入れない注と合わせた）
6. テンプレートの再利用回避を「題材・落とし所」に戻し、共通モチーフは対象外と明記
7. 脱字「のC型」を修正
