# ML Batch Serving Pipeline for Weather Forecasting

## Overview

This project implements a **modern, production-grade end-to-end Machine Learning Batch Serving Pipeline** for temperature forecasting using open-source tools and cloud-native platforms. The pipeline automates data ingestion, training, versioning, inference, monitoring, and deployment while ensuring scalability, reproducibility, and maintainability.

The system fetches weather data from a public API, stores it in a cloud database, trains forecasting models, generates predictions, monitors performance, and exposes results through an interactive dashboard.

---

## Objectives

The primary objectives of this project are:

* Automate data ingestion, model training, and batch inference
* Ensure reproducibility and version control for datasets and models
* Enable scalable and reliable ML pipeline execution
* Track model performance and detect degradation
* Provide real-time visibility through a web-based dashboard
* Demonstrate production-grade MLOps architecture using modern tools

---

## Key Features

* Automated batch data ingestion from weather APIs
* End-to-end ML pipeline orchestration
* Model versioning and experiment tracking using DVC
* Batch inference pipeline for daily forecasts
* Data storage using MotherDuck serverless database
* Model monitoring using EvidentlyAI
* Interactive Streamlit dashboard for visualization
* CI/CD automation using GitHub Actions
* Fully reproducible and production-ready architecture

---

## Tech Stack

### Core Technologies

* Python 3.10+
* SQL
* Git and GitHub Actions
* Bash scripting

### Data & Storage

* MotherDuck (Serverless DuckDB)
* Open-Meteo Weather API

### ML Pipeline & Orchestration

* DVC (Data and Model Versioning)
* Prefect (Workflow orchestration)
* Ploomber (Pipeline management)

### Monitoring & Observability

* EvidentlyAI (Model performance monitoring)

### Frontend & Deployment

* Streamlit (Interactive dashboard)
* Ploomber Cloud (Application deployment)

---

## Architecture Overview

Pipeline stages include:

### 1. Data Ingestion

* Fetch hourly weather data from Open-Meteo API
* Store raw data in MotherDuck database
* Scheduled using GitHub Actions

### 2. Data Processing

* Clean and transform hourly data
* Aggregate daily temperature data
* Store processed datasets for training and inference

### 3. Model Training Pipeline

* Automated training using version-controlled datasets
* Track model versions and experiments using DVC
* Store trained model artifacts

### 4. Batch Inference Pipeline

* Generate daily temperature forecasts
* Store predictions in database
* Support scalable batch prediction workflow

### 5. Monitoring and Observability

Track:

* Model performance metrics
* Forecast accuracy
* Prediction drift
* Data quality issues

Monitoring metrics include:

* RMSE
* Mean Error
* Mean Absolute Error
* Mean Absolute Percentage Error
* Drift detection metrics

### 6. Application Dashboard

* Streamlit-based web interface
* Visualize forecasts and performance metrics
* Provide interactive analytics

---

## Database Schema

MotherDuck database schema:

```sql
CREATE TABLE hourly_weather_data(
  location_id INTEGER,
  reading_timestamp TIMESTAMP,
  temperature FLOAT,
  tz VARCHAR
);

CREATE TABLE daily_weather_data(
  location_id INTEGER,
  reading_date TIMESTAMP,
  temperature FLOAT
);

CREATE TABLE daily_forecasted_weather(
  location_id INTEGER,
  reading_date TIMESTAMP,
  forecasted_temperature FLOAT,
  inference_date TIMESTAMP
);

CREATE TABLE performance_monitoring(
  location_id INTEGER,
  monitoring_date TIMESTAMP,
  RMSE FLOAT,
  mean_error FLOAT,
  mean_abs_error FLOAT,
  mean_abs_perc_error FLOAT
);
```

---

## Project Structure

```
project-root/

app/
 ├── api_data/
 │    └── data ingestion pipeline

 ├── train/
 │    └── model training pipeline

 ├── inference/
 │    └── batch inference pipeline

 ├── monitoring/
 │    └── performance monitoring

forecasting_dashboard_app/
 └── streamlit dashboard

.github/
 └── workflows/
      └── CI/CD automation

dvc.yaml
pyproject.toml
requirements.txt
```

---

## Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/ml-batch-serving-pipeline.git
cd ml-batch-serving-pipeline
```

### 2. Install Dependencies

Using Poetry:

```bash
poetry install
```

Or using pip:

```bash
pip install -r requirements.txt
```

---

### 3. Configure Environment Variables

Add secrets to GitHub or environment:

```
MOTHERDUCK_TOKEN
PLOOMBER_API_KEY
WEATHER_API_URL
```

---

### 4. Run Training Pipeline

```bash
dvc repro
```

---

### 5. Run Inference Pipeline

```bash
python app/inference/run_inference.py
```

---

### 6. Launch Dashboard

```bash
streamlit run forecasting_dashboard_app/app.py
```

---

## CI/CD Automation

GitHub Actions automatically handles:

* Data ingestion scheduling
* Pipeline execution
* Model retraining
* Deployment workflows

---

## Production Capabilities Demonstrated

This project demonstrates real-world production ML capabilities:

* End-to-end ML pipeline automation
* Data versioning and reproducibility
* Model lifecycle management
* Batch inference at scale
* Monitoring and observability
* CI/CD integration
* Cloud deployment readiness

---

## Use Cases

This architecture can be adapted for:

* Weather forecasting
* Sales forecasting
* Demand prediction
* Healthcare prediction pipelines
* Financial forecasting systems
* IoT predictive analytics
* Energy consumption forecasting

---

## Skills Demonstrated

* MLOps Engineering
* Data Engineering
* Machine Learning Engineering
* Pipeline orchestration
* CI/CD automation
* Cloud-native ML deployment
* Monitoring and observability