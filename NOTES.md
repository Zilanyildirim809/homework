# Notes for Spring Lab

## Goal and audience

Teach first-year physics students how a mass on a spring behaves, by letting them change the parameters and see the result at once, then check their understanding with a quiz. The page is not only an animation: every lesson ties the simulation to a formula, a worked example and questions.

Learning goals. After the three lessons a student can:

1. Use F = −k·x to find the spring force and explain the minus sign.
2. Predict how the period changes with m and k, and explain why the amplitude does not matter.
3. Explain damping (energy loss, critical damping) and read it from the graphs.

## Sources

- OpenStax, *University Physics Volume 1*, Chapter 15 Oscillations: 15.1 Simple Harmonic Motion, 15.2 Energy in Simple Harmonic Motion, 15.5 Damped Oscillations. Free at openstax.org. The three pages are linked at the bottom of the site.
- R. Hooke (1678): the original statement of Hooke's law.
- Semi-implicit (symplectic) Euler method: standard numerical methods material.

## Assumptions of the model

- Ideal spring without mass, obeying F = −k·x (small stretch, elastic range, never slack).
- One-dimensional motion.
- Viscous damping, F = −b·v.
- Gravity is not in the equation. It only moves the equilibrium point by m·g/k, and x is measured from there. The axis is positive downward.
- SI units everywhere. Slider ranges: m 0.2 to 5 kg, k 5 to 100 N/m, b 0 to 3 kg/s.
- Time step 1 ms, semi-implicit Euler.

## How AI was used

The code, the lesson text and the quiz were written together with an AI assistant (Claude) over several rounds. The AI wrote the first versions and I tested, reviewed and asked for changes. Main rounds:

1. First version: drag and release, sliders, two graphs.
2. Second round: colours, 3D-looking spring, wave trail, English text.
3. Third round: trail behind the mass, sound.
4. Fourth round, after checking the brief: three lessons with derivations, worked examples, "Try it" buttons, quizzes with explanations for every answer, assumptions, sources, keyboard control, README and these notes. Fixes: sound off by default, page scrolling no longer blocked (Ctrl + scroll to zoom), axes with units and a note about the downward direction.

Checking the AI's work:

- The formulas were compared with the sources above and calculated by hand.
- The numbers in the lessons were recalculated (6 N, 2.81 s, 1.405 s, 2 kg/s, 1.451 s).
- The simulation was compared with the formulas (test table below).

**My own decisions**

- **Why I chose the spring.** At first I looked at planetary orbits and fractals, but they felt too hard to explain to someone else. The spring is on the teacher's list and I already know the idea from physics class: pull the mass, let go, it bounces. I wanted a topic I can really explain in front of the class, not only show.
- **What I asked the AI to change.** I asked for English text, a trail behind the mass, a sound when I release it, and later for lessons and quizzes, because the teacher wants the site to teach and not only move. I also asked for the sound to be off by default and for the page to scroll normally on a phone.
- **What I tested myself.** I opened the page in my computer browser and dragged the mass, moved the three sliders, used Ctrl + scroll and the Zoom buttons, and went through the lessons. I answered some quiz questions wrong on purpose to see the explanations. I also checked one period by hand: for m = 1 kg and k = 20 N/m, T = 2π·√(1/20) = 1.405 s, and the page shows the same value.

## Tests

The measurements were done in a headless browser by running the simulation code for 40 simulated seconds per case (after the release at x = 1 m). "Measured" is the period the page itself measures between two upward crossings of equilibrium.

| m (kg) | k (N/m) | b (kg/s) | Formula period (s) | Measured period (s) | Max energy deviation (b = 0) |
|---|---|---|---|---|---|
| 1 | 20 | 0 | 1.4050 | 1.4050 | 0.22 % |
| 2 | 50 | 0 | 1.2566 | 1.2566 | 0.25 % |
| 4 | 16 | 0 | 3.1416 | 3.1416 | 0.10 % |
| 5 | 5 | 0 | 6.2832 | 6.2832 | 0.05 % |
| 0.2 | 100 | 0 | 0.2810 | 0.2810 | 1.13 % |
| 1 | 20 | 0.2 | 1.4053 | 1.4052 | not applicable (energy is lost) |
| 5 | 5 | 0.2 | 6.2844 | 6.2844 | not applicable (energy is lost) |

Other checks:

| Test | Expected | Result |
|---|---|---|
| Amplitude after about 10 s, m = 1, k = 20, b = 0.2 | e^(−b·t/2m) = 0.3738 at t = 9.84 s | 0.3738 |
| Overdamped, m = 0.2, k = 5, b = 3 (critical value 2.00) | no oscillation, returns to 0 | 0 crossings of equilibrium, x = 0.00001 m after 6 s |
| Page shows "no oscillation" when k/m − (b/2m)² ≤ 0 | yes | yes |
| Quiz: a right answer shows "Correct!", a wrong answer shows the reason and the correct answer | yes | yes |
| Finishing a quiz shows the score and marks the lesson tab with a tick | yes | yes (2 / 3 in my test) |
| "Try it" buttons set m, k, b and the starting position | yes | yes (b = 3 gives "no oscillation") |
| Arrow keys move the mass when the stage is focused | yes | yes (0.64 m to 0.82 m after two presses) |
| Mouse wheel without Ctrl scrolls the page, with Ctrl zooms | yes | yes (scale 130 to 204 with Ctrl) |
| Sound is off when the page opens | yes | yes |
| No console errors, no horizontal scrolling at 375 px width | yes | yes |

Energy deviation grows a little for small mass and large k because the oscillation is fast (0.28 s) compared with the 1 ms step. It stays near 1 %, which is not visible in the bars.

## Edge cases

- Large damping: the period row shows "no oscillation" and the mass returns without crossing equilibrium.
- Changing a slider while the mass moves: the energy reference is raised, so the bars never show negative values.
- Very small and very large masses and spring constants (slider limits) work in the tests above.
- Reduced motion: if the system asks for it, sparks and flicker are turned off.
- Without internet: system fonts are used, everything else works.

## Known limits

- Touch behaviour (one finger scrolls the page unless it starts on the mass, two fingers zoom) is written in the code, but I have not tested it on a physical phone.
- Sound was not listened to during development. It is off by default.
- The lessons are not locked. A student can open any tab and skip the quiz.
- The quiz checks answers but the simulation does not check a task (for example "reach a period of 2 s").
- The model is linear. Large stretches of a real spring are not modelled.

## Improvements made after review

| Problem found | Fix |
|---|---|
| No quiz | Nine questions with an explanation for every option |
| Very short explanations | Longer text, derivations, worked examples, assumptions, sources |
| Tests not written down | Test table in this file |
| Sound on by default | Off by default |
| Page could not be scrolled over the simulation | Wheel zooms only with Ctrl, touch grabs only near the mass |
| Axis unclear and without units | Labels with units and a note that x is positive downward |
| Mouse only | Arrow keys also move the mass |

## Possible next steps

- Hands-on tasks that the page checks itself.
- Lessons that unlock one after another.
- A second spring next to the first one for comparison.
