# Maternal Health Risk Prediction API

A small machine-learning application that serves a **Random Forest classifier** for three maternal-health risk categories through a FastAPI API and a static browser interface.

The application accepts six health indicators, validates their ranges and blood-pressure ordering, and returns a predicted category with class probability scores.

> **Medical-use disclaimer:** This is an educational machine-learning demonstration, not a clinically validated medical device. Predictions are not diagnoses and must not guide treatment, medication, or emergency-care decisions. Maternal health assessment requires qualified healthcare professionals and appropriate clinical protocols.

## Features

- Random Forest model loading and inference through a dedicated predictor module.
- FastAPI endpoint with Pydantic request validation.
- Validation for plausible input ranges and systolic/diastolic pressure ordering.
- Three output categories: low risk, mid risk, and high risk.
- Class probability scores returned with the prediction.
- Browser interface served by the FastAPI application.
- Interactive API documentation through Swagger UI and ReDoc.
- Separate training, data-loading, model-loading, and prediction modules.

## Input variables

The API expects the following fields. Units are important; values entered in a different unit system will produce invalid or misleading results.

| Field | Meaning | Expected unit / example |
|---|---|---|
| `Age` | Patient age | Years; `28` |
| `SystolicBP` | Systolic blood pressure | mmHg; `120` |
| `DiastolicBP` | Diastolic blood pressure | mmHg; `80` |
| `BS` | Blood glucose concentration | mmol/L; `5.5` |
| `BodyTemp` | Body temperature | Fahrenheit; `98.6` |
| `HeartRate` | Resting heart rate | Beats per minute; `72` |

The target labels are `low risk`, `mid risk`, and `high risk`. The categories reflect the training dataset's labels and should not be equated with a clinical risk score.

## Technology stack

| Layer | Technology |
|---|---|
| Language | Python |
| API | FastAPI, Uvicorn |
| Model | Scikit-learn Random Forest |
| Data processing | Pandas, NumPy |
| Validation | Pydantic |
| Model persistence | Pickle |
| Frontend | HTML, CSS, JavaScript served by FastAPI |


## Project structure

```text
maternal_disease_risk/
├── backend/
│   ├── load_model.py
│   ├── main.py
│   ├── predictor.py
│   └── schemas.py
├── data/
│   ├── download_data.py
│   └── maternal_risk.csv
├── frontend/
├── models/
│   ├── metrics.json
│   └── model.pkl
├── training/
│   ├── load_data.py
│   └── train.py
├── tests/
├── requirements.txt
└── README.md
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/didar-ali-deed/maternal_disease_risk.git
cd maternal_disease_risk
```

### 2. Create a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Obtain the dataset and train the model (optional)

The raw CSV is not committed. The repository includes a data download helper and a training workflow. The downloader requires internet access and writes the fetched UCI dataset to `data/maternal_risk.csv`:

```bash
python data/download_data.py
python -m training.train
```

Training writes the model and evaluation metrics under `models/`. The downloader dependency `ucimlrepo` is included in `requirements.txt`. If a compatible trained model is already included, training is not required to start the API. Only load model files from trusted sources: Python pickle files can execute code when deserialized.

## Run the application

Start the API from the repository root:

```bash
uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

Open:

- Browser application: [http://127.0.0.1:8000/app](http://127.0.0.1:8000/app)
- API root: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
- Swagger UI: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- ReDoc: [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)
- Health check: [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health)

## API example

Send a JSON request to `POST /predict`:

```bash
curl -X POST "http://127.0.0.1:8000/predict" \
  -H "Content-Type: application/json" \
  -d '{
    "Age": 28,
    "SystolicBP": 120,
    "DiastolicBP": 80,
    "BS": 5.5,
    "BodyTemp": 98.6,
    "HeartRate": 72
  }'
```

The response schema contains:

```json
{
  "risk_level": "high risk",
  "probabilities": {
    "high risk": 0.85,
    "low risk": 0.03,
    "mid risk": 0.12
  }
}
```

The values above illustrate the response shape only; they are not a prediction for the sample input.

## Model evaluation

Training metrics are written to `models/metrics.json`. Review the actual file and training code for the current run's results. Accuracy alone is insufficient for assessing a clinical screening model; class-specific recall, precision, confusion matrix, calibration, subgroup performance, and external validation would be needed for a meaningful evaluation.

## Responsible use and limitations

- The training dataset may not represent the clinical populations, care settings, or measurement protocols where the application is used.
- The model learns associations in its training data; it does not establish causality or provide an individualized medical assessment.
- The probability scores are model outputs and should not be assumed to be calibrated clinical probabilities.
- No external clinical validation or regulatory certification is claimed.
- Do not submit identifiable patient information to an untrusted deployment.
- Do not use this software to make or delay clinical decisions.

## Author

**Didar Ali** · [GitHub](https://github.com/didar-ali-deed) · [Portfolio](https://didar-ali.vercel.app) · [LinkedIn](https://www.linkedin.com/in/didar-ali-deed/)

## License

See the repository's `LICENSE` file for the applicable terms.
