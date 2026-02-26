# EEG Motor Imagery Classification using CSP and LDA

## Project Description
This project implements **EEG signal processing and classification** for motor imagery tasks using the PhysioNet EEG dataset.

The system performs preprocessing, feature extraction, and classification of brain signals related to motor imagination using **Common Spatial Patterns (CSP)** and **Linear Discriminant Analysis (LDA)**.

Additionally, the project visualizes brain activity through **ERDS (Event-Related Desynchronization/Synchronization)** maps.

## Features
- EEG data loading from PhysioNet dataset
- Signal preprocessing and filtering
- Epoch extraction
- Feature extraction using CSP
- Motor imagery classification using LDA
- Cross-validation accuracy evaluation
- ERDS time-frequency visualization

## Technologies Used
- Python
- MNE-Python
- NumPy
- Scikit-learn
- Matplotlib

## Project Structure
├── temp-spyder.py
└── README.md


## How to Run the Project

### 1. Install dependencies
```bash
pip install mne numpy scikit-learn matplotlib
 2. Run the script
python temp-spyder.py

##Methodology

EEG signals are loaded from the EEGBCI dataset.

Signals are filtered between 7–30 Hz.

Epochs are extracted during motor imagery tasks.

CSP is used for spatial feature extraction.

LDA classifier performs motor imagery classification.

ERDS maps visualize brain activity changes.

## Project Goal

The goal of this project is to demonstrate Brain-Computer Interface (BCI) concepts including:

EEG signal processing

motor imagery classification

machine learning applied to neuroscience data

time-frequency brain signal analysis

