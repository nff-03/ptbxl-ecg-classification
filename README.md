
# PTB-XL ECG Classification Using a Multi-Layer Perceptron

## Overview

This project explores the use of a Multi-Layer Perceptron (MLP) neural network for multi-label classification of electrocardiogram (ECG) recordings using the PTB-XL dataset.

The objective is to investigate how different feature representations affect classification performance across five diagnostic superclasses: Normal ECG (NORM), Myocardial Infarction (MI), ST/T Change (STTC), Conduction Disturbance (CD), and Hypertrophy (HYP).

## Methodology

Three feature configurations are investigated:

1. **Basic Features:** Statistical features extracted independently from each of the 12 ECG leads, including mean, standard deviation, minimum, maximum, and root mean square (RMS), resulting in 60 features.
2. **Engineered Features:** Basic statistical features combined with eight heart rate and RR interval features extracted from Lead II.
3. **Extended Features:** Engineered features supplemented with patient metadata, specifically age and sex.

### Model Architecture

A Multi-Layer Perceptron (MLP) is implemented using PyTorch. The network consists of two fully connected hidden layers with ReLU activation and dropout, followed by an output layer producing predictions for the five diagnostic labels.

### Training and Optimization

- Missing feature values are handled using median imputation.
- Features are standardized using StandardScaler.
- Binary cross-entropy with logits and class-specific positive weights are used to address label imbalance.
- Optuna is used for hyperparameter optimization.
- Early stopping is applied based on validation loss.
- Individual classification thresholds are selected using validation data.

### Dataset Splitting

The official PTB-XL stratified folds are used:

- Training: Folds 1–8
- Validation: Fold 9
- Testing: Fold 10

Patient separation between the three splits is verified to prevent patient overlap.

## Evaluation

The three feature configurations are compared using:

- Macro F1-score
- Macro Precision
- Macro Recall
- Macro AUROC
- Macro PR-AUC

Additional evaluation includes per-label classification reports, AUROC and PR-AUC scores, and confusion matrices.

## Technologies

- Python
- PyTorch
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Optuna
- WFDB
- Matplotlib

## Dataset

The project uses the [PTB-XL ECG Dataset](https://physionet.org/content/ptb-xl/1.0.3/), available through PhysioNet.

The dataset is not included in this repository. Users must obtain it separately and follow its applicable data-use and licensing requirements.

## Disclaimer

This project is intended for machine learning research and educational purposes. It is not intended for clinical diagnosis or medical decision-making.
