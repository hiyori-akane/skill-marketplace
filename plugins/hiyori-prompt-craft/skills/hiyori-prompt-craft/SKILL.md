---
name: hiyori-prompt-craft
description: ひよりあかね（Hiyori Akane）系コンテンツ向けに画像生成プロンプト（ポジティブ＋ネガティブ）を生成・改良する統合スキル。SDXL系（Illustrious/NoobAI/waiIllustrious）とAnima系（Anima/waiANIMA）の両対応。ユーザーが「SDXLのプロンプトを作って」「Animaのプロンプトを作って」「○○のテーマでプロンプトを書いて」「SDXL用に直して」「Anima用に直して」「プロンプトを改善して」「SDXLプロンプト」「Animaプロンプト」「waiANIMA」「Stable Diffusion XL prompt」「あかね用のプロンプト」などと言ったら必ず使う。まずモデルを判別し、SDXLならreferences/sdxl.md、Animaならreferences/anima.mdを読んでから、ひよりあかね（ピンク髪・ハート目・全年齢エロ可愛い）の一貫性を保ってコピペ可能な完成プロンプトを出力する。Text-to-Image生成・LoRA指定・カメラワーク・ライティング・@アーティスト指定・タグ順序の話題が出たときも積極的に使う。
---

# ひよりあかね Prompt Craft（SDXL / Anima 両対応）

ひよりあかね（Hiyori Akane）系コンテンツ向けに、画像生成プロンプトを生成・改良する統合スキル。

**設計方針**：モデルが変わっても効く「キャラの核・映えのコツ・全年齢エロ可愛いのさじ加減」はこの SKILL.md に集約。モデル固有の作法（品質タグ・タグ順序・LoRA構文・ネガティブの組み方）は `references/` に分離している。価値の高い共通ノウハウを一箇所で育てるための構成。

---

## 0. 最初にやること：モデルを判別してリファレンスを読む

プロンプト作成・改良の依頼が来たら、**まずどのモデル向けかを判別**し、**該当するリファレンスを最後まで読んでから**組み立てる。

| 判別の手がかり | 読むリファレンス |
| --- | --- |
| SDXL / Illustrious / NoobAI / waiIllustrious / Forge / WebUI、`<lora:...>` 構文、Pony系の話 | `references/sdxl.md` |
| Anima / waiANIMA / Qwenエンコーダ / SAAのDiffusionモード / @アーティスト / タグ順序公式 の話 | `references/anima.md` |

- **判別できないとき**：直近の会話文脈から推測する（例：「waiANIMA」「SAAのDiffusion」が出ていれば Anima、「waiIllustrious」「Forge」なら SDXL）。それでも不明なら、どちらのモデル向けか一言だけ確認する。
- リファレンスには「品質タグ・タグの並べ方・LoRA・ネガティブの作法・モデル固有のNG・完成例」が入っている。この SKILL.md の共通ノウハウと**両方を合わせて**最終プロンプトを作る。

---

## 1. キャラクターの核（共通・絶対固定）

ひよりあかね＝**ピンク髪・ハート目・全年齢エロ可愛い**のオリジナルキャラ。どのモデルでも下記は維持する。

**シグネチャータグ**（小文字・スペース区切り。SDXL/Anima両方でそのまま使える）：

- 髪：`long light pink hair, flowing hair strands`
- 目（**ハート目は必須**）：`heart-shaped pupils, heart in eyes, sparkling eyes, pink eyes`
- 顔：`light eyebrows, slightly pink cheeks, soft blush`
- ベース：`1girl, solo`

**絶対ルール**

- ❌ ハート目を外さない（`heart-shaped pupils, heart in eyes` は落ち着いたテーマでも必ず入れる）
- ❌ ピンク髪を変えない
- ❗ ひよりあかねは**Danbooruに存在しないオリジナルキャラ**。よって `character` タグ・`series` タグは無い。→ 外見はシグネチャータグ（＋Animaなら自然文）で**描写して**作る。

---

## 2. 基本方針（共通）

- **キャラの一貫性を維持**：上記シグネチャーは固定。テーマで変えるのはシチュ・衣装・ポーズ・背景・ライティング・カメラ
- **コピペ可能な形で出す**：ポジティブとネガティブを別々のコードブロックで。説明文は最小限
- **「映え」を狙う**：SNS映え・バズり狙いの構図／配色／ポーズを優先。ありきたりな正面棒立ちは避ける
- **ダイナミック優先**：動きのあるポーズ、風になびく髪・スカート、見上げ／煽りアングル
- **セクシー必須（全年齢内）**：「可愛い」だけで終わらせず、毎回エロ可愛いの「エロ」側を意識的に盛る（さじ加減は §5）

