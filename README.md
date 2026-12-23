# Delivery Logistics Optimizer (Evo Routes)

A Streamlit app that finds a short delivery route through a set of stops with a genetic algorithm, then draws it on a street map.

## Features

- Upload a CSV of stops, or use the built-in demo data around Seattle
- Route ordering with a genetic algorithm (`genetic_algorithm.py`)
- Street distances and paths with A* over OpenStreetMap data (`pathfinding.py`)
- Travel time models trained on Uber trip data (`ml_models.py`)
- Interactive Folium map, distance comparison, and a SHAP feature importance chart

## Run it

```bash
pip install -r requirements.txt
export APP_ACCESS_CODE=choose-a-code     # PowerShell: $env:APP_ACCESS_CODE="choose-a-code"
streamlit run app.py
```

The app asks for this code before it opens.

An internet connection is needed, because the street network is downloaded from OpenStreetMap for the area around your stops.

## CSV format

| Column | Notes |
|---|---|
| `LATITUDE`, `LONGITUDE` | Stop location. Random Seattle coordinates are used if these are missing. |
| `CUSTOMERID` | Optional. Generated if missing. |
| `MILES`, `START_DATE`, `END_DATE` | Optional. Used for the SHAP chart, which needs at least 10 usable rows. |

`isb_sample.csv` is a small sample for Islamabad.

## Known limits

- The predicted duration shown in the app is the route distance times a fixed factor for each model, not a live model prediction.
- The "Evolution Generations" slider is not connected yet. The app always runs 50 generations.
