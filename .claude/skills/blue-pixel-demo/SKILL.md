---
name: blue-pixel-demo
description: 'Blue Pixel Demo style. Recreate the "blue halftone + live product UI" promo style (studied from the D3gens/Degens launch clip, Dec 2026). Use when the user asks for a video "in the Degens/D3gens style", "blue dither style", "the blue halftone one", or a short product-demo teaser where a real app UI is operated on screen over a dithered background and ends on a logo card.'
---

# Blue Halftone UI Promo

Reference: x.com/D3gens/status/2128237561281909047 — 15.7s, 1920x1080, **60 fps**, no voiceover, no captions, music only.
Post copy style: "Meet Degens, built on Elysium. / Sign in with Apple. Long or short crypto, memes, stocks, gold and oil, up to 500x, from one USDC balance. / Join us before launch: <link>"

## Look
- **Two colours only for the world:** electric blue `#171DFE` (rgb 23,29,254) and off-white `#FCFCFE`. Nothing else outside the UI.
- **Background:** full-frame 1-bit ordered/Bayer-style dither (square pixel dots ~6–8 px at 1080p) of a soft cloudy/marbled noise field (looks like dithered smoke/satellite terrain). It drifts/morphs slowly the whole time. Build it as: animated fBm/simplex noise → threshold against a Bayer 8x8 matrix at a coarse cell size → blue on white.
- **Hero:** a real, clean light-mode app card (white, ~24px radius, soft shadow, Inter-style sans, grey labels, black numbers, green for profit `+$1,158.88`, red for loss `-$402.22`, primary CTA pill in the same blue with white bold text).
- **No glow, no gradients, no grain, no text titles.** The UI *is* the story.

## Camera & motion (timeline at 15.7s)
| t (s) | Shot |
|---|---|
| 0.0–0.5 | Dither field alone; a blank white rounded rect pops in (scale-up, slightly off-centre left). |
| 0.5–1.0 | Card content fades in at small size (full form visible, CTA "Long HYPE"). |
| 1.0–2.0 | Smooth push-in (zoom ~2.5x) to top of the form; card overflows the frame. |
| 2.0–4.0 | A macOS arrow cursor operates it: clicks "Long" (toggle turns green-outlined), clicks Amount, types `$500` with a caret. Position size updates live. |
| 4.0–6.5 | Camera pans down following the cursor. Cursor drags the leverage slider 1x → 2x → 50x → 100x; numbers count up live ($1,000 → $25,000 → $50,000), blue fill on track. |
| 6.5–8.5 | Pan to Exits: types Take profit $41.00 (green PnL), Stop loss $39.75 (red PnL); liquidation / funding / fees rows. |
| 8.5–9.5 | Cursor clicks the blue "Long HYPE" button (slight press). |
| 9.5–10.5 | Zoom out to full card; button shows spinner → "✓ Opened". |
| 10.5–11.5 | Card slides up/fades out behind a toast that morphs in from a white pill. |
| 11.5–12.3 | Toast centred: app-icon tile (blue square, white logo) + "Opened HYPE long · 100x" / "$50,000 position · on Elysium" + muted "now". Then the toast leaves, dither alone for a beat. |
| 12.3–15.7 | **Hard cut to solid blue.** White mascot logo centred, holds; then logo slides left while the wordmark types/reveals letter by letter ("d…degens"), lockup centred, hold to end. |

Rules: continuous camera (no hard cuts until the end card), ease-in-out cubic moves, 60fps, realistic cursor with brief click-press scale, numbers update instantly the frame the input changes.

## Audio
- Music only: punchy bass-heavy electronic/hip-hop beat (~45% energy below 150 Hz), repeating 2-second bar, loud (mean −9 dB, peaks 0 dB).
- **Music cuts dead to silence at the hard cut to the blue end card** (~12.3s); the logo card plays silent.
- Optional subtle UI sounds: soft clicks, key taps, slider ticks.

## How to build it here
Use the existing canvas pipeline (render(t) HTML page → Playwright frame capture → ffmpeg libx264, 3-way parallel then concat, see scratchpad molt/shikun renderers). Draw the dither on an offscreen low-res canvas (w/7 × h/7) then upscale with `imageSmoothingEnabled=false`. Generate the beat with Higgsfield `elevenlabs_music_v2_5` ("hard-hitting minimal trap/electronic beat, heavy 808 bass, 120 bpm, no vocals") and hard-cut it at the end-card frame in the mix. Render at 1920x1080 60fps; also export a 1080x1920 phone version if asked.
Swap in the user's product: same choreography, their app's form, their brand blue and logo.
