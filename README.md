# 🏠 Immo-Eliza FastAPI Backend

**Minimal, production-ready REST API for Belgian real estate price prediction using specialized XGBoost models.**

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com)

---

## 📋 Overview

This FastAPI backend provides price predictions for Belgian properties (houses and apartments) via clean REST API endpoints. It uses the same ML logic as the original Streamlit version, with 100% preservation of preprocessing, feature engineering, and model inference.

### Key Features

- **Dual-model architecture**: Separate XGBoost models for houses and apartments
- **REST API**: Clean JSON endpoints for integration
- **Production-ready**: Docker containerization, health checks, logging
- **Input validation**: Pydantic models with comprehensive validation
- **CORS enabled**: Ready for frontend integration
- **Render Blueprint**: One-click deployment via `render.yaml`
- **Minimal codebase**: Zero unused files or dependencies

---

## 🚀 Quick Start

### Local Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run the server
uvicorn app.main:app --reload

# Access the API
open http://localhost:8000/docs
```

### Docker

```bash
# Build image
docker build -t immo-eliza-api .

# Run container
docker run -p 8000:8000 immo-eliza-api

# Access API
open http://localhost:8000/docs
```

### Render Deployment (Blueprint)

1. Push code to GitHub
2. Go to [Render Dashboard](https://dashboard.render.com/)
3. Click **New** → **Blueprint**
4. Connect your repository
5. Render automatically detects `render.yaml` and deploys

Your API will be live at: `https://your-app-name.onrender.com`

---

## 📡 API Endpoints

### `GET /health`
Health check endpoint.

**Response:**
```json
{
  "status": "ok"
}
```

### `GET /model-info`
Get information about loaded models and features.

**Response:**
```json
{
  "models": {
    "house": {
      "name": "XGBoost House Model",
      "mae_relative_error": 0.167,
      "confidence_interval": "±16.7%"
    },
    "apartment": {
      "name": "XGBoost Apartment Model",
      "mae_relative_error": 0.09,
      "confidence_interval": "±9.0%"
    }
  },
  "features": {
    "count": 25,
    "list": ["area", "postal_code_te_price", ...]
  }
}
```

### `POST /predict`
Predict property price.

**Request:**
```json
{
  "property_type": "House",
  "property_subtype": "villa",
  "postal_code": 1000,
  "area": 150,
  "rooms": 3,
  "bathrooms": 2,
  "toilets": 2,
  "primary_energy_consumption": 200,
  "state": 2,
  "build_year": 2000,
  "facades_number": 2,
  "has_garage": true,
  "has_garden": true,
  "has_terrace": false,
  "has_equipped_kitchen": true,
  "has_swimming_pool": false
}
```

**Response:**
```json
{
  "predicted_price": 320486.97,
  "confidence_interval_low": 266965.64,
  "confidence_interval_high": 374008.29,
  "property_type": "House",
  "postal_code": 1000,
  "locality": "Brussels",
  "province": "Brussels Hoofdstedelijk Gewest",
  "region": "Brussels"
}
```

---

## 📁 Project Structure

```
/
├── app/                          # FastAPI application
│   ├── core/
│   │   ├── config.py             # Configuration management
│   │   └── model_loader.py       # Model loading singleton
│   ├── ml/
│   │   ├── stage3_preprocessing.py  # Stage 3 preprocessing
│   │   ├── feature_engineering.py   # Feature utilities
│   │   └── predictor.py             # Main prediction service
│   ├── routers/
│   │   └── predict.py            # Prediction endpoints
│   ├── models/                   # Trained models (4 pkl files)
│   ├── data/
│   │   └── lookup_data.csv       # Postal code metadata
│   └── main.py                   # FastAPI entry point
├── tests/
│   ├── test_equivalence.py       # Equivalence tests
│   ├── test_api.py               # API health tests
│   └── golden_outputs.json       # Golden test outputs
├── Dockerfile                    # Docker configuration
├── render.yaml                   # Render Blueprint deployment
├── requirements.txt              # Python dependencies (minimal)
└── README.md                     # This file
```

