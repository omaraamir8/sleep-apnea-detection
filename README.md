# Early-Onset Sleep Apnea Detection

A dual-model deep learning framework for obstructive sleep apnea detection and severity prediction 
using ECG-derived clinical time-series data. Trained on the St. Vincent's/PhysioNet Sleep Apnea 
Database (N=25 patients, 3,453 annotated respiratory events).

---

## Models

**LSTM Classifier**
Sliding-window LSTM trained to forecast apnea onset 60 seconds before occurrence. Class imbalance 
addressed via loss function weighting and threshold optimization rather than synthetic oversampling (SMOTE), 
preserving real-world class distribution. Recall was intentionally prioritized over precision to minimize 
missed clinical events.

**Bidirectional LSTM Severity Model**
Regression model predicting full-night AHI severity from the first two hours of data alone, 
without requiring a complete overnight recording.

---

## Results

| Model | Metric | Result |
|---|---|---|
| LSTM Classifier | Accuracy | 87% |
| LSTM Classifier | Recall | 71% |
| BiLSTM Severity | AHI Classification Accuracy | 100% |

---

## Tech Stack

- Python
- TensorFlow / Keras
- NumPy, Pandas, Scikit-learn
- PhysioNet / St. Vincent's Sleep Apnea Dataset
- Jupyter Notebook

---

## Setup & Usage

1. Download the St. Vincent's/PhysioNet Sleep Apnea dataset (open access)
2. Install dependencies:
```bash
   pip install tensorflow scikit-learn pandas numpy wfdb
```
3. Run notebooks in sequence:
   - Data preprocessing and signal reconstruction
   - LSTM classifier training and evaluation
   - BiLSTM severity model training and evaluation

Dataset not included in this repository.

---

## Future Work

- Expand training beyond the 25-patient PhysioNet cohort
- Build a real-time inference pipeline for clinical monitoring integration
- Incorporate multi-modal inputs (SpO2, airflow) alongside ECG

---

## Author

Omar Aamir
MS in Advanced Data Analytics (Applied AI) — University of North Texas
