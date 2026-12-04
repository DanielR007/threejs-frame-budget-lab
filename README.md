# Frame Budget Lab

Daniel Rothman, UC Santa Cruz

Can a model estimate which Three.js settings will exceed a **16.67 ms render budget** on a scene held out of training? I built a controlled benchmark and used paired measurements to evaluate the model’s tuning recommendations.

**[Open the interactive demo](https://danielr007.github.io/threejs-frame-budget-lab/)**

**[Read the project report](ThreeJS_Frame_Budget_Report.pdf)**

## Try the demo

- Start with **Neon Arcade** and click **Apply suggested edit**. One resolution change takes the matched recorded median from **21.4 ms to 10.0 ms**.
- Pick the other scenes to see three more measured before-and-after examples.
- Change the scale, object count, shadows, materials, or instancing, then select **Measure on this browser** to see a fresh six-frame sample on your device.

## Results

I measured 936 rendering configurations across 13 procedural scenes. Four scenes supplied the 288 held-out configurations. The selected neural model reached **97.4% balanced accuracy** and **0.994 ROC-AUC**. In the paired tuning evaluation, budget misses fell from **56 to 37** across 96 starting configurations, with resolution reduced in 52. The logistic baseline reached **0.997 ROC-AUC** and matched the neural tuning counts.

The recorded benchmark used Chromium with **SwiftShader software WebGL**. Timings include rendering and a synchronous one-pixel readback. They measure compliance with a render budget in that setup. The browser demo displays device-local timings separately.

The preview bundles [Three.js r170](https://github.com/mrdoob/three.js/tree/r170). Its MIT notice is included in the demo footer.
