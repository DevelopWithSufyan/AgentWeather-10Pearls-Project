# AgentWeather: Karachi Air Quality Forecasting

## 🌤️ Project Overview

**AgentWeather** is an end-to-end machine learning pipeline for forecasting air quality (US AQI, PM2.5, PM10) in Karachi, Pakistan. The project integrates real-time air quality data with meteorological variables to build predictive models using multiple approaches including SARIMAX, Random Forest/Ridge regression, and LSTM neural networks.

---

## 📊 Current Status

| Component | Status |
|-----------|--------|
| API Connectivity & Source Tests | ✅ Complete |
| AQI & Weather Data Collection | ✅ Complete |
| Timestamp Alignment & Merging | ✅ Complete |
| Exploratory Data Analysis (EDA) | 🔄 In Progress |
| Historical Dataset Expansion | ⏳ Upcoming |
| 24-Hour Prediction Targets | ⏳ Upcoming |
| Hopsworks Feature Store | ⏳ Upcoming |
| Model Development | ⏳ Upcoming |

---

## 📁 Dataset Summary

### Unified Dataset Dimensions
- **216 hourly records** × **11 columns**
- **1 timestamp column**
- **7 weather variables**
- **3 air-quality variables**

### Validation Results

| Check | Result | Status |
|-------|--------|--------|
| Missing values | 0 | ✅ Pass |
| Duplicate timestamps | 0 | ✅ Pass |
| Non-hourly intervals | 0 | ✅ Pass |
| AQI records | 216 | ✅ Pass |
| Weather records | 216 | ✅ Pass |
| Merged records | 216 | ✅ Pass |

### Data Coverage

| Period | Date Range | Records |
|--------|------------|---------|
| Historical/Current | 2026-11-22 00:00 → 2026-11-29 16:00 PKT | 185 |
| Future Forecast | 2026-11-29 17:00 → 2026-11-30 23:00 PKT | 31 |

---

## 🔧 Technical Stack

### Data Sources
- **Air Quality:** Open-Meteo Air Quality API (CAMS-based estimates)
- **Weather:** Open-Meteo Weather API (ERA5/ERA5-Land reanalysis)

### Location
- **Coordinates:** 24.8607°N, 67.0011°E (Karachi, Pakistan)
- **Timezone:** Asia/Karachi (PKT, UTC+5)

### Variables Collected

#### Air Quality (3 variables)
| Variable | Description | Unit |
|----------|-------------|------|
| `us_aqi` | US Air Quality Index | Index (0-500) |
| `pm2_5` | Fine particulate matter | µg/m³ |
| `pm10` | Coarse particulate matter | µg/m³ |

#### Weather (7 variables)
| Variable | Description | Unit |
|----------|-------------|------|
| `temperature_2m` | Temperature at 2m height | °C |
| `relative_humidity_2m` | Relative humidity at 2m | % |
| `precipitation` | Precipitation amount | mm |
| `precipitation_probability` | Rain probability | % |
| `uv_index` | UV radiation index | Index |
| `wind_speed_10m` | Wind speed at 10m | km/h |
| `wind_direction_10m` | Wind direction at 10m | degrees |

---

## ⚠️ Important Notes

### Data Limitations
1. **Model-derived estimates:** Current AQI data comes from CAMS-based model estimates, not verified ground station observations.
2. **Spatial discrepancy:** Air quality grid (24.90°N, 67.0°E) and weather grid (24.85°N, 66.99°E) use slightly different coordinates.
3. **Forecast vs. observation:** Forecast values and historical-period estimates must be kept separate to avoid data leakage.

### Next Steps
- [ ] Expand historical dataset (30+ days minimum for model training)
- [ ] Implement proper train/validation/test splits respecting temporal order
- [ ] Create 24-hour ahead prediction targets
- [ ] Set up Hopsworks Feature Store
- [ ] Train and compare SARIMAX, Random Forest/Ridge, and LSTM models

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install requests pandas matplotlib seaborn
```

### Quick Start
```python
import requests
import pandas as pd

# Fetch weather data
weather_url = "https://api.open-meteo.com/v1/forecast"
weather_params = {
    "latitude": 24.8607,
    "longitude": 67.0011,
    "hourly": [
        "temperature_2m",
        "relative_humidity_2m",
        "precipitation",
        "precipitation_probability",
        "uv_index",
        "wind_speed_10m",
        "wind_direction_10m"
    ],
    "past_days": 7,
    "forecast_days": 2,
    "timezone": "Asia/Karachi"
}

response = requests.get(weather_url, params=weather_params)
weather_data = response.json()
weather_df = pd.DataFrame(weather_data["hourly"])
```

---

## 📈 Project Roadmap

```
Data Collection → Validation → Integration → EDA → Historical Expansion → Feature Engineering → Model Training → Evaluation
     ✅              ✅            ✅         🔄         ⏳                    ⏳                  ⏳            ⏳
```

---

## 📚 References

- [Open-Meteo Weather API](https://open-meteo.com/en/docs)
- [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api)
- [Hopsworks Feature Store](https://www.hopsworks.ai/)

---

## 📄 License

This project is for academic and research purposes.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome. Please check the issues page for current tasks.

---

**Last Updated:** November 29, 2026
