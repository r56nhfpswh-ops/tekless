---
name: light-dashboard
description: 'Light Dashboard style. Recreate the clean light-grey "product UI showcase" launch style (studied from the Next / usenextxyz launch clip, Dec 2026). Use for app/dashboard/screener/SaaS launch videos where real UI panels carry the story with big two-tone headlines, no voice.'
---

# Light SaaS UI Showcase (ref: x.com/usenextxyz/status/2129798956301398027)
30s, 1920x1080, 60fps, **no audio track at all** (silent; add soft music only if the user wants).

## Look
- Background flat light grey `#ECEDF0`, very faint pastel gradient glow in the top-right corner.
- Type: tight geometric sans (Inter/SF-like, semibold, negative tracking). **Two-tone headline top-left**: line 1 black ("Agents list and audit"), line 2 mid-grey ("every Solana pair."). Small logo + wordmark top-right on every scene.
- Hero logo: chunky iridescent/rainbow chevrons (pink → orange → yellow → blue → purple) with fine vertical line texture and soft glow.
- UI panels: white cards, 12–16px radius, hairline borders, tiny soft shadow, real data (token tables with green/red % columns, candlestick chart, agent cards with progress bars, form with selected-state outline, black primary buttons).

## Structure (30s)
| t | Scene |
|---|---|
| 0–4 | Title card: "The screener / that runs itself." left, big gradient chevrons right; tiny stats ($0 / 6) below. |
| 4–9 | Headline + full live table; rows highlight (pink tint) one by one, toast notifications pop in top-right ("Audited…"). |
| 9–15 | "Six agents. / On every coin, all the time." 3x2 grid of agent cards (Scout, Auditor, Verifier, Writer, Watcher, Buyback) filling in live: checklists tick, bars grow, text types. |
| 15–17 | Contrast beat: "A pfp and two links. / Dex pay: $299." with a sparse competitor profile card, then wipe up. |
| 17–21 | "Every coin gets a crew. / Free." full token page: logo, price, candle chart drawing in, sidebar stats. |
| 21–26 | "Give the agents a job. / Alerts on any coin. Free." form: cursor picks option, types value, clicks black "Assign task", result card + notification slide in. |
| 26–30 | End: centred gradient chevrons + "next" wordmark, tagline below, black CTA pill + grey secondary link. |

## Motion
Headlines swap with a short upward slide + fade (old line exits up, new enters from below). UI elements stagger in (40–80ms apart) with ease-out. Gentle continuous slow zoom on panels. Cursor is a small macOS arrow. No hard cuts, no shake, no glitch.

Build with the canvas → Playwright → ffmpeg pipeline (see blue-halftone-ui-promo notes).
