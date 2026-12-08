# Glimpico engine demo

**[Try radial exposure masks](https://yury-dymov.github.io/glimpico-engine-demo/?tool=masks&v=6eae025)**

The sample lifts the upper subject +1.2 EV and dims the lower distraction −1.5 EV.
Select a mask by its center or the host picker. Drag **+** to move, the edge dots
to resize, and **↻** to rotate. The solid ellipse ends the feather; the dashed
inner ellipse marks its solid area. Arrow keys edit focused handles; Shift makes
larger steps. Escape cancels a drag.

Host controls expose local EV, feather, inversion, source-relative center and
half-axis radii, and physical-pixel rotation. Add/remove masks or edit the sample
`set_radial_masks` JSON. Overlapping masks add EV with global exposure before a
single linear-light exposure/clip/sRGB encode. **Clear masks** preserves global
EV; global reset preserves masks; **Reset all light** clears both without
changing the crop. Finite local/global EV is between −5 and +5, inclusive.

Switch between **Full image** and **Cropped preview**; masks remain in source
coordinates. **Edit crop** and **Edit masks** switch the handles; **Hide handles**
hides editing chrome without changing pixels. A crop can clip a handle: use Full
image or the numbers. Expand the crop/global panels to try composition. A local
image starts with no masks, 0 global EV and a full crop; **Restore example**
restores the sample. Alpha and original working pixels are preserved.

**[Try global exposure](https://yury-dymov.github.io/glimpico-engine-demo/?tool=exposure&v=6eae025)**

Start with +0.6 EV, then use the host slider or sample `set_exposure` JSON. +1 EV
doubles linear light; −1 EV halves it. Every edit starts from the original, not
the clipped previous result. Global reset restores the original when no local
masks are present. This is an sRGB preview, not RAW processing, lost-detail
recovery or relighting. Highlights can clip; the source remains intact.

**[Try interactive crop](https://yury-dymov.github.io/glimpico-engine-demo/?tool=crop&v=6eae025)**

Drag inside the frame to move it; drag an edge or corner to resize. Choose the
nine standard ratios or **Free form**. The host can supply custom ratios:
**[1:1, 4:5 and 21:9](https://yury-dymov.github.io/glimpico-engine-demo/?tool=crop&cropRatios=1:1,4:5,21:9&v=6eae025)**.
Omit `cropRatios` for defaults or leave it empty for free form only. Expand the
`set_crop` sample to edit tool output. Invalid tool input preserves the last good
view; the engine validates the whole composed batch before applying any edit.

The **Scenes** tab retains animated highlights/arrows/points and inert crop-guide
annotations. **Heatmaps** retains the original illustrative four-view tester;
these are not measured gaze. No live model is called. Local images and JSON stay
in your browser: no uploads, API key or backend. Preview uses at most 512 working
pixels per side, not a full-resolution export pipeline.

This repository contains only the allowlisted generated static artifact:
`.nojekyll`, `README.md`, `index.html`. The sample is an original project geometric
PNG, not private/third-party artwork. All code/styles/image are embedded; download
`index.html` to open locally without a server.

Generated from engine candidate `6eae025673cda9b3f8108ce9fdcafd4977830744` for
visual evaluation. The radial-mask source PR remains open for human review;
public demo publication does not approve or merge the engine change.
Artifact SHA-256: `2957cb88beff73593cd2f0461f53b6bc57dc95e71d7419d09280327b93a67483`.
Embedded module SHA-256: `0b60473b086af7189604ff5625da53731714f006c948099207608e96ef61c59e`.
Previous public ref (rollback): `c3408c3931fe6c592a7242fba95039cfcc19fce0`.
Older rollback refs remain in Git history: `e05621b9356a04f406760071ff58fc5fb8a9859b`
and `a3c3b5e4d36bbf1e35a15916c051cacdb882c84f`.
