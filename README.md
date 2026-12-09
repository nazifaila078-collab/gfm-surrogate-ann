# Neural Surrogate for the Transient Frequency Response of a Grid-Forming Converter

Course project for **CPT_S 570 Machine Learning** (Fall 2026)
Authors: Shahid Nawaz Khan, Nazifa Islam Ila

This repository contains the code for our paper *"Learning the Transient Frequency Response of Grid-Forming Converters: A Neural Surrogate for Power-Synchronization Loop Tuning."*

## What the code does

A grid-forming (GFM) converter has a power-synchronization loop (PSL) with four tuning parameters: **Dp, Ks, J, tau**. When the grid frequency ω_g drops (e.g. 50 Hz → 46 Hz at t = 1 s), the converter frequency ω_psl has to follow it, and how it does so depends on those parameters.

We train a neural network (ANN) that **replaces the Simulink simulation**:

```
INPUT (5 numbers)                         OUTPUT (175 numbers)
Dp, Ks, J, tau, step size Δω_g  ──► ANN ──► ω_psl at 175 time points (0.95 s to 1.30 s, every 2 ms)
```

Network: `5 → 128 → 256 → 256 → 175` (ReLU), trained with Adam and early stopping.

## Repository contents

| File | Description |
|---|---|
| `GFM_Surrogate_ANN.ipynb` | **Main notebook.** Loads the data, builds and trains the ANN, evaluates it, plots ω_psl vs ω_g (Simulink vs ANN), and runs the tuning search. Every step has an explanation above it. |
| `requirements.txt` | Python libraries needed |
| `README.md` | This file |

## Dataset

- 40 CSV files, one per grid-frequency step: 50 Hz → 46.0, 46.1, …, 49.9 Hz at t = 1 s
- Each file contains 100 simulations (the same 100 combinations of Dp, Ks, J, tau in every file), so 4,000 runs in total
- Each run covers 0.95 s to 1.30 s at a 0.1 ms time step
- Columns: `SimulationID, Time, Dp, Ks, J, tau, wpsl, wg` (frequencies in per unit, 1 pu = 50 Hz)

**Download:** DATASET_LINK_HERE

The CSV files are not stored in this repository because of their size.

## How to run

### 1. Install Python
Python 3.9 or newer. The easiest option is [Anaconda](https://www.anaconda.com/download), which includes Jupyter.

### 2. Get the code
```bash
git clone REPOSITORY_LINK_HERE
cd REPOSITORY_FOLDER_NAME
```
Or click the green **Code** button on GitHub → **Download ZIP**, and unzip it.

### 3. Install the libraries
```bash
pip install -r requirements.txt
```

### 4. Add the data
Download the dataset and put the 40 CSV files in a folder called `CPFSL_ML_Dataset_Resampled_Corrected`, next to the notebook:

```
REPOSITORY_FOLDER_NAME/
├── GFM_Surrogate_ANN.ipynb
├── requirements.txt
├── README.md
└── CPFSL_ML_Dataset_Resampled_Corrected/
    ├── frequency_46_0Hz.csv
    ├── frequency_46_1Hz.csv
    ├── ...
    └── frequency_49_9Hz.csv
```

If you use a different folder name, change `DATA_FOLDER` in Section 1 of the notebook.

### 5. Run the notebook
```bash
jupyter notebook GFM_Surrogate_ANN.ipynb
```
Then choose **Kernel → Restart & Run All** (or **Run → Run All Cells** in JupyterLab / VS Code).

Training runs on a normal CPU; no GPU is needed. The random seed is fixed (42), so results are reproducible on the same machine and library versions.

## Notebook sections

| Section | What happens |
|---|---|
| 0–1 | Imports and settings |
| 2 | Look at one CSV file and plot one run |
| 3 | Load all 40 files; average every 20 rows (2 ms) → 175 output points per run |
| 4 | Split: **Test A** = 15 parameter combinations held out of all files (unseen tuning); **Test B** = 6 frequency files held out (46.5, 47.0, 47.5, 48.0, 48.5, 49.0 Hz; unseen disturbance); the rest shuffled 85% train / 15% validation |
| 5 | Scaling: log of the parameters, then standardization (fitted on training data only) |
| 6 | Build the ANN |
| 7 | Train with early stopping; plot the loss curves |
| 8 | Evaluate: R², RMSE, MAE, NRMSE, within-tolerance accuracy, mean-square deviation (MSD) |
| 9 | Plot ω_psl vs time with ω_g: Simulink vs ANN for unseen runs |
| 10 | Use the ANN to screen 20,000 tunings for the lowest predicted fluctuation |
| 11 | Save the trained model |

Test runs are removed **before** shuffling and are never used for training, early stopping or fitting the scalers.

## Main results

| Metric | Test A (unseen tuning) | Test B (unseen disturbance) |
|---|---|---|
| R² | 0.889 | 0.955 |
| RMSE | 0.0087 pu (0.44 Hz) | 0.0061 pu (0.30 Hz) |
| MAE | 0.0033 pu (0.17 Hz) | 0.0019 pu (0.09 Hz) |
| NRMSE | 3.35% | 1.17% |
| MSD error (median) | 9.3% | 3.3% |

The tuning found in Section 10 is a model prediction; it should be verified in Simulink.