---

## 🧪 Testing

### Run API Tests

```bash
# Start the API
uvicorn app.main:app --host 0.0.0.0 --port 8000

# In another terminal, run tests
python tests/test_api.py
```

### Run Equivalence Tests

Verify that FastAPI predictions match the original Streamlit implementation:

```bash
python tests/test_equivalence.py
```

### Interactive Testing

Open the interactive API documentation:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

---

## 📊 Model Information

### House Model
- **Type**: XGBoost Regressor
- **MAE Relative Error**: 16.7%
- **Confidence Interval**: ±16.7%
- **Trained on**: Belgian house data (villas, residences, mixed buildings, etc.)

### Apartment Model
- **Type**: XGBoost Regressor
- **MAE Relative Error**: 9%
- **Confidence Interval**: ±9%
- **Trained on**: Belgian apartment data (flats, studios, penthouses, etc.)

### Features (25 total)
The models use 25 engineered features including:
- Property characteristics (area, rooms, bathrooms, etc.)
- Target-encoded categorical features
- Geographic benchmarks (province, region, national)
- Amenities (garage, garden, terrace, pool, kitchen)

---

## 🔧 Configuration

### Environment Variables

You can configure the application using environment variables or a `.env` file:

```env
# API Settings
DEBUG=false
LOG_LEVEL=INFO

# CORS
CORS_ORIGINS=["*"]
```

---

## 📝 Usage Examples

### Python

```python
import requests

BASE_URL = "http://localhost:8000"

# Predict price
payload = {
    "property_type": "Apartment",
    "property_subtype": "apartment",
    "postal_code": 1050,
    "area": 85,
    "rooms": 2,
    "bathrooms": 1,
    "toilets": 1,
    "primary_energy_consumption": 180,
    "state": 2,
    "build_year": 2010,
    "facades_number": 1,
    "has_garage": False,
    "has_garden": False,
    "has_terrace": True,
    "has_equipped_kitchen": True,
    "has_swimming_pool": False
}

response = requests.post(f"{BASE_URL}/predict", json=payload)
result = response.json()

print(f"Predicted Price: €{result['predicted_price']:,.0f}")
print(f"CI: €{result['confidence_interval_low']:,.0f} - €{result['confidence_interval_high']:,.0f}")
```

### cURL

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "property_type": "House",
    "property_subtype": "villa",
    "postal_code": 1000,
    "area": 150,
    "rooms": 3,
    "bathrooms": 2,
    "toilets": 2,
    "primary_energy_consumption": 200,
    "state": 2,
    "build_year": 2000,
    "facades_number": 2,
    "has_garage": true,
    "has_garden": true,
    "has_terrace": false,
    "has_equipped_kitchen": true,
    "has_swimming_pool": false
  }'
```

### JavaScript/Fetch

```javascript
const payload = {
  property_type: "House",
  property_subtype: "villa",
  postal_code: 2000,
  area: 200,
  rooms: 4,
  bathrooms: 2,
  toilets: 3,
  primary_energy_consumption: 150,
  state: 4,
  build_year: 2020,
  facades_number: 3,
  has_garage: true,
  has_garden: true,
  has_terrace: true,
  has_equipped_kitchen: true,
  has_swimming_pool: true
};

fetch('http://localhost:8000/predict', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(payload)
})
  .then(response => response.json())
  .then(data => console.log('Predicted Price:', data.predicted_price));
```

---

## 🎯 Design Principles

This repository follows strict minimalism principles:

✅ **Zero unused code**: Every file serves a runtime purpose
✅ **Zero unused dependencies**: Only 9 packages in `requirements.txt`
✅ **100% ML equivalence**: Predictions match original Streamlit implementation
✅ **Production-ready**: Docker + Render Blueprint deployment
✅ **Clean architecture**: Separation of concerns (core, ml, routers)

---

## 📄 License

MIT License - see parent repository for details.

---

## 👤 Author

**Amine Sam**
- GitHub: [@AmineSam](https://github.com/AmineSam)

---

**Built with ❤️ for the Belgian real estate market**
