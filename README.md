# ECG Abnormality Detection Using Deep Learning

A comprehensive toolbox for detecting cardiac arrhythmias from single‑lead ECG recordings.  This repository bundles together data‑handling utilities, signal‑processing scripts, several machine‑learning models, and a real‑time GUI prototype.

---

## 🚀 Features

- **Signal preprocessing** – Baseline removal, band‑pass filtering and wavelet decomposition (`Feature Extraction/`).
- **Feature extraction** – RR‑interval and spectral features (`RRfeatures.m`, `spectfeatures.m`).
- **Machine‑learning models** –
  - Bi‑LSTM (`Models/bilstm_model.m`)
  - GRU (`Models/gru_model.m`)
  - LSTM (`Models/lstm_model.m`)
  - Naïve‑Bayes classifier (`Models/nbclassifier.m`)
- **Training script** – `train.m` orchestrates model training and evaluation.
- **Real‑time visualization** – Interactive GUI built with MATLAB (`Real-time GUI/RealTimeGUI.fig` & `.m`).
- **Example notebook** – Full pipeline demonstration (`Copy_of_ECG_Abnormality_Detection.ipynb`).
- **Pre‑processing utilities** – Data saving and segmentation helpers (`Pre-processing/`).

---

## 📂 Directory Structure

```
ECG-Abnormality-Detection-Using-Deep-Learning/
│   README.md                # <‑‑ This file
│   Copy_of_ECG_Abnormality_Detection.ipynb   # Demo notebook
│   train.m                  # Training driver script
│
├─ Feature Extraction/
│   │   RRfeatures.m        # RR‑interval feature extraction
│   │   spectfeatures.m     # Spectral features
│   │   waveletdecomposition.m  # Wavelet based preprocessing
│
├─ Models/
│   │   bilstm_model.m      # Bi‑LSTM implementation
│   │   gru_model.m         # GRU implementation
│   │   lstm_model.m        # LSTM implementation
│   │   nbclassifier.m      # Naïve‑Bayes classifier
│
├─ Pre-processing/
│   │   Datasave.m          # Helper to store processed data
│   │   segSampl.m          # Signal segmentation utility
│
└─ Real-time GUI/
    │   RealTimeGUI.fig    # GUI layout file
    │   RealTimeGUI.m      # GUI logic (MATLAB)
```

---

## 🛠️ Installation & Requirements

1. **MATLAB** (R2021b or later) – required to run all `.m` files.
2. **Python 3.11** – optional for the Jupyter notebook; dependencies are listed in `requirements.txt` (if you decide to use the Python version of the pipeline).
3. Clone the repository:

```bash
git clone https://github.com/24A31A0593/ECG-Abnormality-Detection-Using-Deep-Learning.git
cd ECG-Abnormality-Detection-Using-Deep-Learning
```

---

## 📈 How to Run

### MATLAB workflow
```matlab
% Add project folders to MATLAB path
addpath(genpath(pwd))

% 1. Pre‑process raw ECG data (use Datasave.m / segSampl.m)
% 2. Extract features (RRfeatures.m, spectfeatures.m, waveletdecomposition.m)
% 3. Train a model (e.g., bilstm_model.m) using train.m
% 4. Evaluate performance – results are saved in the workspace.
```

### Real‑time GUI
Open the GUI with:
```matlab
open('Real-time GUI/RealTimeGUI.fig')
```
The interface allows you to load a waveform and visualise the model’s prediction in real time.

### Jupyter notebook
```bash
pip install -r requirements.txt
jupyter notebook Copy_of_ECG_Abnormality_Detection.ipynb
```
The notebook walks through the full pipeline using Python equivalents.

---

## 📊 Evaluation & Results
The repository contains scripts to compute standard classification metrics (accuracy, sensitivity, specificity) for each model.  After running `train.m`, the workspace will contain variables such as `confusionMatrix`, `precision`, `recall`, etc.

---

## 🤝 Contributing
Feel free to fork the repo, add new models or improve the GUI.  Pull requests are welcome.

---

## 📜 License
This project is released under the MIT License.
