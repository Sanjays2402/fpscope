# DESIGN.md — FPSCOPE

Design record for future sessions and agents working on this repo. Built under the `ui-design-excellence` brief (v3).

## DIRECTION

```text
DIRECTION: Editorial instrument manual — newsprint serif and laboratory mono on warm paper, with a calibration ruler as the signature
AUDIENCE / EMOTION: PC gamers, monitor shoppers and tinkerers checking what their screen really delivers — "this thing measures, it doesn't guess"; trust in 3 seconds, a little hardware-lab delight
REFERENCES: Teenage Engineering manuals (mono micro-labels, crop marks, spec-sheet calm), Tektronix / oscilloscope front panels (hairline grids, measured readouts, signal orange), print editorial layout (large serif headline + hairline rules); non-web: a steel measuring tape / calibration ruler
OWN SIGNATURE: the measurement drawn as a physical instrument — a 24–360 Hz log ruler with a needle that lands on the detected refresh, and a frame-arrival strip where one tick = one delivered frame
NEVER: purple/indigo gradient hero, neon glow halos, glassmorphic bento grid, Inter everywhere, emoji-as-icons, fake "trusted by" logos, dark-only shader-page cosplay
PROOF: browser screenshots at 390 / 768 / 1280 px in light and dark (real Chromium engine), scripted interaction tests incl. the throttled path, demo-mode states for completed readings, reduced-motion check; Lighthouse/axe not run (static single file) — stated honestly
```

## Stack

- **Single-file app:** `index.html` — inline CSS + vanilla JS, no build, no dependencies, no network calls.
- **Rendering:** Canvas 2D for the frame-time graph and the frame-arrival strip; DOM/SVG for everything else.
- **Fonts:** system serif (`ui-serif` / Georgia) for editorial display, system sans for body, system mono for all measured data and micro-labels. No webfont requests.
- **Icons:** one inline SVG mark + a play triangle; nothing else.

## Tokens (`:root`, light + `prefers-color-scheme: dark`)

| Token | Light | Dark | Use |
|---|---|---|---|
| `--paper` | `#F1EEE5` | `#0B0B0C` | Page background |
| `--panel` | `#FAF8F1` | `#141416` | Cards |
| `--ink` | `#141413` | `#F2EFE7` | Primary text, strip ticks |
| `--muted` | `#67625A` | `#9C968A` | Secondary text, labels |
| `--faint` | `#948D7E` | `#6B665D` | Crop marks, placeholders |
| `--line` / `--line-soft` | ink @ 17 % / 8 % | white @ 15 % / 7 % | Hairlines, dividers, canvas grid |
| `--accent` | `#B83A0C` | `#FF7A3D` | Signal orange: CTA, needle, live dot, focus ring, kicker |
| `--accent-ink` | `#FFF7F1` | `#1B0900` | Text on accent |
| `--good` / `--warn` / `--bad` | `#0B6B4C` / `#8A5200` / `#B3261B` | `#3DDC97` / `#FFB547` / `#FF5F57` | Verdict, telemetry health |
| `--radius` | `4px` | | Instrument-panel corners |
| `--ease` | `cubic-bezier(.2,.8,.2,1)` | | Ruler needle, small transitions |

Spacing rhythm 8px; hairline borders do the layout work instead of shadows (there are no drop shadows). The top bar carries a repeating tick-ruler strip along its lower edge — the same ruler language as the result scale.

## Layout & components

