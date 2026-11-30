# Classification and robustness to shifted boxes

`Hw1_MachineLearning_jitter_optimized.ipynb` trains a seven-class CNN from scratch on 96×96 HSLVision object crops. Runs R1–R4 test how much context the crop needs. Runs R3 and R5–R7 compare translation jitter at a fixed margin.

| Run | Margin per side | Training crops shifted | Maximum shift per axis |
|---|---:|---:|---:|
| R1 | +0.20 | 0% | — |
| R2 | +0.40 | 0% | — |
| R3 | +0.60 | 0% | — |
| R4 | −0.20 | 0% | — |
| R5 | +0.60 | 50% | ±20% |
| R6 | +0.60 | 50% | ±40% |
| R7 | +0.60 | 100% | ±40% |

Each run evaluates centred boxes and shifts of 10–40% in four directions. R6 reached 98.80% macro F1 on centred boxes and 97.13% at 40% shift, averaged across directions. Its checkpoint supplies the classifier for detection and the initial convolutional weights for regression.


