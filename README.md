# FPSCOPE — How many FPS can your display actually show?

**A display-capability test in one HTML file.** FPSCOPE reads the refresh rate your screen is running at right now, times every frame for 10 seconds, and tells you whether your monitor is delivering its full FPS ceiling — or being held back by a setting or a bottleneck.

No install, no build step, no uploads. Everything runs in the browser tab.

**Live at [sanjays2402.github.io/fpscope](https://sanjays2402.github.io/fpscope/)** — or open `index.html` locally.

![FPSCOPE — dark theme, a 144 Hz reading](assets/hero-dark.png)

![FPSCOPE — live telemetry, frame-arrival strip and notes in light theme](assets/telemetry-light.png)

<p align="center"><img src="assets/mobile-dark.png" alt="FPSCOPE on a phone" width="300" /></p>

## What it answers

- **What refresh rate is my display running at right now?** Measured from the browser's animation clock and snapped to the common ladder (24–360 Hz), with raw precision shown to two decimals and the jitter reported.
- **Is my display actually delivering that many FPS?** A 10-second locked test reports the frames delivered, skipped frames, the 1% low and the share of frames that arrived on time.
- **Full rate or held back?** The verdict compares delivery with the measured refresh:
  - **Full rate** — delivered ≥ 88 % of the detected refresh and ≥ 95 % of frames on time.
  - **Below rate** — the display runs at its refresh, but frames were dropped; something (GPU load, a cap, compositor) is limiting what reaches the screen.
  - **Can't measure** — frame delivery is throttled (background tab, power saver, remote session); retest with the tab focused.

## The reading

| Element | What it shows |
|---|---|
| **Big number** | Measured refresh rate, snapped to the nearest common rate (or raw to 0.1 Hz when it doesn't match one) |
| **FPS ceiling** | The same number expressed as the maximum frames per second the display can show |
| **Refresh-rate ruler** | 24–360 Hz log scale; the needle lands on the measured rate |
| **Refresh** | Raw measured rate in Hz |
| **Frames delivered** | Average frame rate actually achieved during the 7.5 s delivery phase |
| **Skipped frames** | Frames that arrived more than 1.6× later than the display budget |
| **1% low** | Average of the worst 1 % of frames — the stutter floor |
| **Live telemetry** | Rolling 5 s: FPS, frame time, 1% low, on-time %, late frames, frame-time graph with a reference line at the display budget |
| **Frame arrival strip** | One tick per delivered frame over the last 3 s — a missed frame is a gap. The orange "motion block" rides above it so stutter is visible as a jump |
| **Session log** | Every completed test this tab: time, refresh, delivered fps, skipped, 1% low and verdict; the highest refresh detected is highlighted. In memory only — survives until you close the tab, never written to disk |
| **Motion test** | Three rows of blocks advancing exactly 4, 8 and 16 px per rendered frame, with live px/s figures at your measured rate — the classic judge-your-motion-clarity check. Stutter, tearing or double images mean the screen isn't pacing frames cleanly |
| **Copy summary** | One click puts a plain-text line on the clipboard: `FPSCOPE — 144 Hz detected · 143.9 fps delivered · 0 skipped · 1% low 135 fps · Full rate` |

## How it measures

1. **Refresh (2.5 s).** `requestAnimationFrame` is locked to the display's refresh. FPSCOPE timestamps every frame, takes the median interval, keeps the stable ones and derives the rate: `1000 / mean(interval)`. It snaps to the nearest common rate within 2 % and reports the raw value and relative jitter.
2. **Delivery (7.5 s).** It then records every frame that arrives and computes the delivered rate, skipped frames (interval > 1.6 × the display budget), late frames (> 1.5 ×), the 1% low and the fraction on time.
3. **Verdict.** Full rate / below rate / can't measure, using the thresholds above.

Phase timing runs on timers rather than the animation clock, so a throttled tab ends the test quickly with an honest "can't measure" instead of hanging.

## Getting a true reading

The test measures the refresh mode your OS and browser expose **right now** — not the number on the monitor's spec sheet.

- **Windows:** Settings → System → Display → Advanced display → Choose a refresh rate.
- **macOS:** System Settings → Displays → Refresh rate.
- **Linux:** display settings, or `xrandr` / your compositor's settings.
- Keep the tab focused, plug the laptop in, and turn off battery saver or remote desktop.
- Press **R** (or click **Run test again**) to retest after changing the OS refresh setting — the session log makes it easy to compare 60 vs 120 vs 144 vs 240 side by side in the same tab.
- Some browsers cap the animation clock below the panel rate (notably some browsers on macOS). If the reading looks lower than your monitor's spec, retest in Chrome or Edge.
- A 240 Hz monitor left at 60 Hz in Windows reads 60 Hz — that is the point of the tool: it tells you what you are actually getting.

## Honest limits

- FPSCOPE cannot read EDID or your monitor's spec sheet; it measures the current displayed refresh rate as exposed to the browser.
- It measures this page's frame delivery only — browsers cannot observe other applications' FPS.
- Copying the summary uses the clipboard API with a legacy fallback; nothing leaves the page except the text you copy.
- Demo mode: appending `#demo=144` (any 24–360 value) shows a completed reading with synthetic data for docs and screenshots. It is always labelled **DEMO DATA**, never enters the session log, and pressing **Run test** clears it.

## Run it

Open `index.html` in any modern browser. Or serve the folder:

```bash
python -m http.server 8000
# → http://localhost:8000
```

## Under the hood

- **Single file, zero dependencies.** Inline CSS + vanilla JS, Canvas 2D for the graph and strip, inline SVG favicon.
- **Themes.** Light and dark via `prefers-color-scheme`, each with its own tokens (paper/ink editorial look, mono data readouts, signal-orange accent) — no theme user preference stored.
- **Accessibility.** Native button, `aria-live` result note, labelled progressbar for on-time frames, visible focus ring, `prefers-reduced-motion` disables transitions, keyboard-operable (the Run button is a normal button).
- **No network, no storage, no tracking.** The page makes zero requests after load.

## License

[MIT](LICENSE) © Sanjay Santhanam
