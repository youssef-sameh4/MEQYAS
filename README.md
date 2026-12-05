# MEQYAS — Industrial Energy Analytics & Predictive Intelligence Platform

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.143.3-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Flutter](https://img.shields.io/badge/Flutter-Dart%203.11%2B-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![XGBoost](https://img.shields.io/badge/XGBoost-3.4.1-EB5424)](https://xgboost.readthedocs.io/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.9.1-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Entity Framework Core](https://img.shields.io/badge/EF%20Core-8.0.8-512BD4)](https://learn.microsoft.com/en-us/ef/core/)

**MEQYAS** is an end-to-end industrial energy analytics platform built to monitor facility energy consumption, detect machine operational anomalies, forecast power factor risks, simulate financial savings, and deliver actionable insights across backend, AI, and mobile clients.

The repository is organized as a multi-module monorepo combining an **ASP.NET Core 8 Clean Architecture Backend**, a **FastAPI Machine Learning & Telemetry Intelligence Service**, a **Flutter Cross-Platform Mobile Application**, and **UI/UX Design Documentation**.

---

## Table of Contents

- [Platform Overview](#platform-overview)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [Module Breakdown](#module-breakdown)
  - [1. Backend API (`Backend/`)](#1-backend-api-backend)
  - [2. AI & Predictive Analytics (`AI/`)](#2-ai--predictive-analytics-ai)
  - [3. Mobile Application (`Flutter/`)](#3-mobile-application-flutter)
  - [4. UI/UX Design (`UI-UX/`)](#4-uiux-design-ui-ux)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Running the Backend (.NET 8)](#running-the-backend-net-8)
  - [Running the AI Service (FastAPI)](#running-the-ai-service-fastapi)
  - [Running the Flutter App](#running-the-flutter-app)
- [API Endpoints Summary](#api-endpoints-summary)
  - [Backend REST API (`MEQYAS.API`)](#backend-rest-api-meqyasapi)
  - [AI Inference API (`AI/main.py`)](#ai-inference-api-aimainpy)
- [Testing & Verification](#testing--verification)
- [Deployment Notes](#deployment-notes)

---

## Platform Overview

Industrial facilities face recurring energy waste from machine idling, unplanned faults, and utility penalties caused by low power factor ($PF < 0.90$). **MEQYAS** bridges raw telemetry and measurable business decisions through:

- **Facility & Meter Management**: Hierarchical management of factories, energy meters, time-series readings, and energy tariffs.
- **Machine Telemetry Anomaly Detection**: Unsupervised Isolation Forest model detecting abnormal operating states, active alarms, and power surges from machine telemetry.
- **Predictive Power Factor Risk Forecasting**: Supervised XGBoost pipeline forecasting the probability of Power Factor dropping below `0.90` within a **3-hour lookahead window** from 3-phase electrical monitor readings.
- **AI Orchestration, Alerts & Recommendations**: Backend analysis pipelines (`AnalysisController`, `PowerFactorController`) that run AI inference, persist `AnalysisRun` / `AnalysisResult` records, raise `EnergyAlert`s, track `Recommendation`s, and calculate `SavingsSimulation`s.
- **Mobile Visualization & Decision Support**: Flutter application displaying analytics charts, power factor monitoring, anomaly alerts, financial impact, recommendations, and savings simulations.

---

## System Architecture

```mermaid
flowchart LR
    subgraph Clients
        MOB["Flutter Mobile App<br/>(Flutter/)"]
        SCADA["SCADA / Industrial Meters<br/>& CSV/Excel Exports"]
    end

    subgraph Backend["Backend — ASP.NET Core 8 (Clean Architecture)"]
        API["MEQYAS.API<br/>9 Controllers & Swagger"]
        APP["MEQYAS.Application<br/>MediatR CQRS, AutoMapper,<br/>FluentValidation"]
        DOM["MEQYAS.Domain<br/>Entities & Enums"]
        INF["MEQYAS.Infrastructure<br/>EF Core 8, UnitOfWork,<br/>AI HttpClients"]
        DB[("SQL Server<br/>AppDbContext")]

        API --> APP
        APP --> DOM
        INF --> APP
        INF --> DOM
        INF --> DB
    end

    subgraph AI["AI Service — FastAPI (Python)"]
        FA["Unified FastAPI App<br/>(main.py / app.py)"]
        M1["Model 1: Isolation Forest<br/>(IsolationForest_Model.joblib)"]
        M2["Model 2: XGBoost PF Risk<br/>(final_model.pkl)"]

        FA --> M1
        FA --> M2
    end

    MOB -->|"REST / JSON"| API
    SCADA -->|"Telemetry & Batch Files"| FA
    INF -->|"HttpClient (AISettings / PowerFactorAISettings)"| FA
```

---

## Repository Structure

```text
MEQYAS/
├── AI/                                 # FastAPI ML service, notebooks, datasets & models
│   ├── data/
│   │   ├── processed/power_factor.csv  # Cleaned & feature-engineered power dataset
│   │   └── raw/                        # Raw machine logs & 79 daily 3-phase .xlsx files
│   ├── model/                          # Serialized ML pipelines & preprocessors
│   │   ├── IsolationForest_Model.joblib
│   │   ├── final_model.pkl
│   │   └── preprocessor.pkl
│   ├── notebook/                       # EDA & model training notebooks
│   │   ├── meqyas.ipynb
│   │   └── power_notebook.ipynb
│   ├── app.py                          # Vercel serverless entrypoint
│   ├── main.py                         # Unified FastAPI application
│   ├── predict.py                      # Offline CLI batch prediction tool
│   ├── test_api.py                     # Automated API integration test suite
│   ├── requirements.txt                # Pinned Python dependencies
│   ├── vercel.json                     # Vercel deployment configuration
│   └── README.md                       # Detailed AI module documentation
│
├── Backend/                            # .NET 8 Clean Architecture solution (MEQYAS.sln)
│   ├── MEQYAS.Domain/                  # Core entities & domain enums (incl. Analysis entities)
│   ├── MEQYAS.Application/             # CQRS handlers, DTOs, validators & AI interfaces
│   ├── MEQYAS.Infrastructure/          # EF Core DbContext, migrations, UnitOfWork & AI services
│   ├── MEQYAS.API/                     # Web API controllers, Swagger & startup config
│   ├── MEQYAS.sln                      # Visual Studio solution file
│   └── README.md                       # Backend module overview
│
├── Flutter/                            # Cross-platform Flutter mobile application
│   ├── lib/
│   │   ├── Api/                        # Backend API client & models (PowerFactorApi)
│   │   ├── Widgets/                    # Reusable UI cards, charts, headers & navigation
│   │   ├── feature/pages/              # App screens (Dashboard, Anomalies, Power Factor, Simulator, etc.)
│   │   └── main.dart                   # Application entrypoint
│   ├── assets/                         # App visual assets
│   ├── android/ ios/ web/ windows/ linux/ macos/
│   ├── pubspec.yaml                    # Flutter package configuration
│   └── README.md                       # Mobile module overview
│
├── UI-UX/                              # UI/UX design & handoff module
│   └── README.md
│
├── .gitignore
└── README.md                           # Project root documentation
```

---

## Module Breakdown

### 1. Backend API (`Backend/`)

Built with **ASP.NET Core 8** following **Clean Architecture** and **CQRS** (`MediatR`):

- **Domain (`MEQYAS.Domain`)**:
  - **Entities**: `Factory`, `EnergyMeter`, `EnergyReading`, `EnergyTariff`, `EnergyAlert`, `Recommendation`, `SavingsSimulation`, `AnalysisRun`, `AnalysisResult`.
  - **Enums**: `AlertSeverity`, `AlertStatus`, `AlertType`, `AnalysisDataSource`, `AnalysisStatus`, `AnalysisType`, `MeterType`, `ReadingType`, `RecommendationStatus`.
- **Application (`MEQYAS.Application`)**:
  - Feature-sliced CQRS commands and queries for `Factories`, `EnergyMeters`, `EnergyReadings`, `EnergyTariffs`, `EnergyAlerts`, `Recommendations`, `SavingsSimulations`, `Analysis`, and `PowerFactor`.
  - Request validation via **FluentValidation**, object mapping via **AutoMapper**, and standardized response wrappers (`Response<T>`, `ResponseHandler`).
- **Infrastructure (`MEQYAS.Infrastructure`)**:
  - **Entity Framework Core 8** with **SQL Server** (`AppDbContext`), migrations, `GenericRepository<T>`, and `UnitOfWork`.
  - HTTP integration clients (`AIEnergyAnalysisService`, `PowerFactorAnalysisService`) and dataset services (`DemoDatasetService`, `PowerFactorDatasetService`) backed by `IMemoryCache`.
- **API (`MEQYAS.API`)**:
  - 9 RESTful controllers with Swagger/OpenAPI documentation.

For more details, see [Backend/README.md](./Backend/README.md).

---

### 2. AI & Predictive Analytics (`AI/`)

A unified **FastAPI** service serving two production machine learning pipelines loaded once at startup via FastAPI's `lifespan` handler:

1. **Model 1 — Machine Telemetry Anomaly Detector (`IsolationForest_Model.joblib`)**:
   - **Algorithm**: Scikit-Learn `Pipeline` (`ColumnTransformer` + `IsolationForest`).
   - **Inputs**: `asset`, `status`, `product`, `items`, `power_avg`, `alarm`.
   - **Output**: Continuous calibrated anomaly score ($0\%–100\%$, default threshold `50.0%`) with human-readable anomaly explanations.
2. **Model 2 — Predictive Power Factor Risk Forecaster (`final_model.pkl`)**:
   - **Algorithm**: 3-stage `TimeSeriesSplit`-tuned **XGBoost** classifier with a 20-feature preprocessing pipeline (`preprocessor.pkl`).
   - **Target**: Forecasts whether facility Power Factor will drop below `0.90` for 3 consecutive readings within the next **3 hours** (tuned $F_{1.5}$ threshold: `0.28`).
   - **Smart Preprocessing**: Supports direct hardware abbreviations (`P_T`, `Q_T`, `FP_T`, `Frec`), automatic `+1` meter offset decoding, automatic `hour` and `Q_P_ratio` derivation, and chronological rolling/lag feature computation for `.csv`/`.xlsx` uploads.

For full payload examples, model metrics, and CLI usage, see [AI/README.md](./AI/README.md).

---

### 3. Mobile Application (`Flutter/`)

Cross-platform **Flutter** client (`meqyas`, Dart SDK `^3.11.5`) located in `Flutter/`:

- **Screens (`Flutter/lib/feature/pages/`)**: Login, Home dashboard, Factory onboarding & management (`Your_factories`, `add_yourfactory`), Energy configuration & production info, Analytics & Reports, AI Energy Insights & Analysis Results, Power Factor monitoring (`PowerFactor.dart`), Anomalies & Alerts (`AlertsPage`, `anomalies_screen`, `Anomaly Details`), Financial Impact, Savings Simulator (`simulator.dart`), Recommendations & Details, and Settings.
- **API Integration & Visualization**: Connects to the Backend API (`PowerFactorService` via `http`) and renders interactive charts with `fl_chart` and file selection with `file_picker`.

See [Flutter/README.md](./Flutter/README.md) and [Flutter/pubspec.yaml](./Flutter/pubspec.yaml).

---

### 4. UI/UX Design (`UI-UX/`)

Contains design documentation and handoff standards covering user research, user flows, wireframes, high-fidelity UI designs, design system tokens, and Flutter handoff specifications.

See [UI-UX/README.md](./UI-UX/README.md).

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | .NET 8.0, ASP.NET Core Web API, Entity Framework Core 8.0.8, SQL Server, MediatR 14.2.0, AutoMapper 16.2.0, FluentValidation 12.2.0, Swashbuckle (Swagger) 6.6.2 |
| **AI / ML** | Python 3.10+, FastAPI 0.143.3, Uvicorn 0.54.0, Pydantic 2.14.1, Scikit-Learn 1.9.1, XGBoost 3.4.1, Pandas 3.0.6, NumPy 2.5.4, SciPy 1.18.1, Joblib 1.6.0 |
| **Mobile** | Flutter (Dart SDK ^3.11.5), `http`, `fl_chart`, `file_picker`, `cupertino_icons` |
| **Deployment** | Vercel Serverless (`AI/app.py`, `AI/vercel.json`) |

---

## Getting Started

### Prerequisites

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [SQL Server](https://www.microsoft.com/en-us/sql-server) (or remote/local SQL Server instance)
- [Python 3.10+](https://www.python.org/downloads/)
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (with Dart `^3.11.5`)

---

### Running the Backend (.NET 8)

1. Navigate to the `Backend` directory:
   ```bash
   cd Backend
   ```

2. Configure `ConnectionStrings:DefaultConnection`, `AISettings:BaseUrl`, and `PowerFactorAISettings:BaseUrl` in `Backend/MEQYAS.API/appsettings.Development.json` or via .NET User Secrets:
   ```bash
   dotnet user-secrets --project MEQYAS.API set "ConnectionStrings:DefaultConnection" "YOUR_SQL_SERVER_CONNECTION_STRING"
   ```

3. Apply Entity Framework Core database migrations:
   ```bash
   dotnet ef database update --project MEQYAS.Infrastructure --startup-project MEQYAS.API
   ```

4. Restore dependencies and run the API:
   ```bash
   dotnet restore MEQYAS.sln
   dotnet run --project MEQYAS.API
   ```

5. Open Swagger UI:
   - HTTP: `http://localhost:5155/swagger`
   - HTTPS: `https://localhost:7026/swagger`

---

### Running the AI Service (FastAPI)

1. Navigate to the `AI` directory:
   ```bash
   cd AI
   ```

2. Create and activate a virtual environment:
   ```powershell
   # Windows PowerShell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```
   ```bash
   # Linux / macOS
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies and start the FastAPI server:
   ```bash
   pip install -r requirements.txt
   uvicorn main:app --host 0.0.0.0 --port 8000 --reload
   ```
   *(Or run `python main.py` directly.)*

4. Access interactive API documentation:
   - **Swagger UI**: `http://localhost:8000/docs`
   - **ReDoc**: `http://localhost:8000/redoc`

---

### Running the Flutter App

1. Navigate to the `Flutter` directory:
   ```bash
   cd Flutter
   ```

2. Fetch packages and run on a connected device or emulator:
   ```bash
   flutter pub get
   flutter run
   ```

---

## API Endpoints Summary

### Backend REST API (`MEQYAS.API`)

| Resource | Base Route | Supported Operations |
|---|---|---|
| **Analysis** | `/api/Analysis` | `POST /demo` (runs AI anomaly analysis demo pipeline) |
| **Power Factor** | `/api/PowerFactor` | `POST /run-analysis` (runs AI Power Factor risk analysis pipeline) |
| **Factories** | `/api/Factories` | `GET` all, `GET /{id}`, `POST` create, `PUT /{id}` update, `PATCH /{id}/deactivate` |
| **Energy Meters** | `/api/EnergyMeters` | `GET` all, `GET /{id}`, `GET /factory/{factoryId}`, `POST` create, `PUT /{id}` update, `PATCH /{id}/deactivate` |
| **Energy Readings** | `/api/EnergyReadings` | `GET /GetAll`, `GET /GetById/{id}`, `GET /GetByMeterId/{energyMeterId}`, `GET /GetByDateRange/{energyMeterId}`, `POST /Create` |
| **Energy Tariffs** | `/api/EnergyTariffs` | `GET /GetAll`, `GET /GetById/{id}`, `GET /GetByFactoryId/{factoryId}`, `POST /Create`, `PUT /Update/{id}` |
| **Energy Alerts** | `/api/EnergyAlerts` | `GET` all, `GET /{id}`, `GET /factory/{factoryId}`, `GET /ai-anomalies`, `POST` create, `PUT /{id}` update, `DELETE /{id}` |
| **Recommendations** | `/api/Recommendations` | `GET` all, `GET /{id}`, `GET /factory/{factoryId}`, `POST` create, `PUT` update, `DELETE /{id}` |
| **Savings Simulations** | `/api/SavingsSimulations` | `GET` all, `GET /{id}`, `GET /factory/{factoryId}`, `POST` create, `PUT /{id}` update, `DELETE /{id}` |

### AI Inference API (`AI/main.py`)

| Category | Endpoint | Method | Purpose |
|---|---|---|---|
| **System** | `/` | `GET` | Service metadata, loaded models, and route catalog |
| **System** | `/health` | `GET` | Dual-model readiness and diagnostic health probe |
| **Model 1 (Machine)** | `/machine/predict` *(alias `/predict`)* | `POST` | Single machine telemetry anomaly score |
| **Model 1 (Machine)** | `/machine/predict/batch` *(alias `/predict/batch`)* | `POST` | Batch machine telemetry anomaly scoring |
| **Model 1 (Machine)** | `/machine/predict/csv` *(alias `/predict/csv`)* | `POST` | CSV file upload for machine anomaly detection |
| **Model 2 (Power)** | `/power/predict` | `POST` | Single 3-phase reading 3-hour Low PF risk forecast |
| **Model 2 (Power)** | `/power/predict/batch` | `POST` | Batch 3-phase readings Low PF risk forecast |
| **Model 2 (Power)** | `/power/predict/csv` | `POST` | `.csv` or `.xlsx` power monitor file upload forecast |

---

## Testing & Verification

### AI Integration Tests & CLI
From the `AI/` directory with the virtual environment activated:
```bash
# Run the automated FastAPI integration test suite
python test_api.py

# Run offline batch predictions via CLI
python predict.py --input data/raw/company_A_labelled_subset.csv --top 20 --threshold 50.0
```

### Backend Build Check
From the `Backend/` directory:
```bash
dotnet build MEQYAS.sln
```

### Flutter Tests
From the `Flutter/` directory:
```bash
flutter test
```

---

## Deployment Notes

- **AI Service (Vercel Serverless)**: Configured via [AI/vercel.json](./AI/vercel.json) and [AI/app.py](./AI/app.py), excluding raw datasets, notebooks, tests, and markdown files via `.vercelignore` and `excludeFiles` to keep the serverless bundle compact while retaining `AI/model/` artifacts.
- **Environment Configuration**: Local `.env` files, `appsettings.Development.json`, and `secrets.json` are excluded from version control in [.gitignore](./.gitignore). Never commit database passwords or private API secrets to source control.
