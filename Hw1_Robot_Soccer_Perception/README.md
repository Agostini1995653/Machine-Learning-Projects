# Robot Soccer Object Recognition and Localization

Antonio Agostini · Student ID 1995653

This project studies how a model trained on annotated HSLVision crops can recognize and locate objects in full robot-soccer scenes. The experiments cover seven classes: ball, goalpost, robot, penalty mark, and L-, T- and X-intersections.

## Project contents

- `code/` contains the classification, regression, detection and evaluation notebooks. Each subfolder includes a README describing its experiments.
- `predictions_T2/` contains the final Faster R-CNN annotations for T2 batch 054: 49 frames with IDs 2651–2699.
- **[▶ Click here to read the Report](https://github.com/Agostini1995653/Machine-Learning-Projects/blob/main/Hw1_Robot_Soccer_Perception/Report_Hw1_Agostini_1995653.pdf)**

## Experimental pipeline

1. **Classification.** We trained a CNN from scratch on HSLVision object crops. Seven runs varied the crop margin and training-time translation jitter. We selected R6 because it retained 98.80% macro F1 on centred crops and 97.13% at a 40% test shift, averaged across four directions.

2. **Bounding-box regression.** Given a patch and its target class, the regressor predicted the object’s box in patch coordinates. We compared R6 initialization with training from scratch and tested training duration, input resolution and learning rate. The selected regressor, Reg-R4, achieved a mean test IoU of 0.779 on 9,674 patches.

3. **Full-scene detection.** The geometric pipeline proposed regions using field colour and shape, then used R6 to classify each crop and Reg-R4 to refine its box. We also fine-tuned a COCO-pretrained Faster R-CNN on HSLVision. A third, hybrid pipeline used the detector’s frozen region proposal network with the same R6 classifier and Reg-R4 regressor to test how proposal selection affected detection.

4. **Evaluation and T2 export.** We compared all three pipelines on annotated HSLVision test scenes using AP50, AP75, mAP and per-class detection metrics. Learned proposals raised AP50 from 3.97% to 84.40% with R6 and Reg-R4. The complete Faster R-CNN achieved the highest AP50 and AP75 and supplied the final T2 predictions. We compared the three models visually on the same T2 frames. Quantitative detection scores refer to HSLVision, where verified annotations were available.
