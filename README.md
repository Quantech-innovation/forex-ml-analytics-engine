# 🤖 Forex ML Analytics Engine

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Plotly Dash](https://img.shields.io/badge/Plotly%20Dash-Dashboard-3F4F75?style=flat-square&logo=plotly&logoColor=white)](https://dash.plotly.com)
[![ML](https://img.shields.io/badge/ML-Event%20Impact%20Analysis-orange?style=flat-square)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

**A machine learning analytics engine for forex economic event impact analysis — processing historical calendar data to model event surprises, currency reactions, and build predictive features for downstream ML pipelines.**

</div>

---

> 🔒 **Source code is proprietary.** Contact us for licensing or custom development.
> [github.com/Quantech-innovation](https://github.com/Quantech-innovation)

---

## 🧭 Overview

The Forex ML Analytics Engine is the intelligence layer of the Quantech Fundamental Dashboard ecosystem. Where the main dashboard visualises raw macro data, this engine processes it through an ML pipeline — computing surprise indices, beat/miss sequences, momentum factors, and currency strength scores — and exposes them via a FastAPI backend and an interactive Plotly Dash frontend.

The engine is designed as a standalone microservice that consumes the same `forex_events.db` SQLite database as the main dashboard.

---

## ✨ Features

- 🧮 **Surprise Index Computation** — Standardised surprise scores (Actual − Forecast / σ) per economic event
- 📊 **Currency Momentum Factors** — Rolling beat/miss ratios, z-scores, and momentum decay over configurable windows
- 🏆 **Currency Strength Scoring** — Composite score aggregating all available metrics per currency
- 🔮 **ML Feature Pipeline** — Walk-forward feature matrix generation for downstream model training
- 📈 **Plotly Dash Frontend** — Correlation matrices, strength curves, and event timelines
- ⚡ **FastAPI Backend** — Serves all computed features via REST endpoints
- 🧪 **Test Suite** — Full pipeline and dashboard tests

---

## 🏗️ Architecture

```mermaid
graph TD
    DB[(forex_events.db\nSQLite)] --> PIPE[run_pipeline.py\nML Feature Pipeline]
    CFG[config.json\nevent_rules.json] --> PIPE

    subgraph Pipeline["Analytics Pipeline"]
        PIPE --> SUR[Surprise Index]
        PIPE --> MOM[Momentum Features]
        PIPE --> STR[Currency Strength]
        PIPE --> FEA[Feature Matrix]
    end

    subgraph API["FastAPI Backend"]
        BE[backend.py] --> EP[/api/features\n/api/strength\n/api/momentum]
    end

    subgraph Dash["Plotly Dash Frontend"]
        DASH[run_dash.py] --> CHARTS[Correlation - Strength - Timeline]
    end

    FEA --> BE
    FEA --> DASH
```

---

## 🗂️ Folder Structure

```
forex-ml-analytics-engine/
├── backend.py              # FastAPI server
├── run_dash.py             # Plotly Dash launcher
├── run_pipeline.py         # Pipeline orchestrator
├── run_tests.py            # Test runner
├── config.json             # Engine configuration
├── event_rules.json        # Event parsing rules
├── src/                    # Core analytics modules
├── requirements/           # Python dependencies
├── test_pipeline.py        # Unit tests
├── test_dash_app.py        # Dashboard tests
├── screenshots/
└── README.md
```

---

## 🚀 Quick Start

```bash
git clone https://github.com/Quantech-innovation/forex-ml-analytics-engine.git
cd forex-ml-analytics-engine
pip install -r requirements/requirements.txt

python run_pipeline.py --db path/to/forex_events.db
python run_dash.py
```

---

## 📸 Screenshots

<div align="center">

| Currency Strength | Surprise Index | Correlation Matrix |
|:-:|:-:|:-:|
| ![Strength](screenshots/currency_strength.png) | ![Surprise](screenshots/surprise_index.png) | ![Correlation](screenshots/correlation_matrix.png) |

*Screenshots coming soon.*

</div>

---

## 📄 License

MIT © 2024 [Quantech Innovation](https://github.com/Quantech-innovation)

---

<div align="center">
  <sub>Built with precision by <strong>Quantech Innovation</strong> — Trading Technology & AI Automation</sub>
</div>
