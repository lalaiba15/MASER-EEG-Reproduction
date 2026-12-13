# MASER EEG Spatial Super-Resolution Reproduction

## Project Overview
This project presents a simplified MASER-inspired deep learning baseline for EEG spatial super-resolution. The objective is to reconstruct high-resolution EEG signals from low-resolution EEG channel inputs using PyTorch.

## Dataset
- **Dataset:** PhysioNet EEG Motor Movement/Imagery Dataset (EEGMMIDB)
- **Subjects:** First 10 subjects
- **Runs:** 4, 8, and 12
- **Sampling Frequency:** 160 Hz
- **Input Channels:** 16
- **Target Channels:** 64

The dataset is obtained through the MNE EEGBCI dataset interface. The dataset is not included in this repository.

## Preprocessing
- Band-pass filtering: 0.5–40 Hz
- Resampling to 160 Hz
- One-second overlapping windows
- Window stride: 0.5 seconds
- Train/validation/test split: 70:10:20
- Normalization using training target statistics

## Model Architecture
The simplified baseline includes:
- Channel expansion
- Convolutional input projection
- Three simplified EMamba blocks
- Channel attention and residual connections
- Convolutional output projection

**Note:** This is a simplified MASER-inspired implementation, not an exact reproduction of the original architecture.

## Experimental Configuration
- Framework: PyTorch
- Environment: Google Colab
- GPU: NVIDIA T4
- Epochs: 20
- Batch size: 16
- Learning rate: 0.001
- Optimizer: Adam

## Evaluation Results

| Metric | Reproduced Result |
|---|---:|
| nMSE | 0.149942 |
| PCC | 0.922366 |

## Repository Files
- `MASER_EEG_Reproduction.ipynb` – Complete implementation notebook
- `requirements.txt` – Required Python libraries
- `README.md` – Project documentation

## How to Run
1. Open the notebook using Google Colab.
2. Install the required libraries.
3. Run the notebook cells sequentially.
4. Allow the dataset to be downloaded through MNE.
5. Execute preprocessing, model training, and evaluation cells.
6. Review the evaluation metrics and generated figures.

## Dataset Source
PhysioNet EEG Motor Movement/Imagery Dataset:

https://physionet.org/content/eegmmidb/1.0.0/

## Research Paper
Zhang, Y., Yu, Y., Li, H., Wu, A., Zeng, L.-L., & Hu, D. (2024). MASER: Enhancing EEG Spatial Resolution With State Space Modeling. *IEEE Transactions on Neural Systems and Rehabilitation Engineering, 32*, 3858–3868.

**DOI:** https://doi.org/10.1109/TNSRE.2024.3481886

## Limitations
This experiment uses only the first 10 subjects and a simplified model architecture. Its results are therefore not directly equivalent to the original paper's experimental results.
## Assignment 03: Lightweight MASER Improvement

### Overview
This assignment implements and evaluates a lightweight MASER-inspired EEG reconstruction model. The objective is to reduce computational complexity while maintaining reconstruction performance.

### Proposed Improvement
The baseline architecture was modified by:
- Reducing feature channels from 32 to 16.
- Reducing EMamba blocks from 3 to 2.

### Experimental Results

| Metric | Baseline | Improved |
|---|---:|---:|
| Trainable Parameters | 6,713 | 2,297 |
| nMSE | 0.149942 | 0.143726 |
| PCC | 0.922366 | 0.925567 |
| Inference Time (ms/window) | 0.523 | 0.1512 |

The improved model achieved a 65.78% reduction in trainable parameters and approximately 71.09% lower inference time.

### Results and Visualizations
The `results/` folder contains:
- `training_loss.png`
- `model_comparison.png`
- `inference_comparison.png`

### Environment
- Google Colab
- NVIDIA T4 GPU
- Python
- PyTorch
- MNE
- NumPy
- Scikit-learn
- Matplotlib

### Dataset
PhysioNet EEG Motor Movement/Imagery Dataset.

### Reproducibility
Open `DL_Assignment_03_Improved_Model.ipynb` in Google Colab and execute the notebook cells in order. Dataset downloading and preprocessing are performed in the notebook.
