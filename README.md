# CampusCue: Student Early Warning and Support Dashboard

Capstone Project 2, Postgraduate Data Science.

CampusCue ranks students by estimated dropout risk after the first semester, explains each score, and lets advisors record follow-ups. It is a static website (plain HTML, CSS and JavaScript) with no backend. Student files are read in the browser and never uploaded.

**Live demo:** https://marylireenaambrose.github.io/CampusCue/  (replace after you turn on GitHub Pages)

## Model

- Data: Kaggle "Predict Students' Dropout and Academic Success" (4,424 rows). Dropout = 1 and Graduate = 0 gives 3,630 labelled rows. Enrolled rows are used only for the demo.
- Predictors (as in the approved proposal): first-semester grade, number of subjects taken, and number of subjects passed.
- Split: stratified 80/20, `random_state=42` (2,904 train, 726 test). StandardScaler and LogisticRegression (C=1.0) are fitted on the training set only.

### Results on the 726 held-out students (threshold 0.5)

| Measure | Value |
|---|---|
| Precision (dropout) | 0.823 |
| Recall (dropout) | 0.803 |
| F1 | 0.813 |
| ROC AUC | 0.908 (extra; not in the proposal) |
| Confusion matrix | TP 228, FN 56, FP 49, TN 393 |
| Top-20 list: model | 20 of 20 actual dropouts |
| Top-20 list: fewest subjects passed | 19 of 20 actual dropouts |

Note on the baseline (not on the website): 142 of the 726 test students passed no subjects, so the baseline's top 20 is picked from a large tie. Ties are broken by original dataset row order (earliest first), which does not use the outcome. A different fixed tie-break gives a different baseline count, so the 20 versus 19 gap should be read with that in mind.

Historical data cannot show whether outreach improves retention. That needs a college pilot.

## Files

| File | Purpose |
|---|---|
| `index.html`, `dashboard.html`, `project.html` | The website (CSS and JavaScript are inside each file) |
| `images/` | Photos: hero.jpg, rank.jpg, reasons.jpg, advisor.jpg, followup.jpg, privacy.jpg (gradient fallbacks show if missing). Charts: eda_outcomes.png, eda_grade.png, eda_passed.png, eda_taken.png |
| `eda.py` | Data checks and EDA charts (saved in `images/`) |
| `train_model.py` | Trains the model and writes the files below |
| `model.joblib` | Fitted scikit-learn pipeline |
| `model.json` | Mean, std, coefficients and intercept (copied into `dashboard.html`) |
| `metrics.json` | Evaluation results |
| `demo_records.csv` | 60 anonymous Enrolled students (no Target) |

## Run the website locally

1. Install the "Live Server" extension in VS Code.
2. Open the project folder in VS Code.
3. Right-click `index.html` and choose "Open with Live Server".

## Retrain the model

1. Put `dataset.csv` in the same folder as `train_model.py` and `dashboard.html`.
2. Run `pip install pandas scikit-learn joblib`, then `python train_model.py`.
3. The script rewrites the model files and updates the model values and demo records inside `dashboard.html` (the old copy is saved as `dashboard.backup.html`).
4. The results shown on `index.html` and `project.html` are typed in by hand. Update them from `metrics.json`.

## Dashboard CSV format

Columns: `student_id, grade, subjects_taken, subjects_passed`. Grade is 0 to 20, counts are whole numbers, passed cannot exceed taken, and IDs must be unique. Invalid rows are rejected and listed. Use the "Download CSV template" button for an example.

## Limitations

- One institution's historical data; validate on local data before any pilot.
- Students with zero subjects taken are flagged because their score is not reliable.
- Scores support, and never replace, advisor judgement.
- Follow-ups are saved in each browser's localStorage, separately for each uploaded file.

## Data source and citation

- Dataset: Predict Students' Dropout and Academic Success (4,424 records, 35 columns), accessed on Kaggle: https://www.kaggle.com/datasets/thedevastator/higher-education-predictors-of-student-retention
- Original creators: Realinho, V., Machado, J., Baptista, L., & Martins, M. V. (2021). Predict Students' Dropout and Academic Success [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89
- Use: Dropout and Graduate rows train and test the model; Enrolled rows give anonymous demo examples.

## Image credits

- The photos in the `images/` folder (hero.jpg, rank.jpg, reasons.jpg, advisor.jpg, followup.jpg, privacy.jpg) were generated with AI using [name of the tool you used, e.g. Gemini] and are used for illustration only. They do not show real students or advisors.
- The charts in the same folder (eda_outcomes.png, eda_grade.png, eda_passed.png, eda_taken.png) were created by `eda.py` from the project dataset.
