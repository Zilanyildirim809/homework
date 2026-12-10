# Notes for Wave Interference Lab

## Goal and audience

Teach first-year physics students why two wave sources produce bright and dark lines, by letting them move the sources and a probe and see the result at once, then check their understanding with a task and a quiz in each lesson. The page is not only an animation: every lesson ties the picture to a formula, a derivation and a worked example.

Learning goals. After the three lessons a student can:

1. Use v = f·λ and explain superposition (displacements add).
2. Decide from the path difference Δ whether two waves add up (Δ = mλ) or cancel (Δ = (m + ½)λ), and say what a phase offset does.
3. Explain the fringe spacing Δy = λL/d of a two-source pattern and what changes it.

## Sources

- OpenStax, *University Physics Volume 1*, 16.1 Traveling Waves (speed, wavelength, frequency).
- OpenStax, *University Physics Volume 1*, 16.5 Interference of Waves (superposition, constructive and destructive interference).
- OpenStax, *University Physics Volume 3*, 3.1 Young's Double-Slit Interference (fringe positions and spacing).

All three are free at openstax.org and linked at the bottom of the site.

## Assumptions of the model

- Surface waves in two dimensions, circular around each point source.
- Small amplitude, so the waves simply add (linear superposition).
- Amplitude a(r) = 1/√(1 + r/6): about 1/√r far away (energy spread over a circle), softened near the source so it does not become infinite.
- The same speed everywhere and no reflection at the edges.
- The sources have been running for a long time (steady state, no start-up).
- Both sources have the same frequency and a constant phase offset.
- Lengths in metres, time in seconds. The screen is the dashed line at x = +6 m, the sources start at x = −6 m, so L = 12 m.

## How AI was used

The code, the lesson text and the quiz were written together with an AI assistant (Claude) over several rounds. The AI wrote the first versions and I tested, reviewed and asked for changes. Main rounds:

1. First version: two draggable sources, sliders, waves and intensity views.
2. Second round: draggable probe with r₁, r₂, path difference and phase difference, two graphs.
3. Third round: three lessons with derivations, worked examples, "Try it" buttons, tasks that the page checks and quizzes with explanations for every option. Lessons unlock one after another.
4. Fourth round, checks: the measured fringe spacing was 4 to 13 % larger than the formula. The reason is that the formula is for a screen very far away, so the lesson text now says so, and the graph shows green ticks at the exact fringe positions instead of only the formula value.

Checking the AI's work:

- The formulas were compared with the sources above.
- The numbers in the lessons were recalculated (v = 1 m/s, Δ = 2 m and 2.5 m, spacing 3 m).
- The simulation was compared with the formulas (tables below).

**My own decisions**

- **Why I chose wave interference.** It is on the teacher's list, I can see the result when I drag a source, and the idea (waves add or cancel) is easy to explain in front of the class. It also needs dragging and zooming, which the assignment asks for.
- **What I asked the AI to change.** I asked for English text, a different topic from the spring, lessons with quizzes because the teacher wants the site to teach, and a page that scrolls normally on a phone.
- **What I tested myself.** I opened the page in my computer browser, dragged the sources and the probe, moved all four sliders, zoomed, switched to the Intensity view and went through the lessons. I answered some quiz questions wrong on purpose to read the explanations.

## Tests

All numbers come from running the page's own functions in a headless browser, with sources at x = −6 m, screen at x = +6 m (L = 12 m) and equal phase.

**Fringe spacing, formula λL/d against the spacing measured from the intensity curve:**

| λ (m) | d (m) | Formula (m) | Measured (m) | Difference |
|---|---|---|---|---|
| 1 | 4 | 3.000 | 3.131 | 4.4 % |
| 1 | 6 | 2.000 | 2.177 | 8.9 % |
| 1 | 8 | 1.500 | 1.693 | 12.8 % |
| 1.5 | 4 | 4.500 | 4.881 | 8.5 % |
| 0.8 | 5 | 1.920 | 2.064 | 7.5 % |
| 2 | 6 | 4.000 | 4.340 | 8.5 % |
| 0.6 | 3 | 2.400 | 2.631 | 9.6 % |

The formula is the far-field limit (screen very far away compared with d²/λ). Here L is only 12 m, so the measured spacing is larger. The difference grows with d.