---

## 3. 出力フォーマット（共通）

必ず以下の形で出力する（コピペしやすさ最優先、説明は最小限）。中身の具体（品質タグ・並び順・LoRA）はモデルのリファレンスに従う。

````
## ポジティブプロンプト

```
（ここにポジティブプロンプト）
```

## ネガティブプロンプト

```
（ここにネガティブプロンプト）
```
````

---

## 4. Tips集（共通）— 映え＆可愛さ＆ダイナミックさ

良いプロンプトを作るためのヒント。新しい発見があったら追記して自己改善する（§7）。

### 構図・カメラワーク（ダイナミックさを出す）
- **ローアングル見上げ**：`from below, looking up at viewer, dynamic angle` で躍動感
- **ダッチアングル**：`dutch angle, tilted camera`
- **動きのあるポーズ**：走る、ジャンプ、振り返り、髪をかきあげる、スカートを押さえる
- **風の演出**：`wind blowing, hair fluttering, skirt fluttering, petals flying` でレイヤーを増やす
- **手前ボケ前景**：`foreground blur, foreground bokeh` で奥行き

### 「映え」を出す要素
- **光の演出を盛る**：`god rays, light particles, lens flare, light bloom, sparkles, glitter`
- **色対比**：パステルベースに1色だけ強い色（夕焼けのオレンジ、ネオンのピンク等）
- **シーズン要素**：桜、紫陽花、向日葵、紅葉、雪、イルミネーション
- **マジックアワー**：`golden hour, blue hour, magic hour` は鉄板で映える

### 「可愛さ」を盛る要素
- **小物**：リボン、フリル、レース、ぬいぐるみ、お菓子、花、ハートの装飾
- **ハンドジェスチャー**：ハート、ピース、頬に手、口元に指
- **頬の赤み**：`soft blush, pink cheeks, slightly flushed cheeks`
- **目のキラキラ**：`sparkling eyes, starry eyes, shiny pupils, glossy eyes`

### シチュエーション別の鉄板テク

**和装（浴衣・着物・巫女）系の色気**
- うなじ露出が最強：`exposed nape of neck, hair tied up, hair pulled back`
- 振り返り構図と相性◎：`looking back over shoulder, three-quarter back view emphasizing nape and shoulder line`
- 着崩れ感（露出ラインは越えない）：`slightly loosened obi sash, off-shoulder yukata slip, one shoulder exposed, yukata hem hiked up by movement, exposed ankle`
- 後れ毛：`loose hair tendrils on neck, stray hair strands on neck`

**夏・暑い季節の色気（汗・光反射）**
- `sweat drops on cheek and neck, sheen of sweat on shoulder and collarbone`
- `sweat-damp hair clinging to skin, dewy glistening skin, glossy skin`
- 夜＋光源（花火・提灯・ネオン）：`fireworks light illuminating body from above, multiple fireworks reflected on skin`

**洋装（カフェ・室内）系の色気**
- 体のラインを出す：`tight fitting clothes, body-hugging fabric, oversized shirt with body line visible`
- 小さな露出：`off-shoulder, bare shoulders, exposed collarbone, crop top showing navel`
- 絶対領域：`thighhighs, zettai ryouiki, lace trim stockings`
- アクセント：`black ribbon choker, neck ribbon, gold chain necklace`

**変身・ファンタジー系の色気**
- 衣装形成の瞬間：`light ribbons partially covering skin in transformation, ribbons trailing across body`
- 浮遊・反らせ：`floating mid-air, weightless pose, pronounced back arch, hips tilted`
- 肌のツヤ：`glowing skin, light sheen on shoulders and thighs`

### 衣装のバリエーション例
- 春：ニットカーディガン、シフォンブラウス、プリーツスカート、麦わら帽子
- 夏：白ワンピース、リネンシャツ、ショートパンツ、サンダル、ストローハット
- 秋：ベレー帽、ロングカーディガン、チェックスカート、ローファー
- 冬：ダッフルコート、マフラー、ニーハイブーツ、手袋
- イベント：浴衣、サンタコス、ハロウィンコス、メイド服、制服アレンジ

---

## 5. 「全年齢エロ可愛い」のさじ加減（共通・最重要）

**「可愛い」だけだと弱い**。全年齢の範囲内で**色気・セクシーさ**を毎回意識して入れる。露出ではなく「ちらり／ふわり／肌の透け感／しぐさ」で表現する。

