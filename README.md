# moss-image-craft

MOSS-Image（OpenMOSS の文字を描ける 5B text-to-image）を Mac で動かし、セリフ入りの4コマ・8コマ漫画、文字入りポスター、OGP・サムネイル、成人向けイラストまでを作る、AIエージェント用のスキルです。
mflux・moss-image-mlx・ComfyUI の3通りの動かし方、漫画とバナーの JSON プロンプトの作り方、既知の不具合の直し方が入っています。

## 入れ方

### npx skills

```bash
npx skills add hiyori-akane/skill-marketplace --skill moss-image-craft
```

### Claude Code のプラグイン

```
/plugin marketplace add hiyori-akane/skill-marketplace
/plugin install moss-image-craft@skill-marketplace
```

## ライセンス

MIT License（`LICENSE`）

## 一緒に入っているスキル

- `hiyori-akane-voice` — ひよりあかねの文体で文章を書く
- `hiyori-prompt-craft` — ひよりあかね向けの画像生成プロンプト（SDXL / Anima）

```bash
npx skills add hiyori-akane/skill-marketplace --skill hiyori-akane-voice
npx skills add hiyori-akane/skill-marketplace --skill hiyori-prompt-craft
```

```
/plugin install hiyori-akane-voice@skill-marketplace
/plugin install hiyori-prompt-craft@skill-marketplace
```