**Bright fringes, exact positions (green ticks) against peaks of the intensity curve** (λ = 1 m, d = 4 m): ticks at −7.00, −3.14, 0, 3.14, 7.00 m, peaks at −6.96, −3.12, 0, 3.12, 6.96 m. The small shift comes from the amplitude decay.

**Interference at the probe** (λ = 1 m, d = 4 m, sources in phase unless noted):

| Probe position | Path difference Δ | Combined amplitude | Result |
|---|---|---|---|
| (0, 0), centre line | 0 | 100 % | constructive |
| (−3, 2) | 2.000 m = 2λ | 100 % | constructive |
| (−3, 2.71) | 2.501 m = 2.5λ | 6.1 % | destructive |
| (2, 1.04) | 0.501 m = 0.5λ | 0.9 % | destructive |
| (0, 0) with S2 at 180° | 0 | 0 % | destructive |

The amplitude is not exactly 0 % when the distances differ, because the farther source is slightly weaker.

**Other checks:**

| Test | Expected | Result |
|---|---|---|
| Wave speed readout for λ = 2 m, f = 0.5 Hz | 1.00 m/s | 1.00 m/s |
| Central intensity on the screen, phase 0° and 180° | 1.000 and 0.000 (relative to the maximum) | 1.000 and 0.000 |
| Lesson 2 and 3 tabs are locked at the start and a message appears | yes | yes |
| Quiz: wrong answer shows the reason and the correct answer | yes | yes |
| Finishing the quiz unlocks the next lesson and ticks the tab | yes | yes |
| Playing through all lessons (one answer wrong on purpose) | 8 / 9 | 8 / 9 |
| Every question has four options and four explanations | yes | yes |
| All eight "Try it" buttons set up the simulation without errors | yes | yes |
| Tasks are not done when the page opens | none | none |
| Tasks are done when the sliders or the probe are set right | yes | yes (all three) |
| Drag a source, drag the probe, drag the empty water to pan | yes | yes |
| Mouse wheel without Ctrl scrolls the page, with Ctrl zooms | yes | yes (scale 41.6 to 75.8 with Ctrl) |
| Zoom buttons, Pause, view switch, Reset | yes | yes |
| Add source up to 4, remove down to 1 | yes | yes |
| Arrow keys move the selected object by 0.25 m | yes | yes (probe moved 0.5 m after two presses) |
| One finger on a source or the probe drags it, one finger on the water scrolls the page, two fingers zoom | yes | yes with simulated touch events |
| No console errors, no horizontal scrolling at 375 px width | yes | yes |

## Edge cases

- One source: the page shows plain circular waves and "one source" for the interference result.
- Sources dragged so that they are not one above the other: the formula spacing shows "—" because the formula no longer applies, the green ticks and the measured value still work.
- Sources dragged very close or on top of each other: the distance slider stays between 1 and 8 m, the real distance is shown in the label.
- Objects cannot be dragged more than 30 m from the origin.
- Reduced motion: the pulsing of the source rings is switched off.
- Without internet: system fonts are used, everything else works.

## Known limits

- Touch behaviour was tested with simulated events only, not on a physical phone. Please test on a phone.
- The Google Fonts could not be loaded in my test environment, so I did not see how the page looks with them.
- The probe graph shows the last 10 seconds as if the sliders had never moved (it is calculated, not recorded).
- The fringe formula is the far-field approximation. In this tank it is 4 to 13 % off (table above).
- Water waves are idealised: no reflection, no dispersion, perfect circular spreading.

## Improvements made after review

| Problem found | Fix |
|---|---|
| Measured spacing differed from the formula | Lesson text explains the far-field limit, green ticks show the exact positions |
| Distance labels hard to read on the waves | Dark background behind the labels |
| Pointer capture could throw an error | Wrapped so that the page keeps working |
| Page too long to follow without order | Lessons unlock one after another after each quiz |
| Phone view too zoomed in at the start | The view fits the screen width at the start and after Reset |

## Suggested commit history

Use several small commits so that the history shows real work, for example: "Add two wave sources and sliders", "Add intensity view and probe", "Add graphs", "Add three lessons and quizzes", "Add tasks and locked lessons", "Fix touch and zoom", "Add README and notes".
