# T2 Predictions — Batch 054

## `images json predictions/`

This folder contains the final Faster R-CNN predictions for all 49 assigned T2 frames (IDs 2651–2699). The JSON annotations record the predicted bounding boxes and class labels for each frame.

## `images png predictions/`

This folder contains 10 PNG examples for visual comparison. Each image shows the same T2 frame in three panels, from left to right:

1. **Original** — the frame without annotations.
2. **Run 3** — geometric proposals classified by R6 and refined by the Reg-R4 bounding-box regressor.
3. **Faster R-CNN** — predictions from the final detector, corresponding to the annotations in `images json predictions/`.

The frame ID above each panel links the visual example to its JSON predictions.
