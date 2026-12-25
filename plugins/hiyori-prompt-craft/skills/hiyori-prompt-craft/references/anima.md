# references/anima.md — Anima系の作法

適用モデル：**Anima（circlestone-labs）/ waiANIMA** 系。SAAでは右側プルダウンを **Diffusion** にして使うモデル。

出典：circlestone-labs/Anima 公式モデルカード（HuggingFace）。Animaは **Danboo-style タグ・自然文・その混合**で学習されており、SDXLとは作法が異なる。キャラのシグネチャータグ・共通Tips・全年齢のさじ加減は SKILL.md（§1・§4・§5）を参照。ここでは Anima固有の部分だけ扱う。

---

## 公式プロンプトガイド（要点）

### 基本ルール
- **タグは小文字・スペース区切り**（アンダースコアは使わない）。例外は **score タグだけ**アンダースコア（`score_7` 等）
- DanbooruとGelbooruでタグが違う場合は **Gelbooru版を優先**
- **タグドロップアウト**学習済み → 関連タグを全部入れる必要はない。盛りすぎ注意
- **推奨ポジ接頭**：`masterpiece, best quality, score_7, safe, `
- **推奨ネガ**：`worst quality, low quality, score_1, score_2, score_3, artist name`

### タグ順序（公式）
```
[品質/メタ/年代/安全タグ] [1girl/1boy/1other 等] [character] [series] [@artist] [一般タグ]
```
各セクション内のタグは順不同でOK。

### 品質タグ（どれでも／両方／無しでも可）
- 人間スコア系：`masterpiece, best quality, good quality, normal quality, low quality, worst quality`
- PonyV7 aesthetic系：`score_9, score_8, ... score_1`
- 両方混ぜてもよい

### 年代タグ
- 特定年：`year 2025`, `year 2024`, ...
- 時期：`newest, recent, mid, early, old`

### メタタグ
`highres, absurdres, anime screenshot, jpeg artifacts, official art` など

### 安全タグ
`safe` / `sensitive` / `nsfw` / `explicit`

### アーティストタグ（重要）
- **必ず `@` を付ける**。例：`@big chungus`。**@を付けないと効果が激弱になる**
- SAAの「Artist Search（`@`で起動）」がこれに対応
- アーティスト再現は **post数50〜100以上**の絵師が目安。マイナー／直近すぎる絵師は弱い

### 自然文Tips（Animaの強み）
- キャラ名・シリーズ名は**標準英語の大文字ルール**に従う
- 純自然文で書くなら**2文以上＆詳細に**（極端に短いと結果が不安定）
- **タグと自然文は任意の順で混在可**。品質／アーティストタグを自然文の頭に置いてもよい
  - 例：`masterpiece, best quality, @artist name. An anime girl with ...`
- **「キャラ名 → 外見描写」**の順が有効（特に複数キャラのとき。名前だけ並べると混ざる）

### 生成設定（公式）
- 解像度：**約1MP**（1024x1024 / 896x1152 / 1152x896 等）。~2MPで破綻し始める
- ステップ：**30〜50**、CFG：**4〜5**
- サンプラー：`er_sde`（中庸・既定の推奨）／ `euler_a`（柔らかめ・CFG高めOK）／ `dpmpp_2m_sde_gpu`（多様・創造的）
- 絵画調にしたいとき：`beta57` スケジューラ（RES4LYF カスタムノード）

### 制限（注意）
- **写実は不可**（意図的。アニメ／イラスト特化）
- プロンプトが短い／薄いと**意図しない内容が出やすい** → 安全タグ（ポジ＋ネガ両方）と詳細な記述で防ぐ
- テキスト描画は苦手（単語〜短いフレーズ程度）
- base素体なので、アーティスト／品質タグ無しだと**地味でニュートラルな絵**になりがち

---

## ひよりあかね × Anima の作り方

### ① キャラはタグ＋自然文で「描写」する
ひよりあかねは**Danbooruに無いオリジナルキャラ**なので、`character` / `series` タグは存在しない。
→ SKILL.md §1 のシグネチャータグを `[一般タグ]` 部分に入れ、**自然文を1〜2文添えて**外見・シーンを補強する（Animaは自然文が効くので、SDXLより寄せやすい）。

### ② 全年齢の安全タグ運用（重要）
- ポジに **`safe`**（全年齢）を入れる。エロ可愛い寄りで物足りないときだけ **`sensitive`** まで（※服は着たまま）。**`nsfw` / `explicit` は絶対に使わない**
- ネガに **`nsfw, explicit`**（必要なら `nude` 等）を入れて露出を硬く止める
- 露出そのものは SKILL.md §5 のOK/NGラインで管理。色気はポーズ・しぐさ・透け感で出す

