# Sayartii — Proactive Vehicle Maintenance & OBD-II AI Diagnostics

An end-to-end automotive telemetry, diagnostics, and predictive maintenance platform combining a **Flutter** OBD-II mobile application (Bluetooth & Wi-Fi), an **ASP.NET Core (.NET 9)** backend API, and a **Python Flask** 3-stage machine learning & **OpenAI (`gpt-4o-mini`)** diagnostics microservice orchestrated with **Docker**.

---

## System Architecture

```text
[Vehicle OBD-II Adapter (Bluetooth Serial / Wi-Fi)]
                         │
                         ▼
[Flutter Mobile App (BLoC/Cubit, Bilingual AR/EN)]
  ├── Live Engine Telemetry & Trouble Code (DTC) Scan
  ├── Proactive Fault & Remaining-Time Forecasting
  └── Nearby Mechanics Finder (Overpass API)
                         │
          ┌──────────────┴──────────────┐
          ▼                             ▼
[ASP.NET Core 9 Web API]      [Flask ML & AI Microservice]
  ├── Identity + JWT Auth       ├── Stage 1: Binary Fault Classifier (RandomForest)
  ├── Telemetry & DTC History   ├── Stage 2: Multi-Class DTC Classifier (RandomForest)
  └── Notifications (EF Core)   ├── Stage 3: Time-to-Fault Regressor (ExtraTrees)
                                └── Bilingual DTC Explanations (OpenAI gpt-4o-mini)
```

---

## Machine Learning Pipeline (`Sayartii-Server/flask_backend/`)

Trained on **60,439 OBD-II telemetry records** (`dataset.csv`: 48,514 normal rows, 11,925 fault rows across **13 distinct DTC trouble codes**) using **9 real-time engine features**:
`engine_power`, `engine_coolant_temp`, `engine_load`, `engine_rpm`, `air_intake_temp`, `speed`, `short_term_fuel_trim`, `throttle_pos`, `timing_advance`.

| Stage | Model | Target / Output |
| :--- | :--- | :--- |
| **1. Fault Detection** | `RandomForestClassifier` (`n_estimators=100`) | Binary status (`0` = Normal, `1` = Problem Detected) |
| **2. Fault Identification** | `RandomForestClassifier` (trained on fault rows) | Specific OBD-II Diagnostic Trouble Code (`13` DTC classes) |
| **3. Remaining Time** | `ExtraTreesRegressor` (trained on fault rows) | Estimated safe operating hours (`0.5–168.0` hrs) |
| **4. LLM Diagnostics** | OpenAI `gpt-4o-mini` (JSON mode, LRU cache `128`) | Structured bilingual (**Arabic & English**) diagnostic reports with offline fallback for 8 common DTCs |

---

## API Reference

### ASP.NET Core Backend (`Sayartii-Server/backend/`)
| Method & Endpoint | Auth | Description |
| :--- | :--- | :--- |
| `POST /api/Account/register` | Public | Register a new driver & vehicle profile |
| `POST /api/Account/login` | Public | Issue JWT access token with user & vehicle metadata |
| `GET /api/Account/profile` | JWT | Retrieve authenticated user profile |
| `POST /api/CarData/CarData` | JWT | Store OBD-II telemetry snapshot & DTC record |
| `POST /api/Notifications/Notifications` | JWT | Persist user maintenance alert |

### Flask AI Microservice (`Sayartii-Server/flask_backend/`)
| Method & Endpoint | Description |
| :--- | :--- |
| `GET /health` | Liveness check and loaded-model verification (`200` / `207`) |
| `POST /predict` | Runs the 3-stage ML pipeline on the 9 OBD-II features and attaches an OpenAI bilingual DTC report if a fault is predicted |
| `GET /dtc_code/<dtc_code>` | Returns a structured Arabic/English diagnostic report for any OBD-II DTC code |

---

## Tech Stack

- **Mobile:** Flutter (`>=3.35.0`), Dart (`^3.9.2`), BLoC / Cubit, Bluetooth Serial (OBD-II), Wi-Fi Socket, Overpass API, ARB Localization (AR/EN)
- **Backend API:** C#, ASP.NET Core (`net9.0`), Entity Framework Core `9.0.2`, ASP.NET Identity, JWT Bearer Auth, SQLite (runtime) / PostgreSQL (Docker Compose)
- **AI & ML Service:** Python `3.11`, Flask `3.0.3`, scikit-learn `1.4.2`, Pandas, NumPy, OpenAI API (`gpt-4o-mini`)
- **DevOps:** Docker, Docker Compose

---

## Project Structure

```text
sayartii-predictive-maintenance/
├── lib/                                # Flutter OBD-II mobile application
│   ├── cubit/                          # Language & app-level state
│   ├── l10n/                           # Arabic & English localization
│   ├── models/                         # CarData, DTC, Prediction, History & User models
│   ├── services/                       # Bluetooth OBD-II, Wi-Fi socket, Overpass & REST clients
│   ├── views/                          # Live data, trouble scan, predictions & mechanics map
│   └── widgets/                        # Reusable UI components
├── packages/flutter_bluetooth_serial/  # Local Bluetooth Serial plugin
├── Sayartii-Server/
│   ├── docker-compose.yml              # Multi-container orchestration
│   ├── .env.example                    # Environment configuration template
│   ├── backend/                        # ASP.NET Core 9 Web API (Controllers, Data, Models)
│   └── flask_backend/                  # Flask 3-stage ML pipeline & OpenAI diagnostic service
└── pubspec.yaml                        # Flutter dependencies & assets
```

---

## Getting Started

### 1. Run Backend & AI Services (Docker)

```bash
cd Sayartii-Server
cp .env.example .env   # Set OPENAI_API_KEY, JWT_SECRET, and POSTGRES_PASSWORD
docker compose up --build
```

*(Or run the Flask ML service locally without Docker:)*
```bash
cd Sayartii-Server/flask_backend
python -m venv .venv
# Windows: .venv\Scripts\Activate.ps1 | macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python train_models.py
python app.py
```

### 2. Run the Flutter Mobile App

```bash
flutter pub get
flutter run
```

*(Configure the API endpoints in `lib/constants.dart` to target your local or hosted servers.)*
---
**Co-author:** Remon
