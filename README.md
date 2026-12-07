# Glimpico engine demo

**[Try interactive crop](https://yury-dymov.github.io/glimpico-engine-demo/?tool=crop&v=a9c8cb3)**

Drag inside the frame to move it; drag an edge or corner to resize. Choose any
of the nine standard portrait/landscape ratios, or **Free form**. Switch between
**Full image + grid** and **Cropped preview** without changing the original.
The live bounds readout is driven by engine callbacks.

**[Try custom ratios: 1:1, 4:5 and 21:9](https://yury-dymov.github.io/glimpico-engine-demo/?tool=crop&cropRatios=1:1,4:5,21:9&v=a9c8cb3)**

The host can supply optional `ratios` to the crop module and editor. The demo's
`cropRatios` query replaces fixed choices; omit it for the nine defaults, or
leave it empty for free form only. Free form is always available. Custom ratios
use physical image pixels. The sample tool output and validation use the same
list; excluded ratios leave the current view unchanged. Focus a handle and use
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

Generated from engine candidate `a9c8cb3e5b3da770e78f9c091dfdfa6351399261` for
visual evaluation. The engine source PR remains open for human code review;
this demo publication does not merge the engine change.
Artifact SHA-256: `544b4f985c0b6c9e91247e106652e1a57e2f5e5bf651815dbdffaae534b1d128`.
Previous public demo ref (rollback): `46366256f2ae3de5e5d2ed66b213761dd2d9850a`.