### ③ @アーティストで画風を寄せる
- 画風が決まらない／地味なときは `@絵師名` を1〜2人入れる（**@必須**）。SAAの`@`検索を活用

### ④ LoRAの注意（SDXLと最大の違い）
- ❌ **SDXL用LoRA（`add-detail-xl` / `ponyv4_noob1` / `Fantia_jap_style` / `F2n5ia` 等）は Anima に使えない**（別アーキ）。SDXLのLoRAブロックは**入れない**
- 使うなら **Anima用LoRA** を使う。高速化したいなら公式の **Anima Turbo LoRA** がある
- LoRA構文・重みは利用環境（ComfyUI/SAA）に合わせる

### ⑤ 重み付け構文について
- 公式は `(word:1.3)` のような強調構文に**言及していない**。制御は**タグ・自然文・@・安全タグ**で行うのが基本
- `(word:1.3)` の挙動はQwenエンコーダでは要検証。多用しない

### ⑥ ネガティブは短めでよい
SDXLのような大量固定ネガは不要（タグドロップアウト＆base特性）。基本は **公式推奨 ＋ 全年齢ブロック ＋ 解剖/手指エラー**くらいで十分。

---

## 完成例（ひよりあかね・Anima・SFW）

公式の並び順（品質/年代/安全 → 1girl/solo → @artist → 一般タグ → 自然文）に沿った例。

## ポジティブプロンプト

```
masterpiece, best quality, score_7, newest, highres, safe,
1girl, solo, @[好きなアーティスト],
heart-shaped pupils, heart in eyes, sparkling eyes, pink eyes,
long light pink hair, flowing hair strands, light eyebrows, soft blush,
smile, open mouth, off-shoulder sweater, pleated skirt, thighhighs,
hand brushing hair behind ear, slight back arch,
cherry blossoms, falling petals, soft lighting, light bloom,
from below, dynamic angle, detailed background.
A cheerful pink-haired girl with heart-shaped pupils smiles brightly as cherry petals swirl around her in the spring breeze.
```

## ネガティブプロンプト

```
worst quality, low quality, score_1, score_2, score_3, artist name,
nsfw, explicit, bad anatomy, bad hands, extra digits, missing fingers,
realistic, photorealistic, 3d, monochrome
```

**ポイント**
- 接頭は `masterpiece, best quality, score_7` ＋年代 `newest` ＋安全 `safe`
- ひよりあかねはOCなので character/series 無し → シグネチャー＋自然文1文で外見を固定
- `@[絵師名]` で画風を寄せる（@必須）
- セクシーは `off-shoulder` ＋ `slight back arch` ＋ `hand brushing hair behind ear` で全年齢内（§5）
- ネガに `nsfw, explicit` で露出を硬く止める
- もっと色気を出したいが全年齢は守りたいときは、ポジの `safe` を `sensitive` に変える（服は着たまま）

---

## 画風の一貫性（waiANIMA v10 実測ベース・重要）

同一モデル／同一LoRA／同一設定でも、**プロンプトの中身と長さだけで画風が大きく変わる**ことをユーザー検証（PNGメタデータ比較）で確認済み。シリーズ物（カレンダー等）を作るときは以下を守る。

### ① Qwen系は「トークン希釈」が起きる
- waiANIMA v10 は **Qwen-Imageベース**（CLIP: `qwen_3_06b` / VAE: `qwen_image_vae`）。テキストエンコーダの注意が**全トークンに分散**する
- 約20トークンのプロンプトなら LoRAトリガーが全体の5%を占めて効くが、約200トークンだと0.5%以下になり **LoRAが「壊れる」のではなく「薄まる」**
- → **スタイルLoRAを効かせたいときはプロンプトを短くする**のが最優先。盛れば盛るほどLoRAは消える

### ② 画材タグは効きすぎるので、LoRAと共存させない
- 自然言語寄りの画材指定がSDXL系よりずっと強く効く。`watercolor, oil painting, mixed media, painterly, visible brushstrokes, traditional media` は **`flatdesign_style` LoRA を押し切って**油彩・水彩寄りにする
- 末尾の自然文に「painted like a blend of watercolor and oil」と書くと効果がさらに増幅
- → 絵画調にしたいときは画材タグ、フラットにしたいときはLoRA。**混ぜない**

