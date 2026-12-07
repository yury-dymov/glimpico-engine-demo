# Glimpico engine demo

**[Try interactive crop](https://yury-dymov.github.io/glimpico-engine-demo/?tool=crop&v=4222dd5)**

Drag inside the frame to move it; drag an edge or corner to resize. Choose any
of the nine standard portrait/landscape ratios, or **Free form**. Switch between
**Full image + grid** and **Cropped preview** without changing the original.
The live bounds readout is driven by engine callbacks. Focus a handle and use
arrow keys (Shift moves farther); Escape cancels a drag.

Expand **Agent tool · set_crop** to edit and apply sample tool output. No live
model is called. Your local images and JSON stay in your browser: no uploads,
API key, model calls or backend. Preview uses at most 512 working pixels per side,
not a full-resolution export pipeline.

The **Scenes** tab keeps animated highlights, arrows, numbered points and inert
crop-guide annotations. The **Heatmaps** tab keeps the original illustrative
four-view tester; these are not measured gaze.

This repository contains only the allowlisted generated static artifact. Its
sample is an original geometric drawing, without third-party/private artwork.
You can download `index.html` and open it locally without a server.

Generated from engine candidate `4222dd5ffc8a601dc16f3da33d95f508267d57ce` for
visual evaluation. The engine source PR remains open for human code review;
this demo publication does not merge the engine change.
Artifact SHA-256: `3475b4814caf0738c2e9693c752890e32447cc57ee1fe04a1ddccedf66c50ee4`.
Previous public demo ref (rollback): `c99a13755780ad90d08b4be95221eac738ab2d7a`.
