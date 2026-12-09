# Fetal Health Classification

Fetal Health Classification is a machine learning project that assesses the health of a fetus during pregnancy by analysing Cardiotocography (CTG) data from electronic fetal monitoring. The goal is to give medical practitioners a fast and reliable assessment of fetal health, so they can make informed decisions and act in time when something is wrong.

The model is trained on CTG records that capture the fetal heart rate, accelerations, decelerations, fetal movement and uterine contractions. By learning the patterns that separate healthy cases from abnormal ones, the model can flag possible signs of fetal distress early, which helps reduce risks and improve outcomes for both mothers and their unborn children.

Traditional assessment of CTG recordings faces several challenges:
- Reading CTG traces manually is time-consuming and depends heavily on the clinician's experience.
- Interpretation can vary from one clinician to another.
- Subtle warning signs of fetal distress can be missed.

This project aims to support, not replace, medical professionals with a data-driven tool for monitoring fetal health throughout pregnancy.

## Dataset

- **Source:** [Fetal Health Classification – Kaggle](https://www.kaggle.com/datasets/andrewmvd/fetal-health-classification)
- **Records:** 2,126 CTG recordings with 21 features
- **Original labels:** Normal, Suspect, Pathological
- **Target used:** Normal (0) vs At Risk (1), where At Risk combines the Suspect and Pathological classes

## Approach

1. **Data exploration:** checked for missing values and visualised the class distribution and feature spreads.
2. **Target creation:** converted the three health classes into a binary Normal / At Risk label.
3. **Train/test split:** 70/30 stratified split to keep the class balance the same in both sets.
4. **Model training:** trained a Decision Tree classifier (Gini criterion).
5. **Evaluation:** accuracy, precision, recall, F1-score, specificity, Type I/II error rates and a confusion matrix.
6. **Feature importance:** identified which CTG features matter most for the prediction.

## Results

| Metric | Score |
|---|---|
| Accuracy | 98% |
| Precision (At Risk) | 0.89 |
| Recall (At Risk) | 0.91 |
| F1-score (At Risk) | 0.90 |

Recall was given priority because missing an at-risk case (a false negative) is far more costly than a false alarm.

## Tech Stack

- **Language:** Python
- **Libraries:** pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## How to Run

1. Download `fetal_health.csv` from Kaggle and place it in the same folder as the script.
2. Install the dependencies:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Run the script:
   ```
   python fetal_health_classification.py
   ```

## Future Enhancements

- Compare more models, such as Random Forest, LightGBM and SVM, and tune them with GridSearchCV.
- Handle class imbalance with SMOTE.
- Add explainable AI (e.g. SHAP) so clinicians can see why a prediction was made.
- Build a simple web interface (e.g. Streamlit) for entering CTG values and getting a prediction.
