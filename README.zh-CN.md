# Nano Banana 3 Skill

[English](./README.md) | 简体中文 | [日本語](./README.ja.md)

> 👉 也看看 [AI Image Generator Skill](https://github.com/beatra-ai/ai-image-generator-skill)

用谷歌的 Gemini 图像模型 Nano Banana 3（纳米香蕉）一句话生成图片，或修改、合成最多 4 张照片，出 1K 到 8K 的 PNG，需要时也能出透明背景，在 Claude Code、Cursor、Codex、Windsurf、Cline 或 OpenClaw 里直接完成。

> [!IMPORTANT]
> 生成需要 [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill) 账号并消耗积分，安装本身不收费。

| 问题 | 回答 |
| --- | --- |
| **能做什么** | 用 Nano Banana 3（纳米香蕉）一句话生成图片，或修改、合成最多 4 张照片，可出透明背景 PNG，1K 到 8K 高清。 |
| **底层模型** | Gemini Nano Banana 3 |
| **运行要求** | Python 3.10+，以及能加载 `SKILL.md` 的 Agent |
| **费用** | 安装免费。每次生成消耗 Beatra 账号积分，只有你明确要求这次生成或批准确认卡后才会付费。 |
| **支持的 Agent** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="先用 AI 生成一张手机随手拍风格的照片：虚构品牌 VELVRA 的维生素 C 精华放在杂乱的厨房台面上，再把它改成湿漉漉的黑石板、桉树枝和晨光的场景，瓶身和标签文字保持不变。由 Beatra AI 生成。"></p>

*先用 AI 生成一张手机随手拍风格的照片：虚构品牌 VELVRA 的维生素 C 精华放在杂乱的厨房台面上，再把它改成湿漉漉的黑石板、桉树枝和晨光的场景，瓶身和标签文字保持不变。由 Beatra AI 生成。*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`nano-banana-3-studio`](skills/nano-banana-3-studio) | [SKILL.md](skills/nano-banana-3-studio/SKILL.md) | 0.1.3 |

本仓库由 [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/nano-banana-3-studio) 自动发布，问题请到那里反馈。

该 Skill 也常被称为 `nano-banana-3`（安装名为 `nano-banana-3-studio`）。

## 安装

