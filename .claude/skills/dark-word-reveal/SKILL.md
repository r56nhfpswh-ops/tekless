---
name: dark-word-reveal
description: 'Dark Word Reveal style. Recreate the dark, cinematic "kinetic text + live agent UI" explainer style (studied from the Opsec Workflows launch, Dec 2026). Use for dev-tool, security, AI-agent or infrastructure feature launches that explain a problem → solution in plain sentences over data-viz.'
---

# Dark Kinetic Agents (ref: x.com/RunOpsec/status/2117369938172318114)
46s, 1920x1080, 60fps. **No voiceover**: the sentences ARE the narration, set on screen. Music: steady minimal electronic pulse, mid-heavy (bass ~25%), dips at section changes and swells at the reveal, fades out on the logo.

## Look
- Background near-black `#0C0C09` (warm olive-black), faint film grain, subtle vignette and a very faint grid/dot texture.
- Text: off-white `#F2F2EE`, semibold geometric sans, large. Emphasis colours: **red/coral `#F0605A` = attackers/threat**, **green `#7BD88F` dots = our agents**, **lime `#D4F870` = primary buttons/CTA**, amber for "pending".
- UI: dark app panels (`#16160F`, 1px `#2A2A22` borders, 10px radius), small mono-ish labels, status chips.

## Text behaviour (signature)
Sentences reveal word by word with a **blur-to-sharp + fade** (each word starts ~12px blurred, 40% opacity, resolves in ~250ms); the key phrase lands last in the accent colour ("attacking agent swarms." in red). Previous lines dim to grey when the next clause appears. Text sits left-third while the visual sits right, or centred above a visual.

## Structure (46s)
1. 0–4 Title "Opsec Workflows" with a thin underline sweep; tiny "New" pill appears above.
2. 4–8 Headline + diagram: ellipse of green agent dots around a repo chip; red streaks fly in from edges and get stopped at the ring.
3. 8–12 "Exploit complexity used to be a security control," next to a grey maze; "and AI has mostly removed it." — red laser lines cut straight through the maze.
4. 12–17 Split: "Attackers now run agents in parallel" (list of red bars filling fast, counter racing to 7,440) vs "while defense still works one ticket at a time." (single slow ticket card, counter 40).
5. 17–23 "Describe a security job once in plain English," — dark "New workflow" panel, text types into the textarea, cursor clicks lime "Build workflow".
6. 23–30 "and Workflows builds the agents behind it / and runs them every time the trigger fires." — run panel: steps go pending→running→green ✓.
7. 30–36 "The fleet checks every repo at once…" — 6x4 grid of repo cards, amber bars turn green, counter 0/32 → 32/32.
8. 36–42 "Your team stops chasing breadth / and spends its time on the calls that need judgment." — short "Needs your judgment" list with severity chips.
9. 42–46 Centred white wordmark "Opsec" on black, hold, music tail.

Camera: slow push-ins on panels, crossfades with slight scale; never hard cuts.
