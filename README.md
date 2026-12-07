# Glimpico engine demo

**[Try global exposure](https://yury-dymov.github.io/glimpico-engine-demo/?tool=exposure&v=52779ae)**

Start with the sample +0.6 EV suggestion, then use the host slider to brighten or
darken the picture. **Reset to original · 0 EV** restores the untouched working
pixels without discarding the crop. Switch between **Full image + grid** and
**Cropped preview**, change the ratio, or drag the crop to see both tools compose.

EV is absolute, finite and between −5 and +5. +1 EV doubles linear light; −1 EV
halves it. The engine decodes sRGB, applies `2 ** ev`, clips and re-encodes; alpha
is unchanged. Every change starts from the original working image, not the
previous result. This is a preview, not RAW processing or lost-detail recovery.
Highlights can clip, but reset recovers the preserved working source.

Expand **Agent tool · set_exposure** to edit and apply a sample suggestion.
Invalid values leave the last good view unchanged. No live model is called.
Loading a local image starts at 0 EV with a full, free crop; **Restore example**
reloads the example crop and exposure suggestion. The host owns the slider/UI;
the engine owns validation, exposure and image/crop preview.

**[Try interactive crop](https://yury-dymov.github.io/glimpico-engine-demo/?tool=crop&v=52779ae)**

Drag inside the frame to move it; drag an edge or corner to resize. Choose any
of the nine standard portrait/landscape ratios, or **Free form**. Switch between
**Full image + grid** and **Cropped preview** without changing the original.
The live bounds readout is driven by engine callbacks.

**[Try custom ratios: 1:1, 4:5 and 21:9](https://yury-dymov.github.io/glimpico-engine-demo/?tool=crop&cropRatios=1:1,4:5,21:9&v=52779ae)**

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

Generated from engine candidate `52779ae196f578a4c41f8c129605b65904e5280a` for
visual evaluation. The exposure source PR remains open for human review;
this demo publication does not merge the engine change.
Artifact SHA-256: `f66e6b9c73a8efc293cd76ef87c0192a0fe3df5eba27083656ee1cf0e4c44ab8`.
Embedded module SHA-256: `813c57476f462d06e19043ada2f622caefceae67ced7700518f2191eb2184008`.
Previous public demo ref (rollback): `e05621b9356a04f406760071ff58fc5fb8a9859b`.
Earlier rollback retained in history: `a3c3b5e4d36bbf1e35a15916c051cacdb882c84f`.
