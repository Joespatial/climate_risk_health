# \# Climate Risk and Health Prediction

# 

# \*\*Task:\*\* predict whether a death is climate-sensitive (`is\_climate\_sensitive`, 1 or 0) for mortality records from villages around Iganga, Uganda, using age, gender, zone, location, date, temperature and rainfall.

# 

# \*\*Group members:\*\* \[Obhakhan Ise Usifo, Ayomide,Eguakhide Daniella]

# 

# \## Repo layout

# \- `notebooks/` - the analysis notebook (`02\_features.ipynb`)

# \- `submissions/` - predictions file (`final\_logreg.csv`)

# \- `Climate Risk and Health Prediction/` - project description and data dictionaries

# \- `data/` - put the CSV files here (not stored on GitHub)

# 

# \## Getting the data

# The data files are not on GitHub. Download `Train (1).csv` and `Test.csv` from the shared Drive folder "Climate Risk and Health Prediction" and place them in `data/`.

# 

# \## How to run

# 1\. `pip install -r requirements.txt`

# 2\. Run `python -m notebook` from the repo folder.

# 3\. Open `notebooks/02\_features.ipynb` and choose Kernel > Restart \& Run All.

# 

# \## Approach

# \- Features: year and month (month as a cycle), temperature range, log rainfall, age (log, spline, age bands, under-5, infant, elderly flags), age combined with temperature and rainfall.

# \- Model: regularised logistic regression (scaling, splines for age and year, one-hot categories), 5-fold stratified cross-validation, probabilities clipped to 0.05-0.95.

# 

# \## Results (cross-validation on the training data)

# | | Log loss | AUC |

# |---|---|---|

# | Predict the average for everyone | 0.647 | - |

# | Logistic regression (final) | 0.496 | 0.811 |

# 

# \## Findings

# \- Young children are far more likely to be climate-sensitive deaths (about 84% for under-5s, against about 50% for adults).

# \- The climate-sensitive share falls over the years.

# \- Temperature and rainfall add little on their own.