使用 [`skills`](https://skills.sh) CLI：

```bash
npx skills add beatra-ai/nano-banana-3-skill
```

作为 Claude Code 插件：

```bash
claude plugin marketplace add beatra-ai/nano-banana-3-skill
claude plugin install nano-banana-3-studio@nano-banana-3-skill
```

作为 Codex 插件：

```bash
codex plugin marketplace add beatra-ai/nano-banana-3-skill
codex plugin add nano-banana-3-studio@nano-banana-3-skill
```

作为 GitHub Copilot CLI 插件：

```bash
copilot plugin marketplace add beatra-ai/nano-banana-3-skill
copilot plugin install nano-banana-3-studio@nano-banana-3-skill
```

作为 Gemini CLI 扩展：

```bash
gemini extensions install https://github.com/beatra-ai/nano-banana-3-skill
```

使用 GitHub CLI：

```bash
gh skill install beatra-ai/nano-banana-3-skill nano-banana-3-studio
```

也可以克隆本仓库，把 `skills/nano-banana-3-studio` 复制到 `~/.claude/skills/`（Claude Code）、`~/.cursor/skills/`（Cursor）、`~/.agents/skills/`（Codex）、`~/.codeium/windsurf/skills/`（Windsurf）、`~/.cline/skills/`（Cline）或 `~/.openclaw/skills/`（OpenClaw）。

或者把下面这段话发给你的 Agent：

```text
从 https://github.com/beatra-ai/nano-banana-3-skill 安装 nano-banana-3-studio skill（目录 skills/nano-banana-3-studio），然后按它的 SKILL.md 连接我的 Beatra 账号。
```

## 效果示例

<p align="center"><img src="assets/demo-2.webp" width="800" alt="四张 AI 生成的输入图（精华随手拍、透明背景的香蕉宇航员贴纸、配色板、无人的海滩）在一次请求里合成一张夏日广告图，VELVRA 标签文字保持不变。由 Beatra AI 生成。"></p>

*四张 AI 生成的输入图（精华随手拍、透明背景的香蕉宇航员贴纸、配色板、无人的海滩）在一次请求里合成一张夏日广告图，VELVRA 标签文字保持不变。由 Beatra AI 生成。*

在你的 Agent 里这样说：

```text
把 ./serum.jpg、./sticker.png、./palette.jpg 和 ./beach.jpg 合成一张 16:9 的夏日广告图：瓶子立在海滩的岩石上，香蕉宇航员做成小小的亮面立体吉祥物，飘在旁边竖大拇指，道具用配色板的颜色，标签文字不变，顶部留出天空放标题。
```

提示词：

```text
[image 1] A casual smartphone snapshot of a small amber glass dropper bottle of skincare serum standing on a plain white kitchen counter next to a kettle cable and a sponge, flat overhead indoor light, slightly cluttered and ordinary, not styled. The bottle has a black dropper cap and a cream paper label with the label text 'VELVRA' and 'Vitamin C Serum · 30 ml' printed in simple black letters, clearly readable. ||| [image 2, transparent background] A smiling banana astronaut sticker: a cartoon banana in a white space suit with a round glass helmet, waving one hand, thick white die-cut outline, flat cartoon shading, centered, on a transparent background, no shadow on the ground, nothing else in the frame. ||| [image 3] A top-down flat lay mood board of colour swatches on linen: paper squares in butter yellow, mint green, soft coral and cream, one dried palm leaf, natural daylight, nothing else. ||| [image 4] An empty tropical beach at golden hour: smooth sand, a flat sandstone rock in the foreground, calm turquoise sea and a clear sky, no people, photographic. ||| [combine] Image 1 is the VELVRA serum bottle. Image 2 is the banana astronaut mascot. Image 3 is the colour palette. Image 4 is the beach. Make one summer ad photo: the bottle from image 1 stands on the sandstone rock from image 4 at golden hour, the banana astronaut from image 2 floats beside it as a small glossy 3D mascot giving a thumbs up, and the props and light use the colours of image 3. Keep the bottle's shape, amber glass, black dropper cap and the label text 'VELVRA' and 'Vitamin C Serum · 30 ml' exactly as in image 1. Leave empty sky at the top for a headline. No other text.
```

<p align="center"><img src="assets/demo-3.webp" width="800" alt="一张虚构海岛的复古旅行海报，英文大标题和中英混排的底部小字都按要求写对。由 Beatra AI 生成。"></p>

*一张虚构海岛的复古旅行海报，英文大标题和中英混排的底部小字都按要求写对。由 Beatra AI 生成。*

在你的 Agent 里这样说：

```text
做一张 3:4 的复古丝网印刷风旅行海报，主题是一座虚构的海岛：悬崖上一座条纹灯塔，顶部大标题「VISIT BANANA ISLAND」，底部一行小字「Ferries daily · 晨光码头」，不要别的文字。
```

提示词：

```text
A retro travel poster for a fictional island, flat screen-print style with bold simple shapes in teal, sunflower yellow and coral on cream paper. A striped lighthouse on a cliff above curling waves, a small sailboat on the horizon. Headline "VISIT BANANA ISLAND" in large bold cream letters across the top third. Small line "Ferries daily · 晨光码头" centered at the bottom. No other text.
```

<p align="center"><img src="assets/demo-4.webp" width="800" alt="一张 4K 档生成的树蛙微距照（5440 × 3060 像素），上面是缩小后的整张图，下面是按原始像素裁出的局部，没有放大（点开图片可看原尺寸）。由 Beatra AI 生成。"></p>

*一张 4K 档生成的树蛙微距照（5440 × 3060 像素），上面是缩小后的整张图，下面是按原始像素裁出的局部，没有放大（点开图片可看原尺寸）。由 Beatra AI 生成。*

在你的 Agent 里这样说：

```text
做一张 4K、16:9 的微距照：日出时一只绿色树蛙趴在挂满露水的香蕉叶上，水珠和叶脉要清晰。
```

提示词：

```text
A macro photograph of a bright green tree frog resting on a dew-covered banana leaf at sunrise, every water droplet reflecting warm light, fine leaf veins in sharp focus, shallow depth of field with a soft golden background.
```

## 输入与输出

| | 类型 | 格式 | 规格 |
| --- | --- | --- | --- |
| **输入** | 文本：一句话描述，或者要改的地方 | — | — |
| **输入** | 图片：要修改的照片或参考图（可选） | JPG、PNG、WEBP | 单次最多 4 张；单个文件最大 20 MB |
| **输出** | 图片：一张图片，可选透明背景 | PNG | 单次 1 张；1K、2K、4K、8K；画幅 1:1、4:5、5:4、3:4、4:3、2:3、3:2、9:16、16:9、7:3、1:4、4:1、1:8、8:1 |

## 技术规格与输出限制

截至 2026-12-09。实时列表：https://docs.beatra.ai/zh/docs/models

- **上传** — 单个文件最大 100 MB；同时适用下方各模型的输入限制
- **文生图** — 1 个模型（Gemini Nano Banana 3）；PNG；单次最多 1 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
- **图片编辑** — 1 个模型（Gemini Nano Banana 3）；PNG；单次最多 1 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
  - 输入图片：单次最多 4 张，每张 20 MB；JPEG、PNG、WEBP
- **图生图** — 1 个模型（Gemini Nano Banana 3）；PNG；单次最多 1 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
  - 输入图片：单次最多 4 张，每张 20 MB；JPEG、PNG、WEBP

## 为什么用 Beatra，而不是直接调用模型 API

- **一个账号用到本 skill 的全部模型** — 文生图 1；图片编辑 1；图生图 1（Gemini Nano Banana 3）（截至 2026-12-09），一次 Beatra 登录即可使用，不必分别管理各家模型的 key。
- **花不花钱由你决定** — 只有你明确要求这次生成，或批准显示实时积分估算的确认卡后才会付费。
- **先策划，再生成** — skill 先帮你规划、指导和检查，再在 Beatra 上生成。
- **文件可以核验** — `skills/` 下的每个文件都与 cdn.beatra.ai 上的发布归档逐字节一致，每次推送前用 SHA-256 校验；另外只多一个 `install-source.json`，标明这份来自 GitHub。
- **更新由你掌控** — 不含自更新程序；用安装时的工具更新。
- **在你的 Agent 里运行** — Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw。

## 你能得到什么

- **一句话改图** — 说清楚要改什么，比如背景、光线、衣服或招牌上的字，就能拿回改好的照片。
- **最多 4 张图合成一张** — 把产品放进场景，给模特换上你的衣服，或者把几张照片里的人物和地点放进同一个画面。
- **透明背景和 8K** — 贴纸、Logo、商品抠图都能直接出透明背景 PNG，要印刷的大图可以做到 8K。

## 适用场景

- **商品图和电商主图** — 把商品放到干净的白底、有氛围的场景或透明背景上，直接用于店铺和广告。
- **贴纸、Logo 和图标** — 做透明背景的图案，放进任何设计里都不用再抠图。
- **海报和社交配图** — 按各平台常用的比例做海报、封面和配图，写上你要的文字。
- **照片修改** — 给已有的照片换背景、换季节、换光线，或者换一身衣服。

## 常见问题

### Nano Banana 3 能做什么？

可以用一句话生成新图片，修改你已有的照片，或者把最多 4 张图合成一张新图。每次出一张 PNG 成图。

### Nano Banana 3 的图片最大能做多大？

可选 1K、2K、4K 和 8K。日常配图用 2K 就够，印刷和大屏展示可以选 4K 或 8K。

### 能出透明背景的 PNG 吗？

能。说要透明背景，拿到的就是没有背景的 PNG，可以直接做贴纸、Logo 和商品抠图。

### 可以选哪些画面比例？

一共 14 种：1:1、4:5、5:4、3:4、4:3、2:3、3:2、9:16、16:9、7:3、1:4、4:1、1:8 和 8:1。修改照片时默认保持原图比例，也可以换成别的比例。

### 一张图最多能用几张参考图？

最多 4 张。修改照片时，第一张是要改的照片，其余几张用来参考。

## 更新与安全

自 2026 年 10 月的版本起，本 skill 不再包含自更新程序：它只运行你安装的文件，从不自行替换。
请用安装时的工具更新——`npx skills update nano-banana-3-studio` 或 `gh skill update nano-banana-3-studio`。
详见 skill 内的 `references/updates-and-security.md`。

## 许可证

本仓库的 Skill 文件（`SKILL.md`、参考文档和脚本）与本 README 采用 [MIT-0](LICENSE) 许可：可自由使用、修改和再分发，包括商用，无需署名。

内容生成在 Beatra 云端完成，适用 [Beatra 服务条款](https://www.beatra.cn/terms?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill)。

## 相关链接

- Skill 详情页 — https://www.beatra.cn/skills/nano-banana-3-studio?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill
- 官网 — https://www.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill
- 文档 — https://docs.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill
- 控制台 — https://console.beatra.cn
- 给 AI Agent 读的说明 — https://www.beatra.cn/llms.txt （索引）· https://www.beatra.cn/llms-full.txt （全部 skill 合成一个文件）

- 微信小程序 — 国内用户微信扫码使用

<img src="assets/beatra-mini-program-qr.jpg" alt="Beatra 微信小程序码" width="160">
