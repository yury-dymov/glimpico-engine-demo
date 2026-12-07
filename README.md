# Glimpico engine demo

**[Try global exposure](https://yury-dymov.github.io/glimpico-engine-demo/?tool=exposure&v=0d84de7)**

Start with the sample +0.6 EV suggestion, then use the host slider to brighten or
darken the picture. **Reset to original · 0 EV** restores the untouched working
pixels without discarding the crop. Switch between **Full image + grid** and
**Cropped preview**, change the ratio, or drag the crop to see both tools compose.

EV is absolute, finite and between −3 and +3. +1 EV doubles linear light; −1 EV
halves it. The engine decodes sRGB, applies `2 ** ev`, clips and re-encodes; alpha
is unchanged. Every change starts from the original working image, not the
previous result. This is a preview, not RAW processing or lost-detail recovery.
Highlights can clip, but reset recovers the preserved working source.

Expand **Agent tool · set_exposure** to edit and apply a sample suggestion.
Invalid values leave the last good view unchanged. No live model is called.
Loading a local image starts at 0 EV with a full, free crop; **Restore example**
reloads the example crop and exposure suggestion. The host owns the slider/UI;
the engine owns validation, exposure and image/crop preview.

**[Try interactive crop](https://yury-dymov.github.io/glimpico-engine-demo/?tool=crop&v=0d84de7)**

Drag inside the frame to move it; drag an edge or corner to resize. Choose any
of the nine standard portrait/landscape ratios, or **Free form**. Switch between
**Full image + grid** and **Cropped preview** without changing the original.
The live bounds readout is driven by engine callbacks.

**[Try custom ratios: 1:1, 4:5 and 21:9](https://yury-dymov.github.io/glimpico-engine-demo/?tool=crop&cropRatios=1:1,4:5,21:9&v=0d84de7)**

The host can supply optional `ratios` to the crop module and editor. The demo's
`cropRatios` query replaces fixed choices; omit it for the nine defaults, or
leave it empty for free form only. Free form is always available. Custom ratios
use physical image pixels. The sample tool output and validation use the same
list; excluded ratios leave the current view unchanged. Focus a handle and use
arrow keys (Shift moves farther); Escape cancels a drag.

Expand **Agent tool · set_crop** to edit and apply sample tool output. Your local
images and JSON stay in your browser: no uploads, API key, model calls or backend.
Preview uses at most 512 working pixels per side, not a full-resolution export
pipeline.

The **Scenes** tab keeps animated highlights, arrows, numbered points and inert
crop-guide annotations. The **Heatmaps** tab keeps the original illustrative
four-view tester; these are not measured gaze.

This repository contains only the allowlisted generated static artifact. Its
sample is an original geometric drawing, without third-party/private artwork.
You can download `index.html` and open it locally without a server.

Generated from engine candidate `0d84de765351c41fa0e1662dfb5ff6e881ef9211` for
visual evaluation. The exposure source PR remains open for human review;
this demo publication does not merge the engine change.
Artifact SHA-256: `c5a50e28a73b52802cdf2f655a025b5ff7b1123023a34410196a8c16aa9504b3`.
Embedded module SHA-256: `ca86e8af35bf7c074479082a48b0880dc5fe6eb44072e0b47314a462132166a8`.
Previous public demo ref (rollback): `a3c3b5e4d36bbf1e35a15916c051cacdb882c84f`.
