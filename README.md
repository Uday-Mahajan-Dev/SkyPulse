# SkyPulse

An airline data warehouse and passenger satisfaction mining platform. SkyPulse models airline operations as a star schema, exposes classic OLAP operations over it through a REST API, and serves a trained ensemble classifier that predicts passenger satisfaction for single passengers or whole batches.

**Live application:** [skypulse-tawny-eight.vercel.app](https://skypulse-tawny-eight.vercel.app)

## Highlights

* Star schema warehouse with one fact table and seven dimensions, denormalised into an in memory data cube at startup
* Full set of OLAP operations exposed as endpoints: roll up, drill down, slice, dice and pivot
* Voting ensemble of LightGBM, XGBoost, CatBoost and Logistic Regression for satisfaction prediction
* Single and batch (CSV upload) inference through the same serialised scikit learn pipeline
* Interactive React dashboard with a star schema visualiser, data dictionary, distribution studio, OLAP studio and model performance view

## Architecture

| Layer | Technology |
|:---|:---|
| Backend | Python, FastAPI, pandas, NumPy, scikit learn, joblib |
| Frontend | React 19, Vite, Tailwind CSS, Recharts |
| Model | Voting ensemble (LightGBM, XGBoost, CatBoost, Logistic Regression) |
| Deployment | Vercel |

### Warehouse schema

| Table | Role |
|:---|:---|
| `Fact_Satisfaction` | Central fact table, 10,000 passenger journeys |
| `Dim_Passenger` | Passenger demographics and loyalty |
| `Dim_Flight_Profile` | Class, travel type and service ratings |
| `Dim_Date` | Calendar hierarchy |
| `Dim_Route` | Origin, destination and distance |
| `Dim_Aircraft` | Aircraft type and configuration |
| `Dim_Weather` | Weather conditions at departure |
| `Dim_Crew` | Crew assignment attributes |

## Model performance

Evaluated on a held out test set of 2,000 journeys.

| Metric | Value |
|:---|:---|
| Accuracy | 94.8% |
| ROC AUC | 0.9811 |
| Precision | 94.0% |
| Recall | 90.0% |
| F1 score | 92.0% |

## API

| Method | Path | Description |
|:---|:---|:---|
| GET | `/api/health` | Service status, record count and model availability |
| GET | `/api/dw/schema` | Warehouse schema and table metadata |
| GET | `/api/olap/rollup` | Aggregate measures up a dimension hierarchy |
| GET | `/api/olap/drilldown` | Break measures down to a finer grain |
| GET | `/api/olap/slice` | Fix one dimension to a single value |
| GET | `/api/olap/dice` | Filter on several dimensions at once |
| GET | `/api/olap/pivot` | Rotate the cube across two dimensions |
| GET | `/api/dw/correlations` | Feature correlation matrix |
| POST | `/api/predict/single` | Predict satisfaction for one passenger |
| POST | `/api/predict/batch` | Predict satisfaction for an uploaded CSV |

## Running locally

Backend:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Interactive API documentation is served at `http://localhost:8000/docs`.

Frontend:

```bash
npm install --prefix frontend
npm run dev
```

## Repository layout

```
backend/     FastAPI service, warehouse CSVs and the trained pipeline
frontend/    React dashboard
vercel.json  Deployment configuration
```

## Team

Built by a team of three. Uday Mahajan built the backend, the data warehouse layer and the machine learning pipeline; the frontend dashboard was built by the other team members.
