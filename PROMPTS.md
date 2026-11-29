# Prompt Log

## Prompt 1
**Prompt:** Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid where I can place a DC voltage source, resistors, a ground and wires, connect them, and set their values. Add a Run button that solves the circuit with nodal analysis and prints every node voltage and branch current. Start with the simplest version that works for one source and two resistors in series, and explain the code structure before writing it.
**Result:** Partly worked
**Notes:** AI gave a working app, but the default R2 was 2 kΩ instead of 1 kΩ. Project test needs both at 1 kΩ.

## Prompt 2 (manual fix)
**Prompt:** (none, I changed the value myself) Changed R2 from 2000 to 1000 in index.html.
**Result:** Worked
**Notes:** 12 V with 2 x 1 kΩ in series now gives 6 mA and 6 V at the middle node. Matches my hand calculation (12 / 2000 = 0.006 A).