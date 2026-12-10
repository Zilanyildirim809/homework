# Wave Interference Lab

An interactive lesson on the interference of water waves. Two wave sources make circular ripples. You drag the sources and a probe point around and see where the waves add up and where they cancel. Three lessons explain why: waves and superposition, interference and path difference, and the two-source pattern of Young's double-slit experiment. Each lesson has a derivation, a worked example, "Try it" buttons, a task that the page checks itself and a three-question quiz with an explanation for every answer.

**Live site:** https://zilanyildirim809.github.io/wave-interference/

## What you can do

- Drag the sources S1 and S2 and the probe P with the mouse or a finger. Drag the empty water to move the view.
- Zoom with Ctrl + scroll, the Zoom buttons, or a two-finger pinch. The page scrolls normally.
- Change the wavelength, the frequency, the distance between the sources and the phase of S2 with sliders.
- Switch between the **Waves** view (moving crests and troughs) and the **Intensity** view (fixed bright fringes and dark nodal lines).
- Add up to four sources, pause, slow down time, show or hide the distances r₁ and r₂.
- Watch the probe graph (each source and their sum) and the intensity along a screen on the right, with green ticks at the exact bright fringes.
- Keyboard: click the stage, then use the arrow keys to move the selected object and N to select the next one.

## The lessons

| Lesson | Topic | Task checked by the page |
|---|---|---|
| 1 | Waves, v = f·λ, superposition | Make the wave speed 0.5 m/s |
| 2 | Interference, Δ = mλ and Δ = (m + ½)λ | Put the probe where the waves cancel |
| 3 | Two-source pattern, Δy = λL/d | Make the fringe spacing about 2.0 m |

A lesson opens when the three questions of the previous lesson are answered. A wrong answer shows why it is wrong and why the right answer is right, and a button sets up the simulation so the student can check it.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site: page, styles and code in one file |
| `README.md` | This file |
| `NOTES.md` | Goals, sources, assumptions, AI use, tests and improvements |

## Run it locally

Open `index.html` in a browser. No build step and no server are needed. The page loads two fonts from Google Fonts; without internet it falls back to system fonts and still works.

## Publish with GitHub Pages

Settings → Pages → Deploy from a branch → `main` and `/ (root)` → Save.

## Model in one paragraph

Each source sends a circular wave u = a(r)·sin(2πr/λ − 2πft + φ) with a(r) = 1/√(1 + r/6). The picture is the exact sum of these waves at every point (superposition), calculated for each pixel, so there is no grid and no numerical drift. See `NOTES.md` for the assumptions and the measured checks.