### ③ フラットデザインLoRA使用時のNGリスト（最重要）
`flatdesign_style` 系LoRAを使うときは、以下をポジ・ネガから**必ず排除**する。
- ネガの **`flat color`** → LoRAが出そうとするものを真正面から打ち消す。**これが一番まずい**。まずここを削る
- 画材系：`watercolor, oil painting, mixed media, painterly, visible brushstrokes, traditional media`
- 描き込み系：`highly detailed ~`, `gold embroidered floral outlines`, `intricate details`
- 光学効果系：`bokeh, lens flare, iridescent light, hazy glow, light bloom` （グラデと滲みを大量発生させる）
- 末尾の英文説明も**構図と被写体だけ**に絞る（画風を書かない）

### ④ 否定形タグは効かない
- `no lineart` は無視されて太い線画が出る。**Qwen系は否定形タグが効きにくい** → 線ありを前提に組む。トークンの無駄なので長文時は入れない方がよい

### ⑤ それでもLoRAが弱いとき
1. プロンプトを削る（最優先）
2. **LoRA重みを 1.3〜1.5 に上げる**
3. `(flatdesign_style:1.4)` で強調。**ComfyUIのCLIPTextEncodeなら重み構文はQwen系でも効く**
4. 背景を単色寄り・情報量少なめにする（塗る面積が減るとフラットさが出やすい。`face focus` のクローズアップが有利なのも同じ理由）

### ⑥ 推奨運用：短い固定ブロック＋差し替えブロック
```
[固定] (flatdesign_style:1.4), masterpiece, best quality, score_7, newest, highres, 安全タグ
[差替] キャラ核 / 衣装 / 背景 / ポーズ / カメラ / 短い自然文1文
```
シード以外で画風がブレたら、**まずプロンプト長とネガの `flat color` を疑う**。

---

## 3段階運用（LoRAの効かせ具合で作り分ける）

同じテーマでも「どこまでLoRAを効かせたいか」で最適なプロンプト長が違う。依頼時に段階の指定があればそれに従い、**指定が無ければ段階を1つ選んで出しつつ、他段階も出せる旨を一言添える**。複数段階をまとめて求められたら全部出す。

| | 段階1：LoRA考慮なし | 段階2：固定ブロック版 | 段階3：LoRA最優先 |
| --- | --- | --- | --- |
| 想定 | スタイルLoRA無し／絵画調で盛りたい | LoRAは使うが描写も盛りたい | フラット画風を確実に出す |
| 長さ | 200トークン超OK | 200トークン前後 | **60〜80トークン** |
| LoRAトリガー | 無し | 先頭に素置き（重み1.0） | `(trigger:1.4)` ＋ローダー1.3〜1.5 |
| 画材タグ | **盛る**（画風の主役） | 入れる（固定ブロックに含める） | **全排除**＋ネガに回す |
| `highly detailed` 系 | OK | OK | **排除** |
| 光学効果（bokeh/lens flare/hazy glow） | OK | OK | **排除** |
| ネガの `flat color` | OK | 入れない | 入れない |
| 末尾の自然文 | 画風まで書く | 画風まで書く | **構図と被写体だけ** |
| 背景 | 作り込む | 作り込む | `simple background` 寄り |
| 構図 | 自由 | 自由 | `upper body` 寄りが有利 |

**段階選択の目安**
- 「絵画っぽく」「幻想的に」→ 段階1
- 「LoRAは使うけど描写も落としたくない」→ 段階2（画風がブレたら段階3へ）
- 「LoRAが効かない」「画風を揃えたい」「シリーズ物」→ 段階3

**段階間で移行するときの手順**（1→3の順に効く）
1. ネガから `flat color` を削除
2. ポジから画材系・`highly detailed` 系・光学効果系を削除
3. 末尾の自然文から画風の記述を削除
4. プロンプト全体を削って60〜80トークンに
5. `(trigger:1.4)` ＋ローダー重み1.3〜1.5
6. `simple background` ＋ `upper body` に寄せる

---

### 段階1の例（LoRA考慮なし・夏の花火＋着物）

## ポジティブプロンプト

