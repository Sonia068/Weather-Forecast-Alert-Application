# Weather Forecast & Alert Application

## Overview

The Weather Forecast & Alert Application is an industry-standard, end-to-end weather monitoring and alert system. It demonstrates the complete lifecycle of weather data, from real-time ingestion via public APIs and simulation to automated risk assessment and interactive visualization. The system fetches live forecasts, evaluates critical weather conditions such as rain, heat waves, and high winds, and presents actionable insights through a professional dashboard.

## Problem Statement

Individuals and organizations across sectors like logistics, agriculture, and public safety often lack immediate, automated access to weather-related risk assessments. Manually checking forecasts for multiple locations is inefficient and prone to oversight. A centralized intelligence platform is required to democratize access to weather alerts, enabling data-driven decisions to protect assets, optimize operations, and ensure public safety.

## Use Cases

- Logistics and Transport: Predict delivery delays by monitoring storm and wind alerts to reschedule routes or shipments.
- Agriculture: Schedule irrigation and harvesting operations based on reliable rain and temperature forecasts.
- Event Planning: Manage outdoor events effectively by receiving automated warnings for rain or extreme UV levels.
- Energy Management: Forecast solar and wind energy generation windows using cloud cover and wind speed data.
- Public Safety: Provide timely heat wave or cold wave warnings to at-risk populations and city managers.

## Key Features

- Live Data Ingestion: Real-time weather fetching via Open-Meteo API for any global location.
- Virtual Simulation: Offline mode generating realistic weather patterns for testing and demonstration.
- Automated Alert Engine: Evaluation of 11 critical conditions including Heat Waves, Heavy Rain, and High Winds.
- Interactive Dashboard: Dynamic visualization of temperature trends, precipitation probability, and UV indices.
- Multi-format Reporting: Generation of hourly and daily CSV exports along with detailed Markdown reports.
- Notification System: Integrated support for Telegram and Email alerts with intelligent de-duplication.

## Tech Stack

- Languages: Python 3.11+
- Data Manipulation: Pandas
- Database: SQLite3
- Dashboard and UI: Streamlit
- Visualizations: Plotly
- HTTP Clients: HTTPX, Requests
- API Integration: Open-Meteo (Free Tier)
- Environment Management: Python-dotenv

## Screenshots

### Current Weather Dashboard

![Current Weather](images/current_weather_dashboard.png)

### 7-Day Forecast Trends

![Forecast Trends](images/forecast_trends.png)

### Alert Condition Analysis

![Alert Analysis](images/alert_analysis.png)

### Weather Data Report

![Weather Report](images/weather_report.png)

## Demo Video

[![Watch Demo](https://img.youtube.com/vi/c1aEp0rReo8/0.jpg)](https://youtu.be/c1aEp0rReo8)

Click the image above to watch the full demo.

## Architecture

```text
Weather-Forecast-Alert-Application/
├── data/                       # Sample JSON payloads for reference
├── db/                         # SQLite database and schema definitions
├── src/                        # Core Application Logic
│   ├── ingest.py               # API ingestion and virtual simulation logic
│   ├── rules.py                # Alert rule engine and threshold logic
│   ├── report.py               # CSV and Markdown report generation
│   └── __init__.py
├── jobs/                       # Scheduled background tasks
│   └── refresh.py              # Automated data refresh scripts
├── notify/                     # Notification Dispatchers
│   └── alert.py                # Telegram and Email notification logic
├── outputs/                    # Generated data artifacts (CSV exports)
├── reports/                    # Generated analysis artifacts (Markdown reports)
├── images/                     # Screenshots and visual assets for documentation
├── docs/                       # Extended project documentation
├── dashboard.py                # Streamlit interactive UI application
├── main.py                     # Pipeline orchestration and CLI script
├── requirements.txt            # Project dependency file
└── README.md                   # Project documentation
```

## How to Run

1. Install Dependencies

   ```bash
   pip install -r requirements.txt
   ```

2. Execute the Data Pipeline

   ```bash
   python main.py fetch
   ```

   This automatically fetches weather data for pre-configured cities, processes alerts, and saves the data to the local SQLite database.

3. Launch the Real-time Dashboard

   ```bash
   streamlit run dashboard.py
   ```

   The professional dashboard will be accessible locally on port 8501.

## Outputs

- Generated Data: Available in the outputs/ folder as city-specific hourly and daily CSV files.
- Analytical Reports: Markdown reports detailing weather trends and active alerts in the reports/ folder.
- SQLite Database: Persistent storage of all fetched weather metrics in db/weather.db.
- Interactive UI: A full-featured Streamlit dashboard with real-time charts and alert banners.

## Future Improvements

- Integrate Multi-provider Ensemble: Combine data from multiple APIs for higher accuracy.
- Advanced Geospatial Visualization: Implement map layers for radar and precipitation heatmaps.
- AQI and Air Quality Integration: Add monitoring for PM2.5, PM10, and Ozone levels.
- Calendar Integration: Automatically push weather risk events to digital calendars.
- Mobile Notifications: Integrate Twilio for SMS and WhatsApp-based real-time alerting.
