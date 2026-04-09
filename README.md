# Forest Fire Forecaster

A machine learning project that predicts the burned area of forest fires in the Montesinho Natural Park (Portugal) based on meteorological and spatial data.

## Dataset

Uses the [Forest Fires dataset](https://archive.ics.uci.edu/dataset/162/forest+fires) (`datasets/forestfires.csv`) with 517 samples and 13 features:

| Feature  | Description                                  |
| -------- | -------------------------------------------- |
| X, Y     | Spatial coordinates within the park (1–9)    |
| month    | Month of the year (1–12)                     |
| day      | Day of the week (1–7)                        |
| FFMC     | Fine Fuel Moisture Code (fire weather index) |
| DMC      | Duff Moisture Code                           |
| DC       | Drought Code                                 |
| ISI      | Initial Spread Index                         |
| temp     | Temperature (°C)                             |
| RH       | Relative humidity (%)                        |
| wind     | Wind speed (km/h)                            |
| rain     | Outside rain (mm/m²)                         |
| **area** | **Target: burned area (ha)**                 |

## Project Structure

```text
.
├── datasets/
│   └── forestfires.csv     # Raw dataset
├── models/
│   └── model.pkl           # Trained Lasso regression model
├── src/
│   └── main.py             # Flask prediction API
├── Train.ipynb             # EDA and model training notebook
├── docker-compose.yaml     # Jupyter notebook server
└── pyproject.toml
```

## Model

Seven regression algorithms were evaluated using 10-fold cross-validation (MAE, MSE, R², max error):

- Linear Regression
- Lasso
- ElasticNet
- Ridge
- K-Nearest Neighbors
- Decision Tree
- SVR

**Lasso regression** was selected as the final model and serialized to `models/model.pkl`.

## Setup

This project uses [uv](https://github.com/astral-sh/uv) for dependency management.

```bash
uv sync
```

### Run the Jupyter notebook (for training/EDA)

```bash
docker compose up
```

Then open `http://localhost:8888` and navigate to `Train.ipynb`.

### Run the prediction API

```bash
uv run python src/main.py
```

## API

**POST** `/predict`

Query parameters:

| Parameter | Type  | Example |
| --------- | ----- | ------- |
| X         | int   | 7       |
| Y         | int   | 5       |
| month     | int   | 3       |
| day       | int   | 5       |
| FFMC      | float | 86.2    |
| DMC       | float | 26.2    |
| DC        | float | 94.3    |
| ISI       | float | 5.1     |
| temp      | float | 8.2     |
| RH        | float | 51.0    |
| wind      | float | 6.7     |
| rain      | float | 0.0     |

Example:

```bash
curl -X POST "http://localhost:5000/predict?X=7&Y=5&month=3&day=5&FFMC=86.2&DMC=26.2&DC=94.3&ISI=5.1&temp=8.2&RH=51&wind=6.7&rain=0.0"
```

Response:

```text
Prediction is 0.0
```
