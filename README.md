Medical Screening with Logistic Regression

A binary classification project that predicts whether a condition is present (malignant tumor) from clinical measurements, built to mirror how screening models are used in industry: catch as many true cases as possible while keeping false alarms tolerable.

Problem

Screening decisions are asymmetric:

False negative = an untreated patient (dangerous)
False positive = an extra test (cheap)

So accuracy alone is the wrong goal. This project optimizes recall at a fixed specificity and checks that predicted probabilities are calibrated, and it uses a model whose reasoning a doctor can inspect.

Dataset

Breast Cancer Wisconsin (Diagnostic), loaded directly from scikit-learn.

569 patients, 30 numeric features (radius, texture, smoothness, concavity, and so on)
Target flipped so that 1 = condition present (malignant), 0 = healthy
Approach
Stratified 80/20 train/test split
Scikit-learn Pipeline: median imputation, standard scaling, logistic regression (class_weight="balanced")
Imputer and scaler are fitted on training data only, which prevents data leakage
Evaluation with ROC-AUC, recall at 90% specificity, confusion matrix, and calibration curve
Threshold tuning, because 0.5 is rarely right for screening
Interpretation through odds ratios (exp(coefficient))
Why Logistic Regression?
Outputs a probability (a risk score), not just a label
Coefficients convert to odds ratios that clinicians can verify
Tends to give well-calibrated probabilities
Fast, simple, and a strong baseline on small tabular data
Results

Replace the values below with the numbers from your own run.

Metric	Value
ROC-AUC (test set)	0.xxx
5-fold CV ROC-AUC (mean ± std)	0.xxx ± 0.xxx
Recall @ 90% specificity	0.xxx
False negatives at threshold 0.5	x
Chosen threshold / recall / false positives	0.x / 0.xxx / x

Add your calibration plot and ROC curve here, for example ![Calibration curve](images/calibration.png).

Key Takeaways
The model ranks patients well, but ranking is not enough: the threshold decides how many cases are missed.
Lowering the threshold below 0.5 trades more false positives for fewer missed patients, which suits screening.
Odds ratios show which measurements push risk up or down. Correlated features (radius, perimeter, area) make individual odds ratios less stable.
Limitations
Breast Cancer Wisconsin is an easy dataset, so very high AUC is expected and does not prove real-world performance.
Small test set (114 rows), so single-split metrics are noisy.
No external validation on data from a different hospital or population.
Educational project, not a medical device.
Future Work
Try the Pima Indians Diabetes dataset, which has real missing values and a harder problem
Compare against Random Forest and XGBoost
Add cross-validated threshold selection and confidence intervals
Deploy as a small web app for risk prediction
How to Run
bash
git clone https://github.com/<your-username>/medical-screening-logistic-regression.git
cd medical-screening-logistic-regression
pip install -r requirements.txt
jupyter notebook medical_screening.ipynb
Tech Stack

Python, scikit-learn, pandas, NumPy, Matplotlib, Jupyter

Author

Malathi M, final-year B.E. CSE, Anna University Regional Campus, Tirunelveli GitHub: @malathidurai06