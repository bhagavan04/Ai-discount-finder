# Ai-discount-finder
# ShopSmart — AI Discount Finder
### Full-Stack ML Web Application

---

## Project Structure

```
shopsmart_app/
├── server.py          ← Backend HTTP server + Frontend HTML (run this)
├── generate_data.py   ← Dataset generator (already run, CSV included)
├── train.py           ← ML training pipeline (models already trained)
├── predict.py         ← ML inference engine (imported by server.py)
├── data/
│   └── shopsmart_prices.csv   ← 14,610 rows of price history
└── models/
    ├── Laptop_regressor.pkl   ← Price forecast model
    ├── Laptop_classifier.pkl  ← Buy timing classifier
    └── ... (20 model files, 10 products × 2 models each)
```

---

## Quick Start (3 steps)

**1. Install Python dependencies**
```bash
pip install numpy pandas scikit-learn joblib
```

**2. Run the server**
```bash
python server.py
```

**3. Open the app**
```
http://localhost:8080
```

That's it. No Node.js, no npm, no separate frontend build step.

---

## API Endpoints

| Method | Endpoint | Body | Returns |
|--------|----------|------|---------|
| GET | `/` | — | Frontend HTML |
| GET | `/api/products` | — | List of 10 products |
| POST | `/api/search` | `{"product":"Laptop","days":120}` | Price history + good-buy days |
| POST | `/api/predict` | `{"product":"Laptop"}` | ML signal, forecast, probabilities |

---

## ML Architecture

### Two models per product (20 total):

**1. Price Regressor** (`GradientBoostingRegressor` or `Ridge`)
- Predicts price 30 days ahead
- Input: calendar features, rolling averages, trend factor, seasonal multiplier
- MAPE: 5–8% across all products

**2. Buy Timing Classifier** (`RandomForestClassifier`)
- Predicts probability that a given day is a "good buy" day
- Threshold: bottom 15th percentile of historical prices = good buy
- AUC: ~1.00, F1: 0.56–1.00

### Signals:
- STRONG BUY  → confidence >= 75%
- WAIT & WATCH → confidence 40–74%
- HOLD OFF    → confidence < 40%

---

## Re-training From Scratch

```bash
python generate_data.py   # regenerate dataset
python train.py           # retrain all 20 models (~30 sec)
python server.py          # start server
```

---

## PRD Requirements Coverage

| ID  | Requirement                          | Status |
|-----|--------------------------------------|--------|
| FR1 | Product search bar                   | ✅     |
| FR2 | Historical price trends              | ✅     |
| FR3 | ML best-time-to-buy prediction       | ✅     |
| FR4 | Line chart + data visualization      | ✅     |
| FR5 | Plain-language prediction explanation| ✅     |
| FR6 | Responsive mobile/desktop            | ✅     |
| NFR1| <2s response time                    | ✅     |
| NFR2| No user data stored                  | ✅     |
| NFR3| Modular codebase                     | ✅     |
