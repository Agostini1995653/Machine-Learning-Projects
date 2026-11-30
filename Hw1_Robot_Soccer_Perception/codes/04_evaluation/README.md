# Comparing detectors on HSLVision test scenes

Both notebooks use the same class-aware COCO evaluator on 911 annotated test scenes. Each compares a two-stage pipeline with the full Faster R-CNN detector.

- `HSLVision_confronto.ipynb` evaluates geometric proposals followed by R6 classification and Reg-R4 refinement. It exports `hsl_pipeline_comparison.zip`.
  
- `HSLVision_confronto_RPN.ipynb` evaluates the hybrid with learned RPN proposals and the same R6 and Reg-R4 checkpoints. It exports `hsl_hybrid_comparison.zip`.

The exports report AP50, AP75, mAP over IoU 0.50–0.95 and per-class recall. The operating-metrics CSV also gives TP, FP, FN, precision and F1 for the geometric or hybrid pipeline. Together the comparisons show how much candidate selection affects detection and how much performance the complete detector retains under stricter box overlap. To reuse the trained detector from a fresh Colab session, set `TRAIN = False` and upload its checkpoint.
