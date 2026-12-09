# Nano Banana 3 Skill

[English](./README.md) | [简体中文](./README.zh-CN.md) | 日本語

> 👉 こちらもどうぞ [AI Image Generator Skill](https://github.com/beatra-ai/ai-image-generator-skill)

Google の Gemini 画像モデル Nano Banana 3 で、テキストから画像を作ったり、手持ちの写真を最大4枚まで編集・合成したりできます。1K〜8K の PNG で、必要なら背景透過にも。Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw のどれからでもそのまま使えます。

> [!IMPORTANT]
> 生成には [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill) アカウントが必要で、クレジットを消費します。スキル自体のインストールは無料です。

| 項目 | 内容 |
| --- | --- |
| **できること** | Nano Banana 3 でテキストから画像を作り、写真の編集や最大4枚の合成もできます。背景透過PNG、1Kから8Kまで。 |
| **モデル** | Gemini Nano Banana 3 |
| **動作要件** | Python 3.10 以上と、`SKILL.md` を読み込めるエージェント |
| **費用** | インストールは無料。生成のたびに Beatra アカウントのクレジットを消費しますが、課金されるのは、その生成を明示的に依頼したとき、または確認カードを承認したときだけです。 |
| **対応エージェント** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="AI 生成した、散らかったキッチンカウンターに置かれた架空のビタミンC美容液 VELVRA のスマホ風スナップを、ボトルとラベルの文字はそのままに、濡れた黒いスレートとユーカリ、朝の光のシーンに編集。Beatra AI で生成。"></p>

*AI 生成した、散らかったキッチンカウンターに置かれた架空のビタミンC美容液 VELVRA のスマホ風スナップを、ボトルとラベルの文字はそのままに、濡れた黒いスレートとユーカリ、朝の光のシーンに編集。Beatra AI で生成。*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`nano-banana-3-studio`](skills/nano-banana-3-studio) | [SKILL.md](skills/nano-banana-3-studio/SKILL.md) | 0.1.3 |

このリポジトリは [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/nano-banana-3-studio) から自動的に公開されています。問題の報告はそちらへお願いします。

このスキルは `nano-banana-3` としても知られています（インストール名：`nano-banana-3-studio`）。

## インストール

