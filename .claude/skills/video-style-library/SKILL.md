---
name: video-style-library
description: 'Index of reference video styles the user has sent for future use. Read this FIRST whenever making any video, promo, teaser, intro, GIF or motion graphic, to pick or blend a saved style. Also use when the user sends a new reference video to "scan and memorize" - add it here.'
---

# Video Style Library

The user sends reference videos to memorize. Each style gets its own skill folder in `.claude/skills/<style-name>/SKILL.md` (look, palette with hex, shot-by-shot timeline, motion rules, audio, how to build it with the canvas → Playwright → ffmpeg pipeline + Higgsfield audio). Add a row below for every new one.

## User's general preferences (from past work)
- No emojis in captions; single creative sentences.
- Logo-only endings, centred, no extra text unless asked.
- Use Higgsfield for voice (Emily/Jessica-type female voices), music and backgrounds.
- Deliver 1920x1080 for PC and a phone version when relevant.

## Saved styles
| Style skill | Source | One-line summary | Best for |
|---|---|---|---|
| `blue-pixel-demo` (Blue Pixel Demo) | D3gens/Degens launch post, Dec 2026 | Electric blue + white dithered background, real app UI operated by a cursor in one continuous camera move, toast, hard cut to blue logo card; beat only, cuts to silence at the end | Product/app demo teasers, trading apps |
| `light-dashboard` (Light Dashboard) | Next (usenextxyz) launch | Light grey, two-tone black/grey headlines top-left, real white UI panels filling live, iridescent chevron logo, silent | SaaS/dashboard/screener launches |
| `dark-word-reveal` (Dark Word Reveal) | Opsec Workflows | Near-black, word-by-word blur-in sentences as narration, red attackers vs green agents data-viz, lime CTA, ambient pulse music | Dev tools, security, AI agents, explainers |
| `green-karaoke` (Green Karaoke) | Crumbs (2 clips) | Lime green/white hard cuts, karaoke word-synced kinetic type to calm female VO, iPhone mockups + notifications, icon assembles at end | Consumer apps, fintech, friendly promos |
| `3d-mascot-party` (3D Mascot Party) | Pump Wrapped 2026 | 3D mascots, colour slams every second, inflated 3D bubble title, "Your year in [pill]", card carousel, upbeat music | Hype, recaps, campaigns, community |
| `3d-coin-grid` (3D Coin Grid) | Pumpfun x Hyperliquid Perps | Dark green/mint, serif title, 3D coins on wireframe grid, giant "40X" numbers, cursor UI how-to, legal end | Trading/DeFi feature launches |

## Adding a new reference
1. Download (X: `api.fxtwitter.com/<user>/status/<id>` in the Higgsfield sandbox → video URL), probe fps/res/duration.
2. Frames at 2fps → contact sheets; scene-cut detect; sample exact colours; transcribe voice (watch for whisper hallucinations on music-only clips); measure audio energy / where music cuts.
3. Write `.claude/skills/<name>/SKILL.md`, add a row here, commit to the working branch.
