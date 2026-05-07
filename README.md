# Neon CRT

Interactive cathode-ray tube simulation with a glowing electron beam, phosphor persistence, and mouse‑driven drawing.

![Neon CRT screenshot](https://raw.githubusercontent.com/Kiloooai/neon-crt/main/screenshot.png)

## What It Does

Step into the retro future: a neon CRT display with a scanning electron beam that paints phosphor glow on the screen.

- Raster scan beam sweeps left‑to‑right, line‑by‑line
- Move the mouse to deflect the beam and draw freely
- Phosphor slowly fades, creating trailing effects
- Adjustable scan rate, horizontal hold, brightness, persistence (decay), focus (beam width)
- Four color modes: classic green, amber, cyan, magenta
- Clear phosphor and random‑noise buttons for extra fun

## Controls

| Slider | Effect |
|--------|--------|
| Scan rate | Lines per second (beam sweep speed) |
| Horizontal hold | Horizontal frequency multiplier (warps image) |
| Brightness | Beam intensity |
| Persistence | How fast phosphor fades (lower = longer trails) |
| Focus | Beam spot size |
| Color mode | Green / Amber / Cyan / Magenta (0–3) |

Buttons:

- **Clear Phosphor** — wipe the screen
- **Random Noise** — sprinkle static for an old‑TV look

## Interactions

- **Mouse move** — deflects beam position (draws when moving)
- **Left‑click drag** — continuous drawing
- **Right‑click** — clears phosphor immediately

## Technical Notes

Rendered with Canvas 2D using an offscreen buffer (`offscreenCanvas`) as the phosphor layer. Each frame, the buffer is partially faded by drawing a low‑opacity black rectangle (`persistence` parameter determines opacity). The beam spot is drawn as a glowing circle with `shadowBlur`. Main canvas draws the buffer and a faint grid overlay.

Scanning is raster‑based: the beam moves horizontally at a speed set by `scanRate` and wraps to the next line on reaching the right edge. `hHold` scales the horizontal speed, creating stretched or compressed visuals reminiscent of a mis‑adjusted CRT.

## Credits

Part of the Neon build rotation — original, fun, browser‑based toys made with neon aesthetics.

Built and pushed to GitHub: https://github.com/Kiloooai/neon-crt
