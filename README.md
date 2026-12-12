# Climate Risk and Health Prediction

**Task:** predict whether a death is climate-sensitive (`is_climate_sensitive`, 1 or 0) for mortality records from villages around Iganga, Uganda, using age, gender, zone, location, date, temperature and rainfall.

**Group members:** Joseph Obhakhan, Ayomide, Eguakhide Daniella, Osujoye Ebunoluwa, Racheal Okogie.

## Repo layout

- `notebooks/` - the analysis notebook (features, model, validation, submission)
- `submissions/` - predictions file (`final_logreg.csv`)
- `Climate Risk and Health Prediction/` - project description and data dictionaries
- `data/` - put the CSV files here (not stored on GitHub)
- `requirements.txt` - Python packages needed

## Getting the data

The data files are not stored on GitHub. Download `Train (1).csv` and `Test.csv` from the shared Drive folder "Climate Risk and Health Prediction" and place them in the `data/` folder.

## How to run

1. Install the packages: `pip install -r requirements.txt`
2. Start Jupyter from the repo folder: `python -m notebook`
3. Open the notebook in `notebooks/` and choose Kernel > Restart & Run All.

The notebook writes the predictions to `submissions/final_logreg.csv`.

## Approach

- **Features:** year and month (month as a cycle), temperature range, log rainfall, age (log, spline, age bands, under-5, infant and elderly flags), and age combined with temperature and rainfall.
- **Model:** regularised logistic regression with scaling, splines for age and year, and one-hot encoded categories.
- **Validation:** 5-fold stratified cross-validation, with the regularisation strength chosen by log loss.
- **Predictions:** probabilities clipped to the range 0.05 to 0.95.

## Results (cross-validation on the training data)

| Model | Log loss | AUC |
|---|---|---|
| Predict the average for everyone | 0.647 | - |
| Logistic regression (final) | about 0.496 | about 0.811 |

## Findings

- Young children are far more likely to be climate-sensitive deaths (about 84% for under-5s, against about 50% for adults).
- The climate-sensitive share falls over the years.
- Temperature and rainfall add little on their own.

## Limitations and next steps

- The data dictionary lists extra climate features (rainfall and temperature windows, vegetation index, elevation, slope) that were not available as data, so they are not used.
- A gradient boosting model scored better in our tests (log loss about 0.479), so it is a natural next step if the project allows other models.
