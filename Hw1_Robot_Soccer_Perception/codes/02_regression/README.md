# Class-conditioned bounding-box regression

`Hw1_HSLVision_bbox_regression.ipynb` takes an off-centre HSLVision patch and its target class and predicts the box in patch coordinates. It compares a class-mean baseline, a regressor trained from scratch and the same regressor initialized with classifier R6. Checkpoints are selected by validation mean IoU and evaluated on 9,674 fixed test patches.

| Regression run | Input | Epoch budget | Learning rate | Models trained |
|---|---|---:|---:|---|
| 1 | 96×96 | 20 | 0.0003 | R6 initialization and scratch |
| 2 | 96×96 | 35 | 0.0003 | Both |
| 3 | 128×128 | 35 | 0.0003 | Both |
| 4 | 96×96 | 35 | 0.0005 | R6 initialization only |

The supplied notebook defaults to run 1. The experiments test training duration, resolution and learning rate. Run 4 reached 0.779 mean test IoU and supplied the checkpoint called **Reg-R4** in the detection notebooks.

