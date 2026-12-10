# Spring Lab

An interactive lesson on the mass-spring oscillator. It teaches three ideas: Hooke's law, the period of oscillation, and damping with energy loss. Each lesson has an explanation, a derivation, a worked example, "Try it" buttons that set up the simulation, and a three-question quiz with an explanation for every answer.

**Live site:**[ https://github.com/Zilanyildirim809/homework](https://zilanyildirim809.github.io/homework/)

## What you can do

- Drag the glowing mass and release it, or press **Pull and release**. With the keyboard, click the stage, use the up and down arrow keys to move the mass and let go of the key to release it.
- Change the mass (m), spring constant (k) and damping (b) with sliders.
- Watch the position-time graph, the phase portrait, the energy bars and the period (from the formula and measured by the page).
- Use **Pause**, **Slow motion**, **Arrows** (force and velocity), **Wave trail**, **Zoom** and optional **Sound** (off by default).
- Zoom with Ctrl + scroll, the Zoom buttons, or a pinch on a touch screen. The page scrolls normally.

## The lessons

| Lesson | Topic | Examples to try in the simulation |
|---|---|---|
| 1 | Hooke's law, F = −k·x | 1 kg, k = 20 N/m, pulled 0.3 m |
| 2 | Period, T = 2π·√(m/k) | 1 kg and 4 kg on the same spring |
| 3 | Damping and energy loss | b = 1, b = 3 (no oscillation), no damping |

Every lesson ends with a quiz of three questions. A wrong answer shows why it is wrong and why the right answer is right, and a button sets up the simulation so the student can check it. The tabs can be opened in any order.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site: page, styles and code in one file |
| `README.md` | This file |
| `NOTES.md` | Goals, sources, assumptions, AI use, tests and improvements |

## Run it locally

Open `index.html` in a browser. No build step and no server are needed. The page loads three fonts from Google Fonts; without internet it falls back to system fonts and still works.

## Publish with GitHub Pages

Settings → Pages → Deploy from a branch → `main` and `/ (root)` → Save.

## Model in one paragraph

The mass moves in one dimension with a(t) = (−k·x − b·v) / m. Each frame is split into steps of 1 ms: first the velocity is updated, then the position (semi-implicit Euler). x is measured from the equilibrium position and is positive downward, so gravity does not appear in the equation. See `NOTES.md` for the assumptions and the measured accuracy.
