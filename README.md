# Chennai Rain Prediction

A machine-learning application that predicts whether it will rain tomorrow in Chennai. It combines rainfall history and seasonal features with a trained Random Forest classifier, exposed through a FastAPI service and a Streamlit interface.

## Live Deployment

- **Streamlit app:** [Open the Chennai Rain Predictor](https://hrmmychennaiweatherrainapp.streamlit.app/)
- **FastAPI service:** [API root](https://my-chennai-weather-rain-app.onrender.com/)
- **Interactive API docs:** [Swagger UI](https://my-chennai-weather-rain-app.onrender.com/docs)
- **API health:** [Health check](https://my-chennai-weather-rain-app.onrender.com/health)
- **Prediction endpoint:** `POST https://my-chennai-weather-rain-app.onrender.com/predict`

## Architecture

```text
Raw rainfall CSV
      |
      v
ml/preprocess_weather_data.py
  - clean and aggregate station records by date
  - fill missing dates and engineer rainfall/calendar features
      |
      v
Processed model-ready CSV
      |
      +--> ml/train_weather_models.py
      |      - chronological train/test evaluation
      |      - compare Logistic Regression, Decision Tree, Random Forest
      |      - write weather_model_metrics.csv
      |
      +--> ml/save_model.py
             - fit the deployable Random Forest on the processed dataset
             - save the model bundle and metadata
                        |
                        v
                FastAPI (app/)
                 - validate prediction input
                 - load the model bundle
                 - return prediction and probability
                        ^
                        |
                 Streamlit UI (ui/)
                 - collect daily rainfall/history inputs
                 - derive model features and call /predict
```

The application does not fetch live weather observations. The UI collects rainfall and recent-history values from the user; its result is a model prediction based on those inputs.

## Project Structure

```text
Rain_Prediction_app/
├── app/
│   ├── main.py                 # FastAPI routes: /, /health, and /predict
│   ├── model_loader.py         # Load and cache the saved model bundle
│   ├── predict.py              # Prepare input and run model inference
│   └── schemas.py              # Pydantic request and response schemas
├── ml/
│   ├── preprocess_weather_data.py
│   ├── train_weather_models.py
│   └── save_model.py
├── ui/
│   └── streamlit_app.py        # User interface and API client
├── data/
│   ├── raw/
│   │   └── chennai_city_rain_predictor_dataset.csv
│   └── processed/
│       └── chennai_city_rain_model_ready.csv
├── models/
│   ├── weather_random_forest_model.joblib
│   └── weather_random_forest_metadata.json
├── .github/workflows/python-ci.yml
├── requirements.txt
├── weather_model_metrics.csv
└── README.md
```

## Data and Feature Engineering

`ml/preprocess_weather_data.py` reads the raw station-level CSV, validates the required columns (`District`, `Station`, `Rainfall`, and `Date`), removes invalid and duplicate records, and aggregates rainfall by date. It fills gaps in the daily calendar with zero rainfall and creates:

- Rainfall lags for 1, 2, 3, and 7 days, plus 3- and 7-day rolling averages
- Daily rain indicator, station and record counts
- Month, day of year, and sine/cosine calendar encodings
- Northeast monsoon indicator (October through December)
- `RainTomorrow`, the target indicating whether city-average rainfall is greater than zero on the following day

The processed CSV is written to `data/processed/chennai_city_rain_model_ready.csv`.

## Model Training and Evaluation

From the repository root, run these steps after installing dependencies:

```bash
python ml/preprocess_weather_data.py
python ml/train_weather_models.py
python ml/save_model.py
```

`train_weather_models.py` sorts the processed data by date and evaluates Logistic Regression, Decision Tree, and Random Forest models using an 80/20 chronological split. It prints classification reports and writes accuracy, precision, recall, F1, and ROC-AUC to `weather_model_metrics.csv`.

`save_model.py` separately fits the deployable Random Forest using the processed dataset and saves a Joblib bundle to `models/weather_random_forest_model.joblib`. The bundle includes the model, its ordered feature list, and the scikit-learn version. `models/weather_random_forest_metadata.json` records model and feature metadata. Re-run this step after regenerating the processed dataset if you want the API to use the newly trained model.

Current evaluation results in `weather_model_metrics.csv`:

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 0.794 | 0.670 | 0.855 | 0.751 | 0.888 |
| Logistic Regression | 0.793 | 0.670 | 0.846 | 0.748 | 0.891 |
| Decision Tree | 0.774 | 0.640 | 0.864 | 0.735 | 0.878 |

These are evaluation metrics from the current dataset and split, not a guarantee of prediction performance on future weather.

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/harirammeganathan-gitman/my_chennai_weather_rain_app.git
cd my_chennai_weather_rain_app
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

Linux/macOS:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

The repository includes processed data and a model artifact, so the API can be started without rerunning training. Run the three ML workflow commands above when you want to rebuild them.

## Run the Application

### Start the API

From the repository root:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

The API provides:

- `GET /` — basic service status
- `GET /health` — checks whether the model bundle can be loaded
- `POST /predict` — validates input and returns a prediction
- `GET /docs` — interactive Swagger documentation

### Start the Streamlit UI

In a second terminal with the virtual environment activated:

```bash
streamlit run ui/streamlit_app.py
```

**API endpoint note:** the Streamlit app currently sends requests to the hosted API URL defined by `API_URL` in `ui/streamlit_app.py`. Starting the local API does not automatically make the UI use it. To use your local API, change that value to `http://localhost:8000/predict` before launching Streamlit.

The UI accepts a target date, today's rainfall, rain-today status, station/record counts, and rainfall values for the previous seven days. It derives the lag, rolling-average, and calendar features expected by the backend, then displays the prediction and probability.

## API Contract

`POST /predict` expects all 17 model features. The request schema in `app/schemas.py` validates their types and configured constraints; extra fields are rejected.

Example request:

```json
{
  "RainfallCity_mm": 4.5,
  "RainToday": 1,
  "RainfallLag1_mm": 6.2,
  "RainfallLag2_mm": 3.9,
  "RainfallLag3_mm": 5.1,
  "RainfallLag7_mm": 7.8,
  "RainfallRolling3_mm": 5.1,
  "RainfallRolling7_mm": 5.5,
  "Month": 11,
  "DayOfYear": 315,
  "MonthSin": 0.866,
  "MonthCos": 0.5,
  "DaySin": 0.12,
  "DayCos": 0.99,
  "StationCount": 8,
  "RecordCount": 8,
  "IsNE_Monsoon": 1
}
```

Example `curl` call:

```bash
curl -X POST "http://localhost:8000/predict" \
  -H "Content-Type: application/json" \
  -d '{
    "RainfallCity_mm": 4.5,
    "RainToday": 1,
    "RainfallLag1_mm": 6.2,
    "RainfallLag2_mm": 3.9,
    "RainfallLag3_mm": 5.1,
    "RainfallLag7_mm": 7.8,
    "RainfallRolling3_mm": 5.1,
    "RainfallRolling7_mm": 5.5,
    "Month": 11,
    "DayOfYear": 315,
    "MonthSin": 0.866,
    "MonthCos": 0.5,
    "DaySin": 0.12,
    "DayCos": 0.99,
    "StationCount": 8,
    "RecordCount": 8,
    "IsNE_Monsoon": 1
  }'
```

The response contains `predicted_rain_tomorrow` (`1` for rain, `0` for no rain), `predicted_probability`, and `model_name`.

## Continuous Integration

The GitHub Actions workflow in `.github/workflows/python-ci.yml` runs for pushes and pull requests targeting `main` or `master`. It tests Python 3.10 and 3.11, installs `requirements.txt`, compiles the preprocessing, training, and prediction modules, and smoke-checks imports of pandas, NumPy, scikit-learn, and Joblib.

The workflow currently checks syntax and core imports; it does not run `pytest`.

## License

This project is currently shared for educational and portfolio purposes. Add a license if you plan to publish or distribute it publicly in a production-ready environment.
