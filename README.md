# 🧠 Mental Health Signal

Predicts a student's **mental health score (1–10)** from their social media habits, sleep, study time and stress level, using a **Random Forest** model served by a **FastAPI** backend with an interactive web frontend.

> ⚠️ This is an educational data-science project, not a diagnostic tool.

**Live API:** https://mental-health-signal-3yjf.onrender.com

## Features

- Web form (HTML/CSS/JS) that sends student details to the API and shows the predicted score
- FastAPI `/predict` endpoint with strict **Pydantic validation** (age ranges, allowed platforms, hours between 0 and 24, ...)
- Clear error messages when the API rejects a field
- A full scikit-learn **pipeline** (preprocessing + model) saved as one file, so the API sends raw input straight to it

## Dataset

*Student Social Media and Mental Health Impact*: **5,000 students** with age, gender, country, academic level, most-used platform, purpose of use, daily usage hours, daily phone unlocks, study hours, physical activity, sleep hours, stress level and a mental health score.

## Modelling

- EDA on how stress, daily usage and sleep relate to the score
- Separate preprocessing pipelines for skewed numeric, plain numeric, ordinal (stress level) and nominal features; less common countries are grouped into "Other"
- Models compared on the test set:

| Model | Test R² | MAE | RMSE |
|---|---|---|---|
| Linear Regression | 0.740 | 0.536 | 0.676 |
| **Random Forest (default)** | **0.878** | **0.347** | **0.464** |
| Random Forest (tuned with RandomizedSearchCV) | 0.865 | 0.369 | n/a |

The default Random Forest scored best and is the one saved as `Mental_Health_Model.pkl`.

## API

`POST /predict`

```json
{
  "age": 21,
  "gender": "Male",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Entertainment",
  "avg_daily_usage_hours": 4.5,
  "daily_unlocks": 120,
  "study_hours": 3.0,
  "physical_activity_hours": 1.0,
  "sleep_hours_per_night": 6.5,
  "stress_level": "Medium"
}
```

Example response:

```json
{ "predicted_mental_health_score": 6.78 }
```

Interactive API docs are available at `/docs` when the server is running.

## Tech Stack

Python · FastAPI · Pydantic · scikit-learn · pandas · joblib · HTML / CSS / JavaScript

## Project Structure

```
├── main.py                    # FastAPI app (also serves the frontend)
├── index.html, style.css, script.js   # Frontend
├── mental_health.ipynb        # EDA, preprocessing, model comparison
├── Mental_Health_Model.pkl    # Trained pipeline
├── Student Social Media And Mental Health Impact.csv
└── requirements.txt
```

## Run It Locally

```bash
git clone https://github.com/Ishitbarman/Mental_Health_Signal.git
cd Mental_Health_Signal
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Open http://localhost:8000. To point the frontend at your local server instead of the hosted one, change `API_BASE` at the top of `script.js` to `http://localhost:8000`.