```
masterpiece, best quality, score_7, newest, highres, sensitive,
1girl, solo, big breasts, large breasts,
heart-shaped pupils, heart in eyes, sparkling eyes, pink eyes,
long light pink hair, hair tied up, loose hair tendrils on neck, light eyebrows, slightly pink cheeks, soft blush, half-lidded eyes, seductive gaze, gentle smile,
luxurious flower kimono, elegant long furisode sleeves, flowing silk fabric, soft ivory, sakura pink, wisteria purple, fresh leaf green and golden yellow color palette,
large peony flowers, blooming roses, lily of the valley, wisteria clusters, iris flowers, azalea blossoms, hydrangea buds, fresh green leaves and vines, scattered flower petals, gold embroidered floral outlines,
layered kimono collar, ornate obi sash, oversized decorative obi bow, floral brocade patterns, pearl and ribbon ornaments, graceful draping silhouette,
slightly loosened obi sash, off-shoulder kimono slip, one shoulder exposed, exposed nape of neck, kimono hem hiked up by movement, exposed ankle,
looking back over shoulder, three-quarter back view emphasizing nape and shoulder line, slight back arch, holding sleeve up,
sweat drops on cheek and neck, sheen of sweat on shoulder and collarbone, dewy glistening skin,
night, summer festival, standing on a wooden bridge, large fireworks bursting in the night sky, multiple fireworks,
rainbow colored fireworks light reflected on skin, iridescent light reflecting on silk kimono, fireworks light illuminating body from above, colorful rim light,
watercolor, oil painting, mixed media, painterly, visible brushstrokes, traditional media,
backlighting, light bloom, hazy glow, glowing haze, soft gradient night sky, deep indigo to violet gradient sky, ambient rainbow glow filling the air, floating light particles, floating embers, bokeh, lens flare,
surreal, dreamlike, fantasy atmosphere, ethereal, rich traditional Japanese aesthetics, romantic and feminine atmosphere, highly detailed floral artwork,
cowboy shot, from below, dynamic angle, looking at viewer.
A dreamy pink-haired girl with heart-shaped pupils glances back over her shoulder on a summer night, wearing a luxurious floral furisode kimono with a huge decorative obi bow. Enormous fireworks bloom in the dark sky behind her, and their rainbow-colored light scatters across her damp skin and the flowing silk in iridescent pink, purple and gold. The whole scene is painted like a blend of watercolor and oil, surreal and ethereal, with glowing petals and floating light filling the air.
```

## ネガティブプロンプト

```
worst quality, low quality, score_1, score_2, score_3, artist name,
nsfw, explicit, nude,
bad anatomy, bad hands, extra digits, missing fingers,
daytime, bright sky,
photorealistic, 3d, monochrome, flat color, lowres
```

---

### 段階2の例（固定ブロック版・同テーマ）

段階1の先頭に LoRAトリガーを足し、ネガから `flat color` を抜いたもの。**固定ブロック**＝`flatdesign_style, no lineart, masterpiece, best quality, score_7, newest, highres` ＋安全タグ＋画材タグ＋光源指定。ここを毎カット固定し、衣装・背景・ポーズだけ差し替えるとシリーズの画風が揃う。

## ポジティブプロンプト

```
flatdesign_style, no lineart,
masterpiece, best quality, score_7, newest, highres, sensitive,
（以下、段階1の例と同一。末尾の自然文まで含めてそのまま）
```

## ネガティブプロンプト

```
worst quality, low quality, score_1, score_2, score_3, artist name,
nsfw, explicit, nude,
bad anatomy, bad hands, extra digits, missing fingers,
daytime, bright sky,
photorealistic, 3d, monochrome, lowres
```

※段階2でも `no lineart` は実際には効かない（§④）。固定ブロックの一部として残しているだけなので、線ありを前提に組む。

---

### 段階3の例（LoRA最優先・同テーマ）

## ポジティブプロンプト

```
(flatdesign_style:1.4),
masterpiece, best quality, score_7, newest, highres, sensitive,
1girl, solo, large breasts,
heart-shaped pupils, heart in eyes, pink eyes, long light pink hair, hair tied up, soft blush, half-lidded eyes,
floral furisode kimono, long sleeves, peony and wisteria pattern, layered kimono collar,
exposed nape of neck, one shoulder exposed,
looking back over shoulder, hand near face,
night, simple background, fireworks, rainbow colored light on skin and kimono,
falling petals, petals everywhere, petals in foreground,
upper body, from below, looking at viewer.
A pink-haired girl in a furisode kimono looks back over her shoulder as petals fall and fireworks burst behind her.
```

## ネガティブプロンプト

```
worst quality, low quality, score_1, score_2, score_3, artist name,
nsfw, explicit, bad anatomy, bad hands, extra digits,
photorealistic, 3d, watercolor, oil painting, painterly, visible brushstrokes
```

**段階3で情報量が足りず寂しいとき**（フラットさを壊さない足し方）
- 花びらを散らす：`falling petals, petals everywhere, petals in foreground`（色を固定するなら `pink petals` / `white petals`）
- ❌ `blurry foreground`・`bokeh`・`hazy glow` で埋めるのはNG。フラットさが即座に壊れる
- `simple background` が強すぎて背景要素（花火など）まで消える場合は `dark background` に替える
