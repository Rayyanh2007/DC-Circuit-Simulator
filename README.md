DC Circuit Simulator

A browser-based tool for building and analysing DC electrical circuits using nodal analysis. Build a circuit on a grid and it solves live: current flows as moving dots, and wires are coloured by voltage.

- Live Demo: https://rayyanh2007.github.io/DC-Circuit-Simulator/?utm_source=chatgpt.com

- Repository: https://github.com/Rayyanh2007/DC-Circuit-Simulator?utm_source=chatgpt.com

Features:

- Components: voltage/current sources, resistors, switches, ideal ammeter, voltmeter, op-amp (±12 V), wires and ground.
- Solver: Modified nodal analysis, multiple sources, op-amp saturation and matrix display.
- Live results: Node voltages, branch currents, power, voltage-coloured wires and animated current flow.
- Editing: Drag, wire, rotate, flip, delete, undo and redo.
- Learning: Answer-checking mode with 1% tolerance, reveal and scoring.
- Validation: Detects missing ground, floating nodes, shorted sources, open resistors and missing op-amp feedback.
- Extras: Example circuits, JSON save/load, PNG export, light and dark mode.
- Single HTML file; no installation required.

How to Use
- Open the Live Demo or index.html.
- Load an example or place components and connect them with wires.
- Add ground to establish the reference voltage.
- Edit component values and view live results.
- Use Pause/Run to control the simulation.

Technologies:
- HTML
- CSS
- JavaScript

Project Scope:

DC and ideal components only. No capacitors, inductors or AC simulation. Op-amp output is limited to ±12 V.

Author

Name: Rayyan Haroon 

Reg No.: 2026-EE-104