# Akshaya

**Powering Atmanirbhar Supply Chains for India's Industrial Giants.**

Akshaya is a raw-material inventory and demand forecasting dashboard themed for a SAIL steel plant. You feed it daily consumption data as CSV. It forecasts demand, estimates when each material will run out, and recommends what to reorder. It **never places purchase orders**.

## Contents

1. [Features](#features)
2. [Tech stack](#tech-stack)
3. [Quick start](#quick-start)
4. [Using the dashboard](#using-the-dashboard)
5. [CSV format](#csv-format)
6. [How it works](#how-it-works)
7. [API reference](#api-reference)
8. [Configuration](#configuration)
9. [Project structure](#project-structure)
10. [Database](#database)
11. [Testing](#testing)
12. [Deployment](#deployment)
13. [Known limitations](#known-limitations)
14. [Troubleshooting](#troubleshooting)

## Features

| Panel | What it does |
|---|---|
| Material Consumption | Stacked area chart of monthly usage, 6M/12M toggle, show or hide materials |
| Upload Datasheet | Drag-and-drop CSV intake with validation and a sample file download |
| Demand Forecast | Projected stock for 30/60/90 days with an uncertainty band and safety stock line |
| Replenishment Priorities | Materials ranked by urgency, with days of cover and suggested order quantity |

The backend also has a rule-based chat assistant and simulation tools. These are **API only**; the UI has no screen for them.

## Tech stack

- **Frontend:** React 18, Vite 5, Tailwind CSS 3, Recharts
- **Backend:** FastAPI, SQLAlchemy 2, SQLite, Pydantic 2
- **Forecasting:** pandas, NumPy, statsmodels, scikit-learn
- **Scheduling:** APScheduler (optional)

```
Browser (React, :5173) --/api--> Vite proxy --> FastAPI (:8000) --> SQLite
```

## Quick start

**Requirements:** Python 3.11+, Node.js 18+, and internet access for the first install.

```bash
./start-dev.sh       # macOS / Linux (if "permission denied": bash start-dev.sh)
start-dev.bat        # Windows
```

On first run the script creates the Python environment, installs packages and seeds 18 months of synthetic data.

- Dashboard: <http://localhost:5173>
- Interactive API docs: <http://localhost:8000/docs>

### Manual setup

Terminal 1:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/seed_data.py        # optional demo data
uvicorn app.main:app --port 8000
```

Terminal 2 (project root):

```bash
npm install
npm run dev
```

> **Warning:** `seed_data.py` replaces all consumption data, forecasts and snapshots.

## Using the dashboard

### Live data and demo data

If the backend is unreachable or has no data, the panels show built-in demo data. Check the labels before trusting a number:

| Label | Meaning |
|---|---|
| "live data" | Read from the backend |
| "demo data", "trial", "synthetic trial data" | Hardcoded or generated in the browser |

Data created by the seed script is served by the backend, so it shows as "live" even though it is synthetic.

In demo mode the "Confidence" percentage is a placeholder derived from the material name. In live mode it is the forecast interval level (90% by default), **not a measured accuracy**. For accuracy, use `GET /api/v1/forecast/{id}/accuracy`.

### Status badges

| Badge | Backend status | Action shown |
|---|---|---|
| Critical | `CRITICAL_STOCKOUT_RISK` | Order now |
| Low | `REORDER_NOW`, `STOCKOUT_RISK` | Order within N days |
| Healthy | `HEALTHY` | No action |
| Slow | `SLOW_MOVING` | Review demand |
| Overstock | `OVERSTOCK` | Hold purchases |

The priority panel shows the top five. Use the arrows on the forecast panel to step through materials.

**Remove** on the upload card only clears the card. It does not delete uploaded data.

## CSV format

```csv
material_name,date,quantity_consumed,current_stock,lead_time_days,unit
Iron Ore,2026-10-30,820,5000,7,tonne
```

| Column | Required | Notes |
|---|---|---|
| `material_name` | Yes | Unknown materials are created automatically |
| `date` | Yes | `YYYY-MM-DD` recommended; other formats are read day-first. No future dates |
| `quantity_consumed` | Yes | Must be greater than 0 |
| `current_stock` | No | The value from the latest dated row wins |
| `lead_time_days` | No | At least 1; default 7 |
| `unit` | No | Default `tonne` |
| `unit_cost` | No | Stored, not used in calculations |
| `material_id` | No | Matches an existing material |

- Only `.csv`, up to 10 MB. Comma, semicolon and tab delimiters work.
- Common aliases work, such as `material`, `qty_consumed`, `stock` and `lead_time`.
- Invalid rows are skipped and reported. The rest of the file still loads.
- Include `current_stock` for new materials, otherwise stock is 0 and they show as critical.
- Upload several months of daily history. The **Sample CSV** has one day per material, which shows the format but is too little to forecast well.

### Re-uploading and corrections

- An exact duplicate (same material, date and quantity) is stored once.
- A file whose rows all exist already is rejected with `409`, **even if only `current_stock` changed**.
- A different quantity for an existing date is **added** to that day's total, not used as a replacement. There is no endpoint to edit or delete consumption rows.

## How it works

### Pipeline

1. Validate the CSV and store the rows.
2. Build a daily series: sum per day, fill gaps with 0.
3. Flag unusual spikes using past data only, and cap them for model training. Raw values stay in the database.
4. Classify the demand pattern.
5. Pick a model, validate it and forecast 180 days.
6. Calculate safety stock, reorder point, order quantity and status.

### Model selection

The first matching class wins.

| Demand class | Rule | Model(s) tried |
|---|---|---|
| `COLD_START` | Under 30 days of history | 7-day moving average |
| `INTERMITTENT` | Demand on under 20% of days | Croston-SBA |
| `SEASONAL` | Weekly seasonality strength 0.30 or more | Holt-Winters (with trend if a clear one exists) |
| `TRENDING` | Change of 10% or more with R² of 0.25 or more | Damped-trend Holt-Winters |
| `VOLATILE` | Coefficient of variation 0.30 or more | Gradient boosting vs Holt-Winters (120+ days) |
| `STABLE` | Everything else | 30-day average vs Holt-Winters (56+ days) |

Where two models compete, the lower mean absolute error on a holdout of `min(30, n/4)` days wins. The model is then refitted on all the data.

If the chosen model fails, the fallbacks are Holt-Winters, 7-day average, seasonal naive, then simple average. The result is marked `FALLBACK_USED`.

The forecast band is `prediction ± z × validation RMSE` (z = 1.645 for 90%, 1.96 for 95%), with the lower bound no less than 0.

### Inventory formulas

```
safety_stock   = z_service × forecast_error × sqrt(lead_time)
reorder_point  = avg_daily_demand × lead_time + safety_stock
required_stock = demand over (lead_time + review_period) + safety_stock
order_quantity = max(required_stock − current_stock − inbound, 0)
```

The order quantity is then raised to the minimum order quantity and rounded up to the order multiple. It is reported only for materials that need action.

### Status rules (checked in this order)

| Status | Condition |
|---|---|
| `CRITICAL_STOCKOUT_RISK` | Runs out within the lead time, or stock is below safety stock |
| `REORDER_NOW` | Stock at or below the reorder point |
| `STOCKOUT_RISK` | Stock minus lead-time demand is below safety stock |
| `OVERSTOCK` | Stock above 2 × required stock |
| `SLOW_MOVING` | No consumption for 30+ days |
| `HEALTHY` | None of the above |

With the current formulas, `STOCKOUT_RISK` is effectively unreachable: its condition is already caught by `REORDER_NOW`.

### Chat assistant

`POST /api/v1/ai/chat` uses keyword matching and templated answers. **It does not use a language model.** It handles depletion, forecasts, stock status, reorders, consumption history and critical materials.

```bash
curl -X POST http://localhost:8000/api/v1/ai/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "How long will Iron Ore last?"}'
```

## API reference

All paths start with `/api/v1`. Request and response schemas are at `/docs`.

| Method and path | Purpose |
|---|---|
| `GET /health` | Service and database check |
| `GET /materials` · `POST /materials` | List or create materials |
| `GET /materials/{id}` · `PUT /materials/{id}` | Read or update a material |
| `POST /upload/csv` | Upload data (multipart field `file`) |
| `GET /upload/history` · `GET /upload/{upload_id}` | Past uploads and their errors |
| `GET /upload/sample-template` | Sample CSV |
| `GET /analytics/consumption` | History (`period=6M\|12M`, `granularity=daily\|monthly`, `material_id`) |
| `GET /analytics/forecast` | Forecast (`material_id`, `horizon` 1–180) |
| `GET /analytics/materials` · `GET /analytics/summary` | Overview and statistics |
| `POST /forecast/generate` | Retrain all or selected materials |
| `POST /forecast/retrain/{id}` | Retrain one material |
| `GET /forecast/{id}` · `GET /forecast/{id}/accuracy` | Forecast and validation metrics |
| `GET /inventory/overview` · `GET /inventory/{id}` | Stock metrics and projection |
| `POST /inventory/{id}/recalculate` | What-if: service level, review period, inbound quantity |
| `GET /recommendations` · `GET /recommendations/{id}` | Reorder advice |
| `POST /recommendations/refresh` | Retrain and recompute everything |
| `POST /ai/chat` · `GET /ai/chat/{session_id}` | Assistant and history |
| `POST /simulation/consume` | Record consumption and reduce stock |
| `POST /simulation/receive-delivery` | Add stock |
| `POST /simulation/run-day` | Simulate a day for all materials |
| `POST /simulation/seed` | **Destructive** reseed; needs `{"confirm": true}` |

Minimum order quantity and order multiple are set through `/materials`, not CSV.

## Configuration

All variables are optional.

| Variable | Default | Purpose |
|---|---|---|
| `AKSHAYA_DB_URL` | `sqlite:///.../backend/data/akshaya.db` | Database location |
| `AKSHAYA_CORS_ORIGINS` | localhost and 127.0.0.1 on 5173, 4173 | Allowed origins, comma-separated |
| `AKSHAYA_MAX_UPLOAD_MB` | `10` | Upload limit (the UI also enforces 10) |
| `AKSHAYA_SERVICE_LEVEL` | `0.95` | 0.90, 0.95, 0.98 or 0.99 |
| `AKSHAYA_CONFIDENCE` | `0.90` | 0.90 or 0.95 |
| `AKSHAYA_REVIEW_PERIOD_DAYS` | `7` | Days between stock reviews |
| `AKSHAYA_OVERSTOCK_FACTOR` | `2.0` | Overstock threshold |
| `AKSHAYA_ENABLE_SCHEDULER` | `0` | `1` enables a daily forecast refresh |
| `AKSHAYA_SCHEDULER_HOUR` | `2` | Refresh hour, IST |
| `AKSHAYA_TODAY` | current IST date | Override "today" for testing (`YYYY-MM-DD`) |
| `VITE_API_URL` | `/api/v1` | Frontend API base URL |
| `VITE_PROXY_TARGET` | `http://localhost:8000` | Dev proxy target; set it in the shell, not `.env` |

## Project structure

```
akshaya/
├── src/
│   ├── App.jsx                  Layout and shared data loading
│   ├── ConsumptionPanel.jsx     Consumption chart
│   ├── UploadPanel.jsx          CSV intake
│   ├── ForecastPanel.jsx        Forecast chart
│   ├── RecoPanel.jsx            Priority cards
│   ├── Panel.jsx                Shared glass card
│   ├── api.js                   Backend client and data mapping
│   ├── inventory.js             Demo inventory and browser-side analysis
│   ├── data.js                  Synthetic consumption data
│   └── main.jsx, index.css      Entry point and styles
├── public/                      Logo, emblems, background photo
├── backend/
│   ├── app/
│   │   ├── main.py              FastAPI app
│   │   ├── config.py, constants.py, database.py, models.py, schemas.py
│   │   ├── errors.py, scheduler.py
│   │   ├── routers/             HTTP endpoints
│   │   └── services/            Parsing, forecasting, inventory, chat, simulation
│   ├── scripts/seed_data.py     Demo data generator
│   ├── tests/                   pytest suite
│   └── data/                    SQLite database (created at runtime)
├── start-dev.sh / start-dev.bat
├── vite.config.js, tailwind.config.js, postcss.config.js
└── .env.example
```

## Database

| Table | Contents |
|---|---|
| `materials` | Stock, lead time, order constraints |
| `consumption_records` | Consumption rows |
| `forecasts` | Latest 5 per material |
| `inventory_snapshots` | Latest 30 per material |
| `upload_batches` | Upload results and errors |
| `chat_messages` | Assistant history |

Five materials exist by default: Iron Ore, Coking Coal, Limestone, Dolomite and Scrap. Timestamps are stored as IST.

To reset, stop the backend and delete `backend/data/akshaya.db*`.

## Testing

```bash
cd backend
pytest
```

Tests cover the API, CSV parsing, preprocessing, forecasting, inventory rules and chat intents. They use a temporary database. There are no frontend tests.

## Deployment

```bash
npm run build      # output in dist/
npm run preview    # local check on :4173
```

For separate hosting, set `VITE_API_URL` (including `/api/v1`) before building, and add the frontend origin to `AKSHAYA_CORS_ORIGINS`.

## Known limitations

- **No authentication.** Anyone who can reach the API can upload, change or reseed data. Do not expose it publicly as is.
- The consumption chart assumes tonnes. Mixing units gives misleading totals.
- All materials share one "as of" date (the newest record). A material with older data gets zero demand for the missing days, so upload all materials up to the same date.
- Stock changes only through uploads, material updates or simulation calls. Uploading consumption does not subtract it from stock.
- Gaps in data are treated as zero consumption, not missing data.
- SQLite suits a single-server prototype.
- The project includes no license file, Docker setup or CI configuration.

## Troubleshooting

| Problem | Fix |
|---|---|
| Panels show "demo data" | Check <http://localhost:8000/api/v1/health>, then upload or seed data |
| Start script fails after an interrupted install | Delete `backend/.venv` and `node_modules`, then rerun |
| `409 Duplicate upload` | Those rows are already stored |
| "Date is in the future" | Dates are checked against today in IST |
| CORS errors | Add your frontend origin to `AKSHAYA_CORS_ORIGINS` |

---

*Akshaya is a decision-support tool. Verify recommendations before ordering.*
