# Glimpico overlay tester

**[Open the animated scene demo](https://yury-dymov.github.io/glimpico-engine-demo/?tool=scene)**

Click **Play timed cue** to hide the prepared overlays, fade the set in, then fade
it out. Use **Try numbered points**, **Try highlights + arrows** and **Try crop
guides** to compose feedback on the same picture. Crop guides suggest framing;
they do not crop or edit pixels. Each focused tool changes only its own
annotations. Change the fade-in and fade-out durations or easing curve under
**Animation plugin** and replay. Hover or focus a description phrase to animate
its overlay independently. Reduced motion uses immediate changes.

The **Heatmaps** tab keeps the four-view tester: source, physical contrast
heuristic, authored semantic regions and illustrative attention blend, with sample
JSON and PNG export. These are not measured gaze or a trained saliency model.

This repository contains only the generated static demo artifact. The bundled
sample is an original geometric drawing, made without third-party artwork.
Your local images and JSON stay in your browser. No image uploads, API key,
model calls, or backend are involved.

Generated from engine merge `20808915d637c95e8ecc22c5cc0d99c811b1d07f`.
You can also download `index.html` and open it locally without a server.
