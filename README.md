# Nano Banana 3 Skill

English | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

> 👉 See also [AI Image Generator Skill](https://github.com/beatra-ai/ai-image-generator-skill)

Make images with Nano Banana 3, Google's Gemini image model: start from a text prompt, or edit and combine up to four of your photos, and get PNGs from 1K to 8K, with a transparent background when you need one, from inside Claude Code, Cursor, Codex, Windsurf, Cline, or OpenClaw.

> [!IMPORTANT]
> Rendering needs a [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill) account and uses credits. The skill itself is free to install.

| Question | Answer |
| --- | --- |
| **What it does** | Make Nano Banana 3 images from a text prompt, or edit and combine up to four of your photos, with transparent PNGs and sizes from 1K to 8K. |
| **Models** | Gemini Nano Banana 3 |
| **Requirements** | Python 3.10+ and an agent that loads `SKILL.md` |
| **Cost** | Free to install. Each render uses credits on your Beatra account, and paid steps run only when you ask for that exact render or approve its card. |
| **Works with** | Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="An AI-generated phone snapshot of a fictional vitamin C serum, VELVRA, on a cluttered kitchen counter, edited so the bottle stands on a wet black slate with eucalyptus and morning light while the bottle and its label text stay unchanged. AI-generated with Beatra."></p>

*An AI-generated phone snapshot of a fictional vitamin C serum, VELVRA, on a cluttered kitchen counter, edited so the bottle stands on a wet black slate with eucalyptus and morning light while the bottle and its label text stay unchanged. AI-generated with Beatra.*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`nano-banana-3-studio`](skills/nano-banana-3-studio) | [SKILL.md](skills/nano-banana-3-studio/SKILL.md) | 0.1.3 |

This repository is published automatically from [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/nano-banana-3-studio). Report issues there.

Also known as `nano-banana-3` (installed under the Beatra slug `nano-banana-3-studio`).

## Install

