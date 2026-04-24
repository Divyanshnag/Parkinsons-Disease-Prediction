# Parkinson's Disease Prediction

A machine learning project that predicts the presence of Parkinson's disease using biomedical voice measurements.

## Problem Statement
Parkinson's disease affects millions worldwide and is difficult to diagnose early. This model uses voice signal features — which are affected by the disease — to assist in early detection.

## Dataset
**Oxford Parkinson's Disease Detection Dataset** — 195 voice recordings from 31 people, 23 with Parkinson's. Features include fundamental frequency, jitter, shimmer, and HNR measurements.

## Approach
- Data exploration and correlation analysis
- Feature scaling using StandardScaler
- SVM / Random Forest classification
- Model evaluation using accuracy, confusion matrix

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

## How to Run
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook parkinsons_disease_prediction.ipynb
```

## Results
Achieves high classification accuracy, showing promise as a non-invasive screening tool for Parkinson's detection.

## Author
**Divyansh Nag** | [GitHub](https://github.com/Divyanshnag) | dnag9936@gmail.com
