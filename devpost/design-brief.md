---
status: approved
---

# Design brief: See the Current

## The one spatial moment
A first-year student at their desk predicts what a simple circuit will do, pinches its switch, and watches glowing dots show current flowing or stopping. They see the result and a short explanation, then continue through three beginner circuits.

## Why it belongs on glasses
- Uses: draws in the world; leaves your body free
- Why it's better than the phone or laptop version: the learner can see an enlarged circuit model in their room, with the explanation beside the circuit as they interact by pinching.

## Product or overlay
- Type: product: the virtual circuit trainer is the experience
- What the real version would sense: nothing
- Stand-in for the preview: none needed; the circuit, current and tabletop are virtual.

## Where things live
- Where the user is looking during the main task: at the virtual tabletop and circuit, just below eye level and within comfortable pinch reach.
- Virtual tabletop and circuit: fixed in the world in the same spot throughout the experience. Place the circuit about 50 cm away and make it about 30 cm wide. Use enlarged, easy-to-see components rather than life-size components. Choose a reachable tabletop height slightly below eye level (default). Keep the rest of the view clear.
- Prediction question and two large answer buttons: beside the circuit on the tabletop.
- Switch: on the circuit, next to its open/closed state. Only the circuit, prediction controls and switch occupy the tabletop during a level.
- Level label and progress dots: a small label above the circuit showing “Level N of 3” and the level name, with three dots that fill as levels are completed.
- Finish screen: in the same tabletop area, showing “3/3 circuits explored” separately from “Correct first predictions: X/3,” plus “Play again.”

## Hands and input
- Make a prediction: pinch one of two large buttons. The selected answer stays highlighted and can be changed until the switch is pinched.
- Start or rerun a circuit: after a prediction, pinch the glowing switch. A new prediction is required before each switch run, on every level and retry.
- Level 1 repair: after the reversed LED result, pinch “Flip LED” to turn it around; predict again and pinch the switch to run the forward-facing LED. “Next level” appears only after this flipped-forward run.
- Level 2 resistor swap: after the 10 ohm result, show only “Try 470 ohm.” When pinched, the current stops, the switch opens, the 10 ohm resistor lifts out, a labelled 470 ohm resistor slides into place, and a fresh LED replaces the burnt one. Predict again and pinch the switch. “Next level” appears only after the 470 ohm run.
- Try again: repeat the current step with the switch open, a fresh LED, an empty capacitor and a new prediction. Keep the level's current LED direction or resistor.
- Move forward: pinch “Next level” only when it appears after the required run for that level. Do not advance automatically.
- Replay: pinch “Play again” to reset all state and return to Level 1 on the same tabletop, without an intro screen.
- Targets are big and highlight when aimed at.
- Voice (if any) and the button that does the same job: none.

## When things show
- At each level start: show the level label, open circuit with switch disabled, a level-specific prediction question and two large choices. The switch stays locked until a choice is selected, including after choosing “Try again.” The switch becomes visibly ready only after a choice is selected.
- After a switch run: lock that prediction and show the circuit outcome, the learner's guess beside what happened, and one sentence explaining why. “Try again” repeats the current step with the switch open, a fresh LED, an empty capacitor and a new prediction, while keeping the level's current LED direction or resistor. Show “Next level” only after the required final run for that level. Do not advance automatically.
- Level 1: use a 3 V source with a resistor. Question “LED flipped. Will it light?” with “Yes” and “No.” With the LED reversed, closing the switch leaves the dots still and LED dark, with a small blocking marker on the LED. Show “Flip LED”; flipping it turns the LED around. A fresh prediction and switch run then show moving dots and a lit LED. “Next level” appears only after this flipped-forward run.
- Level 2: use a 9 V source and an LED with about a 2 V drop. Question “10 ohm resistor. Will the LED survive?” with “Survive” and “Burn.” With 10 ohm, dots rush, the LED heats from orange to red and burns out; the broken circuit stops the dots. After the 10 ohm result, show only “Try 470 ohm.” That action swaps in 470 ohm and a fresh LED with the switch open. After a new prediction and the 470 ohm run, show steady dots and an evenly glowing LED, then show “Next level” and both results side by side: “10 ohm: about 700 mA, burnt out” and “470 ohm: about 15 mA, safe,” with “More resistance means less current.” Mark both current values as approximate and simplified.
- Level 3: use a 9 V source, 470 ohm resistor, 4700 uF capacitor and LED in series. Start with an empty capacitor. Question “Will the LED stay on?” with “Stay on” and “Fade out.” After closing the switch, dots move and the LED lights. Over several seconds, dots slow and the LED dims to off while a capacitor fill bar rises. At the end show “The capacitor is charged, so current has almost stopped.”
- Current visualization: use the same glowing dots in all levels to show conventional current from + to −. Never call them electrons. Faster and denser dots mean more current; no dots mean no current. Speeds are illustrative, not to scale. Communicate state with motion, brightness and short labels, not colour alone.
- Level completion: count a level complete after the learner has watched its result and seen the explanation, even if the guess was wrong. Fill that level's progress dot. On “Next level,” clear the old circuit, result and buttons and show the next circuit in the same place with its switch open.
- Prediction scoring: count only the first prediction in each level toward the correct-guess count. Predictions made on “Try again” and later runs do not count. The maximum correct-guess count is 3.
- Finish: after Level 3, show “3/3 circuits explored” separately from “Correct first predictions: X/3,” and show “Play again.” Replay resets predictions, correct-guess count, progress dots, capacitor charge to empty, LED orientation, resistors and burnt parts.
- If something needs attention out of view: none; keep the task and controls together in view.