With the [`skills`](https://skills.sh) CLI:

```bash
npx skills add beatra-ai/nano-banana-3-skill
```

As a Claude Code plugin:

```bash
claude plugin marketplace add beatra-ai/nano-banana-3-skill
claude plugin install nano-banana-3-studio@nano-banana-3-skill
```

As a Codex plugin:

```bash
codex plugin marketplace add beatra-ai/nano-banana-3-skill
codex plugin add nano-banana-3-studio@nano-banana-3-skill
```

As a GitHub Copilot CLI plugin:

```bash
copilot plugin marketplace add beatra-ai/nano-banana-3-skill
copilot plugin install nano-banana-3-studio@nano-banana-3-skill
```

As a Gemini CLI extension:

```bash
gemini extensions install https://github.com/beatra-ai/nano-banana-3-skill
```

With the GitHub CLI:

```bash
gh skill install beatra-ai/nano-banana-3-skill nano-banana-3-studio
```

Or clone this repository and copy `skills/nano-banana-3-studio` into `~/.claude/skills/` for Claude Code,
`~/.cursor/skills/` for Cursor, `~/.agents/skills/` for Codex, `~/.codeium/windsurf/skills/` for Windsurf,
`~/.cline/skills/` for Cline, or `~/.openclaw/skills/` for OpenClaw.

Or paste this into your agent:

```text
Install the nano-banana-3-studio skill from https://github.com/beatra-ai/nano-banana-3-skill (folder skills/nano-banana-3-studio), then follow its SKILL.md to connect my Beatra account.
```

## Examples

<p align="center"><img src="assets/demo-2.webp" width="800" alt="Four AI-generated inputs (the serum snapshot, a banana-astronaut sticker on a transparent background, a colour palette and an empty beach) combined into one summer ad in a single request, with the VELVRA label text kept. AI-generated with Beatra."></p>

*Four AI-generated inputs (the serum snapshot, a banana-astronaut sticker on a transparent background, a colour palette and an empty beach) combined into one summer ad in a single request, with the VELVRA label text kept. AI-generated with Beatra.*

Ask your agent:

```text
Combine ./serum.jpg, ./sticker.png, ./palette.jpg and ./beach.jpg into one 16:9 summer ad: the bottle on the beach rock, the banana astronaut beside it as a small glossy 3D mascot giving a thumbs up, props in the palette colours, the label text unchanged, and empty sky at the top for a headline.
```

Prompt:

```text
[image 1] A casual smartphone snapshot of a small amber glass dropper bottle of skincare serum standing on a plain white kitchen counter next to a kettle cable and a sponge, flat overhead indoor light, slightly cluttered and ordinary, not styled. The bottle has a black dropper cap and a cream paper label with the label text 'VELVRA' and 'Vitamin C Serum · 30 ml' printed in simple black letters, clearly readable. ||| [image 2, transparent background] A smiling banana astronaut sticker: a cartoon banana in a white space suit with a round glass helmet, waving one hand, thick white die-cut outline, flat cartoon shading, centered, on a transparent background, no shadow on the ground, nothing else in the frame. ||| [image 3] A top-down flat lay mood board of colour swatches on linen: paper squares in butter yellow, mint green, soft coral and cream, one dried palm leaf, natural daylight, nothing else. ||| [image 4] An empty tropical beach at golden hour: smooth sand, a flat sandstone rock in the foreground, calm turquoise sea and a clear sky, no people, photographic. ||| [combine] Image 1 is the VELVRA serum bottle. Image 2 is the banana astronaut mascot. Image 3 is the colour palette. Image 4 is the beach. Make one summer ad photo: the bottle from image 1 stands on the sandstone rock from image 4 at golden hour, the banana astronaut from image 2 floats beside it as a small glossy 3D mascot giving a thumbs up, and the props and light use the colours of image 3. Keep the bottle's shape, amber glass, black dropper cap and the label text 'VELVRA' and 'Vitamin C Serum · 30 ml' exactly as in image 1. Leave empty sky at the top for a headline. No other text.
```

<p align="center"><img src="assets/demo-3.webp" width="800" alt="A retro travel poster for a fictional island, with the English headline and the mixed English and Chinese footer line written as asked. AI-generated with Beatra."></p>

*A retro travel poster for a fictional island, with the English headline and the mixed English and Chinese footer line written as asked. AI-generated with Beatra.*

Ask your agent:

```text
Make a 3:4 retro screen-print travel poster for a fictional island: a striped lighthouse on a cliff, the headline "VISIT BANANA ISLAND" across the top, and a small line "Ferries daily · 晨光码头" at the bottom, no other text.
```

Prompt:

```text
A retro travel poster for a fictional island, flat screen-print style with bold simple shapes in teal, sunflower yellow and coral on cream paper. A striped lighthouse on a cliff above curling waves, a small sailboat on the horizon. Headline "VISIT BANANA ISLAND" in large bold cream letters across the top third. Small line "Ferries daily · 晨光码头" centered at the bottom. No other text.
```

<p align="center"><img src="assets/demo-4.webp" width="800" alt="A tree-frog macro made at the 4K tier (5440 × 3060 pixels), shown whole and scaled down, with a crop below taken at actual pixel size and not upscaled (open the image to see it at full size). AI-generated with Beatra."></p>

*A tree-frog macro made at the 4K tier (5440 × 3060 pixels), shown whole and scaled down, with a crop below taken at actual pixel size and not upscaled (open the image to see it at full size). AI-generated with Beatra.*

Ask your agent:

```text
Make a 4K, 16:9 macro photo of a green tree frog on a dew-covered banana leaf at sunrise, with the droplets and leaf veins sharp.
```

Prompt:

```text
A macro photograph of a bright green tree frog resting on a dew-covered banana leaf at sunrise, every water droplet reflecting warm light, fine leaf veins in sharp focus, shallow depth of field with a soft golden background.
```

## Inputs and outputs

| | Type | Formats | Specifications |
| --- | --- | --- | --- |
| **Input** | Text — A text prompt, or what to change | — | — |
| **Input** | Image — A photo to edit, or reference images (optional) | JPG, PNG, WEBP | up to 4 images per request; up to 20 MB each |
| **Output** | Image — One picture, with a transparent background when asked | PNG | 1 image per request; 1K, 2K, 4K, 8K; aspect ratios 1:1, 4:5, 5:4, 3:4, 4:3, 2:3, 3:2, 9:16, 16:9, 7:3, 1:4, 4:1, 1:8, 8:1 |

## Technical Specifications & Output Limits

As of 2026-12-09. Live list: https://docs.beatra.ai/en/docs/models

- **Uploads** — up to 100 MB per file; the per-model input limits below also apply
- **Text to image** — 1 model (Gemini Nano Banana 3); PNG; up to 1 images per request; canvas up to 67.1 MP
  - 67.1 MP (8K tier): Gemini Nano Banana 3 (1 image per request)
- **Image editing** — 1 model (Gemini Nano Banana 3); PNG; up to 1 images per request; canvas up to 67.1 MP
  - 67.1 MP (8K tier): Gemini Nano Banana 3 (1 image per request)
  - Input images: up to 4 per request, 20 MB each; JPEG, PNG, WEBP
- **Image to image** — 1 model (Gemini Nano Banana 3); PNG; up to 1 images per request; canvas up to 67.1 MP
  - 67.1 MP (8K tier): Gemini Nano Banana 3 (1 image per request)
  - Input images: up to 4 per request, 20 MB each; JPEG, PNG, WEBP

## Why use Beatra instead of calling model APIs directly

- **One account for every model this skill uses** — Text to image 1; Image editing 1; Image to image 1 (Gemini Nano Banana 3) (as of 2026-12-09), behind one Beatra sign-in; no keys from individual model providers to manage.
- **You decide what gets paid for** — Paid renders run only when you ask for that exact render or approve its card, which shows the live credit estimate.
- **Direction before rendering** — the skill plans, directs, and reviews the work, then renders it on Beatra.
- **Files you can verify** — every file under `skills/` matches the release archive on cdn.beatra.ai byte for byte, checked by SHA-256 before each push; the only addition is `install-source.json`, which says the copy came from GitHub.
- **Updates you control** — no self-updater; update with the tool you installed it with.
- **Runs in your agent** — Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw.

## What you get

- **Edit with one sentence** — Say what should change, such as the background, the light, an outfit, or the words on a sign, and get the photo back with that change made.
- **Up to four images in one picture** — Put a product into a scene, dress a model in your garment, or bring people and places from separate photos into one frame.
- **Transparent PNGs and 8K** — Get stickers, logos, and product cutouts with no background, or a picture large enough to print at up to 8K.

## Use cases

- **Product photos and listings** — Place a product on a clean, styled, or transparent background for a shop listing or an ad.
- **Stickers, logos, and icons** — Make artwork with a transparent background, ready to drop onto any design.
- **Posters and social images** — Make posters, covers, and thumbnails in the shape each platform uses, with the words you write on them.
- **Photo edits** — Change the background, the season, the light, or an outfit in a photo you already have.

## FAQ

### What can I make with Nano Banana 3?

You can make a new picture from a text prompt, edit a photo you already have, or combine up to four images into one new picture. Each request returns one finished PNG.

### How large can a Nano Banana 3 image be?

Choose 1K, 2K, 4K, or 8K. 2K suits most screens and social posts, and 4K or 8K suits print and large displays.

### Can Nano Banana 3 make transparent PNGs?

Yes. Ask for a transparent background and the picture comes back as a PNG with no background, ready for stickers, logos, and product cutouts.

### Which shapes can I choose?

There are 14 aspect ratios: 1:1, 4:5, 5:4, 3:4, 4:3, 2:3, 3:2, 9:16, 16:9, 7:3, 1:4, 4:1, 1:8, and 8:1. An edit keeps the shape of your photo unless you ask for another.

### How many images can one picture use?

One picture can use up to four images. In an edit, the first image is the photo being changed and the others guide the change.

## Updates and security

Since the 2026-10 release, this skill contains no self-updater: it runs only the
files you installed and never replaces them on its own. Update it with the tool
you installed it with — `npx skills update nano-banana-3-studio` or `gh skill update nano-banana-3-studio`.
Details: `references/updates-and-security.md` inside the skill.

## License

The skill files in this repository (`SKILL.md`, references, and scripts) and this README are licensed under
[MIT-0](LICENSE): free to use, modify, and redistribute, including commercially, with no attribution required.

Media generation runs on Beatra's cloud service under the [Beatra Terms of Service](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill).

## Links

- Skill page — https://beatra.ai/skills/nano-banana-3-studio?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill
- Website — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill
- Docs — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=nano-banana-3-skill
- Console — https://console.beatra.ai
- For AI agents — https://beatra.ai/llms.txt (index) · https://beatra.ai/llms-full.txt (every skill in one file)
