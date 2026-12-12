# Prompt Log

## Prompt 1
**Prompt:** Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid where I can place a DC voltage source, resistors, a ground and wires, connect them, and set their values. Add a Run button that solves the circuit with nodal analysis and prints every node voltage and branch current. Start with the simplest version that works for one source and two resistors in series, and explain the code structure before writing it.
**Result:** Partly worked
**Notes:** AI gave a working app, but the default R2 was 2 kΩ instead of 1 kΩ. Project test needs both at 1 kΩ.

## Prompt 2 (manual fix)
**Prompt:** (none, I changed the value myself) Changed R2 from 2000 to 1000 in index.html.
**Result:** Worked
**Notes:** 12 V with 2 x 1 kΩ in series now gives 6 mA and 6 V at the middle node. Matches my hand calculation (12 / 2000 = 0.006 A).

## Prompt 3
**Prompt:** Extend my DC circuit simulator so it can solve any circuit of one DC source and several resistors, including parallel and mixed (series plus parallel) connections, using nodal analysis (G·V = I). Show every node voltage and every resistor current. Explain how the solver builds the G matrix before writing the code. Give me the complete updated index.html.
**Result:** Worked
**Notes:** Tested a mixed circuit: 12 V source, R1 = 1k in series with R2 = 2k in parallel with (R3 = 1k + R4 = 3k). Hand calculation: total R = 2.333k, I = 5.143 mA, N2 = 6.857 V, N3 = 5.143 V. Simulator matched all node voltages and branch currents. KCL at N2 checks (3.429 + 1.714 = 5.143 mA).

## Prompt 4
**Prompt:** Add a new circuit to the "Load example" dropdown in my simulator called "Circuit 2: R1 in series with R2 parallel R3". It has a 12 V source, R1 = 1 kΩ from the source + node to node N2, R2 = 3 kΩ and R3 = 6 kΩ side by side from N2 to ground, and a ground at the source −. Wire it correctly so pressing Run gives source current 4 mA, N2 = 8 V, R2 = 2.667 mA and R3 = 1.333 mA. Do not change anything else. Give me the complete updated index.html.
**Result:** Worked 
**Notes:** Added Circuit 2 as a loadable example. Hand calculation: I = 4 mA, N2 = 8 V, R2 = 2.667 mA, R3 = 1.333 mA. Simulator matched.

## Prompt 5
**Prompt:** Refactor this into one generic `solve(circuit)` function using nodal analysis. Each circuit must be plain data like `{name, nodes, parts:[{type:'V' or 'R', a, b, value}]}`, with node 0 as ground. Keep the current circuit as the first entry in a `circuits` array. Add a dropdown to pick a circuit and a Run button that solves the selected one. Don't change anything else.
**Test:** The existing circuit gives the same answer as before the refactor.
**Result:** same answer
**Worked?** Yes 
**Notes:** Circuits are now data in the `circuits` array. The solver is written once. Renamed load examples to more meaningful names.

## Prompt 6
**Prompt:** Remove the option of board drawing from this simulator code.
**Result:** Removed the "Board drawing" dropdown. Run now always solves the circuit drawn on the board, and presets are loaded only through "Load example".