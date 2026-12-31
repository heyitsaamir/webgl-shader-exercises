# webgl-shader-exercises

Small, self-contained WebGL experiments. Each is a single HTML file — open it in a browser, no build step.

## Vial of water

| File | What it is |
|---|---|
| `index.html` | Canvas 2D version: a draggable vial with sloshing water (spring-column heightfield), bubbles and droplets. |
| `shader.html` | The same thing ported to WebGL2: state stays in JS, all drawing happens in one full-screen fragment shader. |
| `lit.html` | Lit, curved glass: refraction, Fresnel reflections, a cork stopper, the light follows the mouse. Tap twice to crack the vial (or drop it hard); water seeps out and puddles on the floor. |

## Painterly landscape — `paint.html`

A ray-marched landscape repainted as an oil painting, built up in stages (keys `1`–`5` switch views):

1. **scene** — hills, river, trees, drifting clouds, rendered to an offscreen texture
2. **flow** — per-pixel stroke direction / size / region written alongside the colour
3. **patches** — anisotropic Kuwahara filter steered by the flow
4. **strokes** — one brush dab per screen cell, colour picked up at its centre
5. **impasto** — paint thickness + canvas weave, lit via screen-space normals
