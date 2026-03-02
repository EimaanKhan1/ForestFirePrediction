# Forest Fire Prediction

A machine learning project for predicting forest fire size category (`small` or `large`) using environmental and weather-related features.

## Author
- **Eimaan Khan**
- **UET Mardan**
- **BS Computer Science (Specialization in AI)**

## Project Overview
This project uses a deep learning approach (LSTM) to classify forest fire size categories from tabular data. The workflow includes data preprocessing, label encoding, train/test split, model training, evaluation, and basic result visualization.

## Dataset Used
- **File:** `forestfires.csv`
- **Samples:** 517
- **Target Column:** `size_category`
- **Classes:** `small`, `large`

Preprocessing steps:
- One-hot encoding for categorical columns: `month`, `day`
- Label encoding for target class
- Feature/target split and reshaping data for LSTM input

## Model Used
- **Model:** LSTM (Keras Sequential)
- **Architecture:**
  - LSTM layer (`units=50`)
  - Dense output layer (`sigmoid`)
- **Loss:** Binary Crossentropy
- **Optimizer:** Adam
- **Training:** 50 epochs, batch size 32, validation split 0.2
- **Train/Test Split:** 80/20

## Results
From the saved notebook output:
- **Test Loss:** `0.1231`
- **Test Accuracy:** `96.15%`

The notebook also includes plots for:
- Training vs validation loss
- Training vs validation accuracy
- Predicted probabilities vs true labels

## Tech Stack
- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib
- Jupyter Notebook

## Repository Content
- `ForestFirePredication.ipynb` — main notebook containing complete workflow
- `forestfires.csv` — dataset used by the notebook

## How to Run
1. Install required Python packages:
   - `pandas`, `numpy`, `scikit-learn`, `tensorflow`, `matplotlib`, `jupyter`
2. Place `forestfires.csv` in the project directory.
3. Open and run `ForestFirePredication.ipynb` from top to bottom.

---
If you use this project for academic/reference work, please credit the author.