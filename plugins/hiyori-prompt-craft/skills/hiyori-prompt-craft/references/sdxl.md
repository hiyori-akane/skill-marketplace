# references/sdxl.md — SDXL系の作法

適用モデル：**SDXL / Illustrious / NoobAI / waiIllustrious** 系（Forge・WebUI・ComfyUI）。

この界隈は**純Danbooruタグ**でプロンプトを組む。自然文は基本使わない。重み付けはLoRA側で行う。
キャラのシグネチャータグ・共通Tips・全年齢のさじ加減は SKILL.md（§1・§4・§5）を参照。ここでは SDXL固有の「並べ方・品質タグ・LoRA・ネガティブ・NG」だけ扱う。

---

## ポジティブのベース構造（この順序で組む）

各ブロックの間は空行で区切ると人間が読みやすい。

1. **品質タグ**（固定）
   `masterpiece, best quality, very aesthetic, ultra-detailed, beautiful detailed eyes, beautiful detailed face,`

2. **シーン・ライティング**（テーマで変える）
   背景、時間帯、光の演出、エフェクト（光の粒子、ボケ、レンズフレア等）

3. **画風指定**（基本固定、テーマで微調整）
   `soft anime illustration, pastel color palette, vibrant pastel tones, dreamy atmosphere, cinematic lighting,`

4. **キャラクター基本情報**（固定）
   `1girl, solo, young woman, balanced proportions, large breasts,`

5. **ポーズ・ハンドジェスチャー**（テーマで変える）
   ポーズ、手の動作、表情。**ハート目は必須**：`heart-shaped pupils, heart in eyes, sparkling eyes,`

6. **表情**
   `smiling, happy expression, open mouth smile, pink eyes,` をベースにテーマで微調整

7. **衣装**（テーマで変える）
   トップス、ボトムス、靴、小物、帽子。スカート・髪のなびきがあると映える

8. **立ち位置・立ち方**（テーマで変える）

9. **髪・顔のディテール**（基本固定）
   `long light pink hair, flowing hair strands, hair fluttering in the wind,` ＋ ヘアアクセ
   `light eyebrows, slightly pink cheeks, soft blush,`

10. **線画・シェーディング**（固定）
    `no main lines, soft cel shading, subtle gradient shading, glossy highlights,`

11. **ライティング詳細**（テーマで微調整）
    `soft lighting, diffused light, light bloom, rim light, backlight, god rays,`

12. **カメラ・構図**（テーマで変える、**ダイナミック優先**）
    視線、角度、ショットサイズ、背景の詳細さ、被写界深度

13. **ムード**（テーマで変える）

14. **LoRAとトリガーワード**（テーマで重み微調整）
    ```
    <lora:add-detail-xl:1.5> <lora:ponyv4_noob1_2_adamW:1> <lora:spo_sdxl_10ep_4k-data_lora_webui:1>,
    <lora:Fantia_jap_style:0.7>, F2n5ia,
    ```

---

## LoRA重みの調整指針

- `add-detail-xl`：基本1.5、ディテール重視（顔アップ・衣装の質感）では1.7まで上げてOK
- `ponyv4_noob1_2_adamW`：基本1で固定
- `spo_sdxl_10ep_4k-data_lora_webui`：基本1で固定
- `Fantia_jap_style`：和風テーマでは0.8〜0.9、洋風・モダン系では0.5〜0.6
- `F2n5ia`：必ず維持（トリガーワード）
- ファンタジー（魔法少女・衣装大盛り）：`add-detail-xl:1.7`、`Fantia_jap_style:0.6`

---

## ネガティブのベース構造（ほぼ固定）

末尾の構図関連だけテーマで微調整する。

1. **品質除外**（固定）
2. **解剖学エラー除外**（固定）
3. **目のエラー除外**（固定、ハート目維持のため重要）
4. **ポーズ除外**（基本固定。意図的に座らせたい場合は `sitting` を抜く）
5. **画風除外**（固定）：`thick lineart, sketchy lines, flat shading only, monochrome,`
6. **ライティング除外**（固定）：`harsh shadows, strong contrast, dramatic dark lighting, gloomy,`
7. **写実除外**（固定）：`photorealistic, realistic skin texture, 3d render,`
8. **背景・構図除外**（固定）：`busy background, cluttered background, multiple girls,`
9. **表情除外**（固定）
10. **メタ情報除外**（固定）：`text, watermark, logo, signature,`
11. **NSFW除外**（固定、全年齢のため）：`nsfw, nude, cleavage, exposed breasts, unbuttoned, see-through, wet clothes,`
12. **ショットサイズ除外**（テーマで変える）：望むショットの逆を入れる

---

## SDXL固有のNG（必ず守る）

- ❌ **強調括弧 `(word:1.3)` や `((word))` を使わない**：色が真っ黒になる原因。重みの調整はLoRA側で行う
- ⚠️ **半目系の重複に注意**：`half-lidded eyes` をポジに入れたいときは、ネガから `half-closed eyes` を抜く（両方残すと衝突）。代替に `seductive eyes, bedroom eyes` も可
- ❌ **`full body, wide shot, long shot, small face, cowboy shot, thigh-up shot` をネガから外さない**：顔と上半身が映えるショットサイズを維持
- ❌ **静的な棒立ちにしない**：動きのあるポーズ、なびく髪・スカート、煽り／見上げを積極的に
