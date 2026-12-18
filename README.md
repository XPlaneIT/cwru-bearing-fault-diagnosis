# Motor Bearing Fault Diagnosis (CWRU Vibration Dataset)

End-to-end predictive maintenance pipeline classifying **10 bearing health states** (Normal, Ball, Inner Race, and Outer Race defects across 0.007", 0.014", and 0.021" diameters) from 48 kHz accelerometer signals under 1 HP motor load. [View a short video explaining it here](https://youtube.com/shorts/fRxktA7MRGk?si=pFtbxaiKvEWoDeS0)

## Key Engineering Highlights
* **Multi-Format Signal Alignment & Leakage Prevention:** Verified exact sample-level alignment between pre-computed tabular features (`2,300` windows × `2,048` samples) and raw MATLAB recordings (`DE_time`). Enforced **contiguous time-block splitting** (`GroupKFold`) so adjacent windows from the same continuous run never leak across train and test splits.
* **Physics-Informed FFT Feature Engineering:** Resolved amplitude overlap among `Ball_014`, `Ball_021`, and `OR_014` defects by extracting 7 frequency-domain features (`peak_freq`, `spec_centroid`, `spec_spread`, and 4 spectral energy bands), boosting holdout accuracy from **96.30% to 99.35%** (cutting test errors from 17 to 3).

## 5-Fold Contiguous Blocked CV Results

| Model | Time-Only (9 Feats) | Time + FFT (16 Feats) | Macro F1 (Time + FFT) |
| :--- | :---: | :---: | :---: |
| **Extra Trees** | 96.13% ± 0.79% | **99.09% ± 0.52%** | **0.9908** |
| **RBF-SVM (Scaled)** | 95.70% ± 1.36% | 98.87% ± 0.59% | 0.9887 |
| **HistGradientBoosting** | 95.83% ± 0.86% | 98.74% ± 0.79% | 0.9873 |
| **Random Forest** | 95.96% ± 0.47% | 98.70% ± 0.53% | 0.9869 |

## Dataset & Future Work
* **Data Source:** [CWRU Bearing Dataset on Kaggle](https://www.kaggle.com/datasets/brjapon/cwru-bearing-datasets) (48 kHz, 1 HP load).
* **Next Step:** Benchmark a 2D-CNN on the `32 × 32` reshaped segments (`CWRU_48k_load_1_CNN_data.npz`) using the same contiguous blocked validation split.
