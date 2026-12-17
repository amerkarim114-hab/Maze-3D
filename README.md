<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# Labyrinth

A maze that carves itself, builds itself in 3D, and then walks you through the answer.

## What it does

- **Recursive backtracking** - every cell visited once, one wall knocked out each time, which gives long winding corridors
- **A perfect maze** - cells minus one openings, so there is exactly one path between any two cells and no loops
- **Breadth-first solve** - the shortest route from the entrance to the far corner, drawn as a glowing ribbon of tiles
- **Walk mode** - the camera flies down that route at eye height, so you see the corridors from inside
- **Live controls** - size from 8 to 34 cells a side, wall height, and a seed you can scrub
- **Readouts** - cells, wall segments and the length of the solution

## Controls

- Drag to orbit, scroll to zoom (walk mode takes over the camera)
- Solve, walk, rotate, new maze

## Built with

JavaScript, Three.js and WebGL. The generator, the solver and the geometry are written for this project.

## Author

Amer Karim

## Run it

Open index.html in a browser, or visit the GitHub Pages link.