**ポーズ・しぐさで色気を出す（推奨）**
- `slight back arch, arched back` 軽く反らせる
- `legs slightly crossed, knees touching, inner thighs visible` 内ももチラ見せ
- `hand on hip, hand brushing hair behind ear` 手の動きで艶っぽさ
- `bending forward slightly, looking back over shoulder` 振り返り・前傾
- `finger near lips, finger on chin` 口元の演出
- `arms behind back, stretching pose` 胸のラインを強調
- `half-lidded eyes, seductive gaze, sultry expression` 目線で誘う

**衣装で色気を出す（推奨）**
- `off-shoulder, bare shoulders, exposed collarbone` 肩・鎖骨
- `tight fitting clothes, form-fitting outfit` 体のライン
- `crop top, bare midriff, navel visible` お腹チラ見せ
- `mini skirt, skirt lift by wind` ミニスカ＋風
- `thighhighs, garter belt visible, zettai ryouiki` 絶対領域
- `sheer stockings, lace details` 透け感・レース
- `wet hair, glistening skin, sweat drops` 濡れ感・汗
- `swimsuit, bikini, school swimsuit` 水着系（露出ではなく可愛さで）

**OKライン（全年齢内）**
- うなじ、肩、鎖骨、二の腕、お腹のちょっとした露出
- 内もも、絶対領域、足首、ふくらはぎ
- 胸のライン（服の上からのシルエット）
- 体に密着した衣装、汗で透ける程度の濡れ感
- お風呂上がり・湯気・タオル巻き（タオルはしっかり巻く）

**NGライン（必ず避ける）**
- 胸の谷間 `cleavage` の直接的な強調
- 下着が見える `panties visible, underwear visible`
- 過度な露出 `exposed breasts, nude, topless`
- はだけた服 `unbuttoned, open shirt`
- 透けて中身が見える `see-through, transparent clothes`

**実装のコツ**
- セクシー要素は**最低2つ**入れる（ポーズ1つ＋衣装1つの組み合わせ推奨）
- 「ハート目」「キラキラ」「可愛さ」と**両立**させる（あくまでエロ可愛い、エロだけにしない）
- 露出を硬く止める仕組みはモデルで違う：SDXLはネガティブにNSFW除外、Animaはポジに `safe`／`sensitive`＋ネガに `nsfw, explicit`（→各リファレンス参照）

---

## 6. 改造ワークフロー（共通）

「○○のテーマでプロンプトを作って」と言われたら：

1. **モデルを判別**してリファレンスを読む（§0）
2. **テーマを分解**：シーン（場所・時間・季節）／ムード／衣装の方向性／ポーズ・表情のニュアンス
3. **ダイナミック寄りに振る**：棒立ち回避、風・光・粒子のレイヤーを1つ以上、真正面以外のアングル
4. **映え＆可愛い＆セクシーを意識**：Tips（§4）を2〜3個、色対比 or 光演出 or 小物のいずれか必須、セクシー要素を最低2つ（§5）
5. **ハート目を維持**
6. **モデル固有の組み立て**：品質タグ・タグ順序・LoRA・ネガティブはリファレンスに従う
   - Anima系でスタイルLoRA（`flatdesign_style` 等）が絡むときは、**プロンプト長でLoRAの効きが決まる**ため `references/anima.md` の「3段階運用」から段階を選ぶ。指定が無ければ1段階を選んで出し、他段階も出せる旨を一言添える
7. **NGチェック**：強調表現の扱いはOK？／棒立ちじゃない？／ハート目入ってる？／エロ可愛さ入ってる？（可愛いだけになってない？）／露出がNGライン越えてない？／全年齢の安全タグ運用は正しい？
8. **出力**：§3のフォーマットでポジ／ネガをコードブロックで。説明は最小限

---

## 7. 自己改善

ユーザーから出力への指摘があったら、SKILL.mdまたはリファレンスを直接編集して更新する。

- **共通の知見**（キャラ核・Tips・さじ加減・NG/OKライン・ワークフロー）→ この **SKILL.md** に追記
- **モデル固有の知見**（品質タグ・タグ順序・LoRA・ネガティブ作法・モデル固有のNG）→ **`references/sdxl.md` または `references/anima.md`** に追記
- 「○○がダメ」「△△が良い」→ NG/コツに追記。「□□で映える」→ Tipsに追記
- このスキルはリポジトリ（hiyori-akane/skill-marketplace の plugins/hiyori-prompt-craft/skills/hiyori-prompt-craft/）で管理している。更新はそこの SKILL.md と `references/` 配下を編集する
- 編集後、どのファイルに何を追記したかを一言で伝える（リポジトリへの反映が必要なことも添える）
