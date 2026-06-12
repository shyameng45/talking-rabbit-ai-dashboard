# 🐰 Talking Rabbit — AI-Powered Business Intelligence Dashboard

**Track:** Talking Rabbitt – AI-Powered Business Intelligence Dashboard
**Domain:** Business Intelligence | Enterprise AI | Analytics

## Overview

Talking Rabbit is a conversational AI dashboard that lets anyone upload a CSV dataset and instantly get:

- 📊 **Dynamic KPI Dashboard** — auto-generated metric cards with growth %, totals, and averages
- 📈 **Trend Detection** — visualizes time-series trends from your data
- 🔎 **Anomaly Detection** — statistically flags outliers (z-score based) on the trend chart
- 🔮 **Forecasting Engine** — linear regression-based projection of future values
- 🥧 **Category Breakdown** — auto-generated pie chart from categorical columns
- 💡 **AI Recommendation System** — rule-based, data-driven business recommendations
- 🗣️ **Conversational AI Assistant** — ask questions about your data in plain English
- 🎙️ **Voice Interaction** — speak your questions using the Web Speech API

## Live Demo

Open `index.html` directly in your browser (Chrome recommended) — no installation, no backend, no API keys required.

> Or try it online: [GitHub Pages link here once enabled]

## How to Use

1. Open `index.html` in Chrome/Edge
2. Click **"Upload File"** and select a CSV (or use the included `sample_data.csv`)
3. The dashboard auto-generates: KPIs, trend chart, anomalies, forecast, and category breakdown
4. Use the **Ask Rabbit** panel to ask questions like:
   - "What's trending?"
   - "Any anomalies?"
   - "Give me recommendations"
   - "Forecast next period"
   - "Top performers"
5. Click the 🎙️ icon to ask questions by voice

## Sample Dataset

`sample_data.csv` contains 70 rows of synthetic sales data with columns:
`Date, Region, Product, Revenue, Units, Marketing_Spend`

It includes a deliberate revenue spike and dip to demonstrate anomaly detection.

## Tech Stack

- **React 18** (via CDN, no build step)
- **Babel Standalone** — in-browser JSX transpilation
- **PapaParse** — CSV parsing
- **Custom SVG charting** — lightweight, dependency-free line & pie charts
- **Web Speech API** — voice input/output

## Architecture

```
index.html
 ├── Data Layer: PapaParse → parses CSV into rows/columns
 ├── Analysis Engine:
 │     ├── Column type detection (numeric / date / categorical)
 │     ├── KPI computation (totals, averages, growth deltas)
 │     ├── Anomaly detection (z-score > 1.8)
 │     ├── Forecasting (linear regression projection)
 │     └── Recommendation generator (rule-based on stats)
 ├── Visualization Layer: Custom SVG LineChart & PieChart components
 └── Conversational Layer:
       ├── Text input → pattern-matched query → analysis-grounded response
       └── Voice input/output via Web Speech API
```

## Future Scope

- Integration with LLM APIs (Claude/GPT) for true open-ended natural language Q&A
- Support for Excel (.xlsx) files directly
- Multi-dataset comparison and historical tracking
- More advanced forecasting models (ARIMA, Prophet)
- Multi-language voice support
- Export dashboards as PDF reports

## Team

- Sayan
- Shyam Dubey

## Challenges We Ran Into

- Building a generic analysis engine that works across arbitrary datasets without prior schema knowledge
- Designing the assistant to give accurate, grounded answers based only on the uploaded data's actual statistics
- Implementing a lightweight forecasting model that's fast and meaningful for real-time browser use
- Building dependency-free SVG charts to ensure the app runs reliably offline as a single file
