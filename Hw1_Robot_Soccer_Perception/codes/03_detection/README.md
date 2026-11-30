# Full-scene detection and transfer to T2

These notebooks predict classes and boxes on the same 49 T2 frames (batch 054, IDs 2651–2699).

- `Hw1_T2_R6_Reg4.ipynb` implements geometric version 3, the final version after two earlier filtering experiments. Field colour, line shapes and foreground components generate candidates. R6 predicts each crop's class and Reg-R4 refines its box.
  
- `Hw1_FasterRCNN_HSLVision_to_T2.ipynb` fine-tunes a COCO-pretrained Faster R-CNN with MobileNetV3-Large FPN on annotated HSLVision scenes, evaluates detection on HSLVision and exports the final T2 predictions. Set `TRAIN = False` to use the saved detector checkpoint.
  
- `T2_RPN_R6_Reg4.ipynb` combines the frozen detector's region proposal network (RPN) with the existing R6 classifier and Reg-R4 regressor. This hybrid tests how learned proposals change detection while keeping both crop networks fixed.

Faster R-CNN supplies the submission predictions. Matched T2 previews allow qualitative comparison across methods.