## Done criteria
Each one can be checked in Lens Studio's preview.
1. The switch cannot be pinched until a prediction is made, on every level and every retry.
2. In Level 2, 10 ohm burns the LED and stops the dots; 470 ohm keeps it glowing steadily, and both results appear side by side.
3. The dots behave correctly: still when the LED is reversed in Level 1, and slowing to a stop as the LED fades in Level 3.
4. The learner can finish all three levels using only pinches; the finish screen shows “3/3 circuits explored” separately from “Correct first predictions: X/3,” with X no greater than 3.
5. “Play again” returns to Level 1 with everything reset, including an empty capacitor and a fresh LED. The finish screen shows “3/3 circuits explored” separately from the correct-guess count.

## Out of scope
- Free wiring
- A general circuit simulator
- Camera recognition
- Extra levels

## Risks and open questions
- Circuit current animation speeds and dot density are illustrative, not to scale; the brief does not define a full electronics simulation.
- Real glasses comfort and hand-tracking feel are unproven in the Lens Studio preview.

## Build notes for CLAD
- Build for SPECS so it runs and can be demonstrated in Lens Studio's preview. No SPECS device is available.
- Use Spectacles Interaction Kit (SIK) and UI Kit for all interactions, so they work with the mouse in Interactive Preview and with LEAF.
- Build any stand-in exactly as described above, and keep it obvious in the scene.
- Use centimeters for scale. Place the circuit about 50 cm away and make it about 30 cm wide, with enlarged, easy-to-see components. Keep content inside the user's view during the main task.
- The display is additive: black renders as transparent. Don't rely on black or very dark content to be seen; keep text light and readable from where the user stands.
- Get the basic flow working first, then add detail.
- Write LEAF scenarios for each done criterion, run them in preview, and report which pass. Say which criteria have no test.
- Don't record, identify, or follow people.

## After the build: judge it
This part is for you, after CLAD finishes.

1. **Does it work?** Ask your agent which LEAF tests passed and which done criteria have no test.
2. **Walk around it.** Open the preview in Interactive Preview. Use WASD to move, Q and E to go down and up, and right-drag (or hold Shift) to look around. Clicking acts as a pinch. Stand where a user would and look at the task.
3. **Ask the three questions.**
   - Does it use what I'm looking at?
   - Does it put something in my space, where it belongs?
   - Does it free my hands or let me keep my eyes up?
   - Would it be just as good on a phone? If so, what would make it need the glasses?
4. **Check comfort.**
   - Everything I need is in view while I do the task. Nothing sits at the edges, behind me, or stuck to my face.
   - Every control is within reach of someone standing there.
   - Text reads easily from where I stand. No dark UI disappearing.
   - Things show when needed and get out of the way.
5. **Label what you know.** Write "logic proven" next to anything the tests and preview show working, and "feel unproven" next to anything only real glasses could tell you (comfort over time, real hand tracking, real recognition).
6. **Fix with design notes, not code.** Tell your agent what to change in design terms, for example: "Move the step card 15 cm lower and next to the pan. Make the Next button twice as big. Re-run the tests." If a fix takes under a minute, like nudging a panel, do it yourself in the scene.
7. **Submit.** Record a video under 2 minutes of your Lens in the preview, public on YouTube. Make your repo public with your Lens Studio project and this `devpost/` folder. Details are on the hackathon site: https://learn-specs.devpost.com/resources