[`skills`](https://skills.sh) CLI を使う場合：

```bash
npx skills add beatra-ai/nano-banana-3-skill
```

Claude Code プラグインとして：

```bash
claude plugin marketplace add beatra-ai/nano-banana-3-skill
claude plugin install nano-banana-3-studio@nano-banana-3-skill
```

Codex プラグインとして：

```bash
codex plugin marketplace add beatra-ai/nano-banana-3-skill
codex plugin add nano-banana-3-studio@nano-banana-3-skill
```

GitHub Copilot CLI プラグインとして：

```bash
copilot plugin marketplace add beatra-ai/nano-banana-3-skill
copilot plugin install nano-banana-3-studio@nano-banana-3-skill
```

Gemini CLI 拡張機能として：

```bash
gemini extensions install https://github.com/beatra-ai/nano-banana-3-skill
```

GitHub CLI を使う場合：

```bash
gh skill install beatra-ai/nano-banana-3-skill nano-banana-3-studio
```

または、このリポジトリをクローンして `skills/nano-banana-3-studio` を次の場所にコピーします：Claude Code は `~/.claude/skills/`、Cursor は `~/.cursor/skills/`、Codex は `~/.agents/skills/`、Windsurf は `~/.codeium/windsurf/skills/`、Cline は `~/.cline/skills/`、OpenClaw は `~/.openclaw/skills/`。

または、次の文をエージェントに貼り付けてください：

```text
https://github.com/beatra-ai/nano-banana-3-skill から nano-banana-3-studio スキル（フォルダ skills/nano-banana-3-studio）をインストールし、その SKILL.md に従って私の Beatra アカウントに接続してください。
```

## 作例

<p align="center"><img src="assets/demo-2.webp" width="800" alt="AI 生成した4枚の入力画像（美容液のスナップ、背景透過のバナナ宇宙飛行士ステッカー、カラーパレット、無人のビーチ）を1回のリクエストで夏の広告写真1枚に合成。VELVRA のラベル文字はそのまま。Beatra AI で生成。"></p>

*AI 生成した4枚の入力画像（美容液のスナップ、背景透過のバナナ宇宙飛行士ステッカー、カラーパレット、無人のビーチ）を1回のリクエストで夏の広告写真1枚に合成。VELVRA のラベル文字はそのまま。Beatra AI で生成。*

エージェントへの依頼例：

```text
./serum.jpg、./sticker.png、./palette.jpg、./beach.jpg を合成して 16:9 の夏の広告写真を1枚作って：ボトルはビーチの岩の上、バナナ宇宙飛行士は光沢のある小さな 3D マスコットにしてその横に浮かべて親指を立てさせ、小物はパレットの色で、ラベルの文字は変えずに、上部に見出し用の空を残して。
```

プロンプト：

```text
[image 1] A casual smartphone snapshot of a small amber glass dropper bottle of skincare serum standing on a plain white kitchen counter next to a kettle cable and a sponge, flat overhead indoor light, slightly cluttered and ordinary, not styled. The bottle has a black dropper cap and a cream paper label with the label text 'VELVRA' and 'Vitamin C Serum · 30 ml' printed in simple black letters, clearly readable. ||| [image 2, transparent background] A smiling banana astronaut sticker: a cartoon banana in a white space suit with a round glass helmet, waving one hand, thick white die-cut outline, flat cartoon shading, centered, on a transparent background, no shadow on the ground, nothing else in the frame. ||| [image 3] A top-down flat lay mood board of colour swatches on linen: paper squares in butter yellow, mint green, soft coral and cream, one dried palm leaf, natural daylight, nothing else. ||| [image 4] An empty tropical beach at golden hour: smooth sand, a flat sandstone rock in the foreground, calm turquoise sea and a clear sky, no people, photographic. ||| [combine] Image 1 is the VELVRA serum bottle. Image 2 is the banana astronaut mascot. Image 3 is the colour palette. Image 4 is the beach. Make one summer ad photo: the bottle from image 1 stands on the sandstone rock from image 4 at golden hour, the banana astronaut from image 2 floats beside it as a small glossy 3D mascot giving a thumbs up, and the props and light use the colours of image 3. Keep the bottle's shape, amber glass, black dropper cap and the label text 'VELVRA' and 'Vitamin C Serum · 30 ml' exactly as in image 1. Leave empty sky at the top for a headline. No other text.
```

<p align="center"><img src="assets/demo-3.webp" width="800" alt="架空の島のレトロな旅行ポスター。英語の見出しと、英語と中国語が混ざった下部の一行を指定どおりに描画。Beatra AI で生成。"></p>

*架空の島のレトロな旅行ポスター。英語の見出しと、英語と中国語が混ざった下部の一行を指定どおりに描画。Beatra AI で生成。*

エージェントへの依頼例：

```text
架空の島の 3:4 のレトロなシルクスクリーン風旅行ポスターを作って：崖の上の縞模様の灯台、上部に見出し「VISIT BANANA ISLAND」、下部に小さく「Ferries daily · 晨光码头」、それ以外の文字はなし。
```

プロンプト：

```text
A retro travel poster for a fictional island, flat screen-print style with bold simple shapes in teal, sunflower yellow and coral on cream paper. A striped lighthouse on a cliff above curling waves, a small sailboat on the horizon. Headline "VISIT BANANA ISLAND" in large bold cream letters across the top third. Small line "Ferries daily · 晨光码头" centered at the bottom. No other text.
```

<p align="center"><img src="assets/demo-4.webp" width="800" alt="4K ティアで生成したアマガエルのマクロ写真（5440 × 3060 ピクセル）。上は全体の縮小、下は拡大処理なしで等倍に切り出した部分（画像を開くと等倍で見られます）。Beatra AI で生成。"></p>

*4K ティアで生成したアマガエルのマクロ写真（5440 × 3060 ピクセル）。上は全体の縮小、下は拡大処理なしで等倍に切り出した部分（画像を開くと等倍で見られます）。Beatra AI で生成。*

エージェントへの依頼例：

```text
日の出に、露に濡れたバナナの葉にとまる緑のアマガエルのマクロ写真を 4K・16:9 で作って。水滴と葉脈はくっきりと。
```

プロンプト：

```text
A macro photograph of a bright green tree frog resting on a dew-covered banana leaf at sunrise, every water droplet reflecting warm light, fine leaf veins in sharp focus, shallow depth of field with a soft golden background.
```

## 入力と出力

| | 種類 | 形式 | 仕様 |
| --- | --- | --- | --- |
| **入力** | テキスト：プロンプト、または変えたいところ | — | — |
| **入力** | 画像：編集する写真、または参考画像（任意） | JPG、PNG、WEBP | 1 リクエストあたり最大 4 枚／1 ファイル最大 20 MB |
| **出力** | 画像：画像1枚（背景透過も可） | PNG | 1 リクエストにつき 1 枚／1K、2K、4K、8K／アスペクト比 1:1、4:5、5:4、3:4、4:3、2:3、3:2、9:16、16:9、7:3、1:4、4:1、1:8、8:1 |

## 技術仕様と出力上限

2026-12-09 時点。最新の一覧：https://docs.beatra.ai/ja/docs/models

- **アップロード** — 1 ファイルあたり最大 100 MB。下記の各モデルの入力制限も適用されます
- **テキストから画像** — 1 モデル（Gemini Nano Banana 3）／PNG／1 リクエストあたり最大 1 枚／キャンバス最大 67.1 MP
  - 67.1 MP（8K ティア）：Gemini Nano Banana 3（1 リクエストにつき 1 枚）
- **画像編集** — 1 モデル（Gemini Nano Banana 3）／PNG／1 リクエストあたり最大 1 枚／キャンバス最大 67.1 MP
  - 67.1 MP（8K ティア）：Gemini Nano Banana 3（1 リクエストにつき 1 枚）
  - 入力画像：1 リクエストあたり最大 4 枚、各 20 MB／JPEG、PNG、WEBP
- **画像から画像** — 1 モデル（Gemini Nano Banana 3）／PNG／1 リクエストあたり最大 1 枚／キャンバス最大 67.1 MP
  - 67.1 MP（8K ティア）：Gemini Nano Banana 3（1 リクエストにつき 1 枚）
  - 入力画像：1 リクエストあたり最大 4 枚、各 20 MB／JPEG、PNG、WEBP

## 得られるもの

- **ひと言で写真を編集** — 背景、光、服、看板の文字など、変えたいところを伝えると、その変更を加えた写真が届きます。
- **最大4枚を1枚に** — 商品をシーンに置く、モデルに自分の服を着せる、別々の写真の人物と場所をひとつの画面にまとめる、といった使い方ができます。
- **背景透過と8K** — ステッカー、ロゴ、商品の切り抜きを背景なしのPNGで。印刷用には最大8Kまで作れます。

## 活用シーン

- **商品画像とEC出品** — 商品を白背景、雰囲気のあるシーン、または透過背景に置いて、ショップや広告にそのまま使えます。
- **ステッカー、ロゴ、アイコン** — 背景透過のアートワークを作り、どんなデザインにもすぐ重ねられます。
- **ポスターとSNS画像** — 各プラットフォームの比率で、ポスター、カバー、サムネイルを文字入りで作れます。
- **写真の編集** — 手持ちの写真の背景、季節、光、服装を変えられます。

## よくある質問

### Nano Banana 3 で何が作れますか？

テキストから新しい画像を作る、手持ちの写真を編集する、最大4枚の画像を1枚の新しい画像にまとめる、の3通りです。1回の依頼で完成したPNGが1枚届きます。

### Nano Banana 3 の画像はどこまで大きくできますか？

1K、2K、4K、8K から選べます。画面やSNSには2Kで十分で、印刷や大型ディスプレイには4Kか8Kが向いています。

### 背景透過のPNGは作れますか？

はい。背景透過を指定すると背景のないPNGが届き、ステッカー、ロゴ、商品の切り抜きにそのまま使えます。

### どんな比率を選べますか？

1:1、4:5、5:4、3:4、4:3、2:3、3:2、9:16、16:9、7:3、1:4、4:1、1:8、8:1 の14種類です。写真の編集では元の比率のままになり、別の比率も指定できます。

### 1枚の画像に何枚の参考画像を使えますか？

最大4枚です。写真の編集では、1枚目が編集する写真で、残りが参考になります。

## 更新とセキュリティ

2026 年 10 月のリリース以降、このスキルに自動更新機能はありません。インストールしたファイルだけを実行し、
自動的に置き換えることはありません。更新はインストールに使ったツール（`npx skills update nano-banana-3-studio` または
`gh skill update nano-banana-3-studio`）で行ってください。詳細はスキル内の `references/updates-and-security.md` を参照してください。

## ライセンス

このリポジトリのスキルファイル（`SKILL.md`、リファレンス、スクリプト）とこの README は [MIT-0](LICENSE) で提供しています。商用を含め、自由に使用・改変・再配布でき、クレジット表記は不要です。

生成は Beatra のクラウドサービスで行われ、[Beatra 利用規約](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill)が適用されます。

## リンク

- スキルページ — https://beatra.ai/skills/nano-banana-3-studio?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill
- ウェブサイト — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill
- ドキュメント — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill
- コンソール — https://console.beatra.ai
- AI エージェント向け — https://beatra.ai/llms.txt （インデックス）· https://beatra.ai/llms-full.txt （全スキルを 1 ファイルに）
