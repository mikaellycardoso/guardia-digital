# A Guardiã Digital 🛡️
### ML-Based Assistive System for Elderly Digital Inclusion

[![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat&logo=python)](https://python.org)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?style=flat&logo=scikitlearn)](https://scikit-learn.org)
[![Status](https://img.shields.io/badge/Status-Research%20in%20Progress-yellow?style=flat)]()
[![Institution](https://img.shields.io/badge/Institution-FAESA-green?style=flat)]()

> **Scientific Initiation Research Project** · Supervised by Prof. Dr. Wesley Pereira da Silva  
> FAESA Centro Universitário Espírito-Santense · Vitória, ES, Brazil  
> Expected publication: 2027 · Target conference: SBSI

---

## 🧓 The Problem

Excessive minimalism in modern mobile apps is digitally excluding millions of elderly users.

Interfaces designed without considering the cognitive and motor specificities of this age group generate **invisible frustration** — crashes, repeated taps, abandoned tasks — that go completely undetected by current analytics systems. No existing tool captures this problem in real time, from the user's perspective, without requiring explicit feedback.

The **Silver Economy** is growing. The apps are not keeping up.

---

## 💡 The Solution

A Guardiã Digital is an **intelligent assistive overlay system** integrated with Android's Accessibility Services. It passively captures touch event data and applies Machine Learning classification to identify frustration patterns in real time — with zero user input required.

```
User interacts with any app
        ↓
Android Accessibility Services captures raw events
        ↓
Feature extraction: coordinates (X,Y), response latency, error rate, retry frequency
        ↓
ML Classification: SVM + Random Forest (Scikit-learn)
        ↓
Frustration detected → Assistive trigger / B2B alert pipeline
```

---

## 🏗️ Proposed Architecture

```
guardia-digital/
├── data_pipeline/
│   ├── collector/          # Android Accessibility event listener
│   ├── preprocessor/       # Feature extraction and normalization
│   └── storage/            # Local SQLite → ETL to cloud
├── ml_models/
│   ├── training/           # SVM and Random Forest training scripts
│   ├── evaluation/         # Metrics, confusion matrix, approval gate
│   └── inference/          # Real-time classification module
├── dashboard/
│   └── analytics/          # B2B Power BI pipeline (UX failure cost metrics)
├── docs/
│   ├── architecture.md     # Full system design documentation
│   ├── methodology.md      # Research methodology (SBSI format)
│   └── references.md       # Bibliography
└── README.md
```

---

## 🔬 Research Methodology

### Data Collection
Touch event features captured via Android Accessibility Services:
- `x_coord`, `y_coord` — tap location
- `response_latency` — time between tap and system response (ms)
- `error_rate` — failed interactions per session
- `retry_frequency` — consecutive taps on same element
- `session_duration` — total interaction time

### ML Pipeline
| Stage | Method |
|---|---|
| Preprocessing | Normalization · Missing value imputation · Sliding window segmentation |
| Feature Engineering | Statistical aggregates per session window |
| Classification | SVM (RBF kernel) + Random Forest (ensemble) |
| Validation | Approval-driven model gate — minimum performance threshold before deployment |
| Evaluation Metrics | Precision · Recall · F1-Score · Confusion Matrix |

### Approval-Driven Model Gate
The system uses a validation gate inspired by recent literature (2024–2025) on responsible ML deployment for assistive systems. A model is only promoted to inference if it clears minimum thresholds on both precision and recall — preventing false positives that could be disruptive to elderly users.

---

## 🛠️ Tech Stack

```
Mobile Layer     → Android Accessibility Services API
Data Pipeline    → Python · Pandas · SQLite · ETL
ML Models        → Scikit-learn (SVM, RandomForestClassifier)
Analytics        → Power BI · DAX
Version Control  → Git · GitHub
```

---

## 📅 Research Timeline

| Milestone | Target |
|---|---|
| Literature review & methodology | Q1 2026 |
| Data collection prototype | Q2 2026 |
| ML model training & evaluation | Q3–Q4 2026 |
| Results analysis | Q1 2027 |
| Article submission (SBSI) | Q3 2027 |
| Undergraduate thesis (TCC) | 2027–2028 |

---

## 📚 Key References

- Android Accessibility Services — [developer.android.com](https://developer.android.com/guide/topics/ui/accessibility)
- Scikit-learn: Machine Learning in Python — Pedregosa et al., JMLR 2011
- Silver Economy and digital inclusion — IBGE 2022; WHO Digital Health Strategy 2020–2025
- Approval-driven ML deployment — recent literature (2024–2025)

> Full bibliography available in [`docs/references.md`](docs/references.md)

---

## ⚠️ Research Status

This repository currently contains the **proposed architecture and research documentation**. Code implementation is in active development as part of the Scientific Initiation program at FAESA.

Stars and watches are welcome — updates will be pushed as milestones are reached. 🌱

---

## 👩‍🔬 Researcher

**Mikaelly Cardoso** — Undergraduate Researcher  
Supervised by **Prof. Dr. Wesley Pereira da Silva**  
FAESA Centro Universitário Espírito-Santense · Vitória, ES, Brazil

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mikaelly--cardoso-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/mikaelly-cardoso)
[![Lattes](https://img.shields.io/badge/Lattes-CNPq-blue?style=flat)](http://lattes.cnpq.br/6340388262242435)
[![Portfolio](https://img.shields.io/badge/Portfolio-mikaellycardoso.github.io-4CAF50?style=flat)](https://mikaellycardoso.github.io/mikaelly-cardoso.github.io/)