- **Header (sticky):** brand mark + `FPSCOPE` wordmark + hairline-separated tagline; right: `DEMO DATA` chip (only in demo mode) and a live pill `● 144.0 Hz live`.
- **Hero:** orange mono kicker, large serif headline with one italic accent word, 62ch lede.
- **Result card:** two-column instrument panel — left: measured-refresh label, verdict chip, 64–118px mono number + `Hz` + `≈ N FPS ceiling`, explanation sentence, 24–360 Hz log ruler with needle; right: primary `Run 10-second test` button, timer/progress (phase name + seconds + bar), 4-row facts list. Registration `+` marks in card corners.
- **Telemetry card:** semantic `--state` color (good/warn/bad), 46px FPS number, Frame + 1% low, on-time progress bar, 54px canvas frame-time graph with dashed lines at 1× / 2× the display budget, late-frame counter.
- **Frame-arrival strip:** 104px canvas — one vertical tick per delivered frame over the last 3 s (dense grey = healthy pacing; orange/red thick ticks = late/skipped), playhead at the live edge, constant-speed motion block on top for visible stutter.
- **Session log:** full-width card row under the two telemetry cards — mono rows `time · Hz · delivered/skipped/low · verdict chip`, highest detected refresh accented. In-memory only (max 8 rows); throttled and demo runs are never logged.
- **Motion test:** full-width canvas, three rows of 20×14 px blocks advancing 4 / 8 / 16 px **per rendered frame** (`motionOffsets` advanced inside the rAF loop, not by time), every 4th block accent as a reference. Footer converts to px/s at the live frame rate. A dropped frame produces a visible jump — the eye judge after the numbers.
- **Copy summary:** small ghost button under the facts list, enabled only for a real reading; builds `FPSCOPE — {hz} Hz detected · {delivered} fps delivered · {skipped} skipped · 1% low {low} fps · verdict`, clipboard API with execCommand fallback, success flips to a green "Copied ✓" for 1.5 s.
- **Notes:** two-column editorial section — "How the reading works" (3 numbered steps, mono labels in accent) and "Read the fine print" (what it measures, OS refresh-rate paths, what can cap the rate).
- **Verdict chips:** neutral (not tested), green `Full rate`, amber `Below rate`, red `Can't measure`.

## Measurement model

- Ring buffer of up to 900 frame intervals (ms) from `requestAnimationFrame`; intervals > 1500 ms are discarded (hidden tab / sleep).
- **Refresh:** p25-based fast quartile → `1000 / mean(fast intervals)` for the live pill; the formal test takes the median of 2.5 s of timestamps, keeps intervals within 0.4–1.65× median, averages them (`raw = 1000 / mean`), snaps to the nearest common rate within 2 %, and reports relative jitter (stdev / mean).
- **Delivery:** 7.5 s of timestamps; delivered = `1000 / mean`; skipped = interval > 1.6 × budget; late > 1.5 ×; 1% low = `1000 / mean(worst 1 %)`; on-time = 1 − late/total.
- **Verdict:** full rate when delivered ≥ 88 % of target and on-time ≥ 95 %; "can't measure" when refresh detection sees < 24 Hz equivalent; otherwise below rate. Delivery < 20 fps collapses to "can't measure".
- **Timers drive phases** (`setTimeout` at 2.5 s / +7.5 s) and a 180 ms `setInterval` drives UI redraws, so a throttled/background tab still finishes honestly instead of hanging. Frames themselves still come only from rAF.
- **Demo mode `#demo=N`** (24–360): seeds a synthetic ring + completed result labelled `DEMO DATA`; pressing Run clears it. Used for README screenshots and design QA. Never enters the session log; Copy summary is disabled in demo.
- **Session log:** in-memory array of completed real readings (newest first, cap 8) with timestamps; highest `snapped || rawHz` is highlighted; survives only for the tab's lifetime — no localStorage, honoring the no-storage promise.
- **Keyboard:** `R` starts/re-runs the test (ignored while typing); the Run button is the primary tab-reachable control.

## QA evidence (honest)

- Screenshots reviewed in real Chromium at 390 × 844, 1280 × 800, light and dark (`prefers-color-scheme` emulated): hero, result card, ruler, telemetry, strip, session log (empty + populated), motion rows, notes.
- Scripted checks: no JS errors; running the real test in a throttled headless tab completes in ~2.5 s with the "Can't measure" verdict and re-enables the button; the refresh math was exercised against synthetic rAF timestamp streams — 60 Hz → raw 59.99 Hz (snapped 60), 144 Hz → 144.00, 165 Hz → 165.00, odd 75.3 Hz → snapped 75 — and `computeStats` on clean vs dropout arrays (skips, 1% low, on-time) matched expectations; the session log and result card were rendered from seeded readings and inspected (highest highlighted, copy enabled for real/demo-disabled); `scrollWidth === innerWidth` at 390 px; `prefers-reduced-motion` zeroes transitions.
- Not verified live end-to-end: a true 60/120/144 Hz frame stream cannot run in the headless harness (animation clock throttled); the same code runs on the real clock in the preview pane / GitHub Pages.
- Not run: Lighthouse, axe-core / Pa11y. Single static file; contrast checked by hand against WCAG AA pairs.
- Demo-mode screenshots are synthetic and labelled as such — the real product never fabricates a reading.

## Provenance

Hand-built for FPSCOPE following the `ui-design-excellence` brief v3. No third-party code, fonts, icons or assets.
