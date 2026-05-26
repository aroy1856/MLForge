# MLForge — Project Proposal

> **No-Code, LLM-Powered Machine Learning Platform**
> *Train, compare, and fine-tune ML/DL models through a conversational AI agent — no coding required.*

---

## 1. Executive Summary

**MLForge** is an intelligent, no-code machine learning platform that empowers users to build production-grade ML models without writing a single line of code. Powered by a LangGraph agent brain (with OpenAI GPT-4o), MLForge automates the entire ML lifecycle — from exploratory data analysis to model training, comparison, and iterative fine-tuning — all through a conversational chat interface backed by a stunning, modern dark-mode UI.

> [!IMPORTANT]
> **The Core Innovation**: MLForge's LLM agent *dynamically generates* production-quality training code, shows it to the user for review (Human Approval Gate), executes it in a sandboxed environment, interprets results in natural language, and guides fine-tuning via intelligent conversation. It thinks like a senior data scientist, codes like an ML engineer, and explains like a patient tutor.

### Elevator Pitch

*"Chat with your data. Tell MLForge what you want to predict, and its AI agent handles the rest — EDA, model selection, code generation, training, and fine-tuning. Review the generated code, approve it, and watch your model train. It's like pair-programming with a senior data scientist."*

---

## 2. Problem Statement

### The ML Accessibility Gap

| Barrier | Impact |
|---------|--------|
| **Coding expertise** | Python, scikit-learn, PyTorch, TensorFlow — steep learning curve |
| **Statistical knowledge** | Understanding distributions, correlations, feature engineering |
| **Model selection intuition** | Knowing which algorithm fits which problem type |
| **Hyperparameter tuning** | Grid search, Bayesian optimization, learning rate schedules |
| **Infrastructure setup** | GPU provisioning, experiment tracking, model versioning |
| **Time investment** | Weeks of iteration for a single production model |

### Who Suffers?

- **Domain experts** (doctors, marketers, analysts) who have data but lack ML coding skills
- **Small teams** that can't afford a dedicated ML engineer
- **Data scientists** spending 80% of time on repetitive boilerplate
- **Researchers** who need quick prototyping without infrastructure overhead

### Existing Solutions Fall Short

| Tool | Limitation |
|------|-----------|
| **Google AutoML / AWS SageMaker** | Cloud-locked, expensive, opaque black-box models |
| **H2O.ai / Auto-sklearn** | Code-heavy, no visual workflow, limited explainability |
| **Obviously AI / CreateML** | Oversimplified, no fine-tuning control, limited model variety |
| **Jupyter Notebooks** | Requires coding, no guided workflow |

> [!NOTE]
> **The gap**: No tool combines *LLM-driven intelligence* (conversational interaction, dynamic code generation) with *full transparency* (user reviews generated code before execution) in a *premium visual interface*.

---

## 3. Solution Overview

### 🧠 LLM Agent Brain (The Intelligence Layer)
A LangGraph StateGraph-powered AI agent with 7 specialized nodes:
- **Intent Router** — classifies user messages, routes to the right specialist
- **Data Analyzer** — profiles datasets, detects types, nulls, distributions
- **EDA Generator** — creates Plotly charts and natural language insights
- **Model Suggester** — recommends algorithms based on data characteristics
- **Code Generator** — writes complete, production-quality Python training scripts
- **Result Interpreter** — explains metrics, diagnoses issues, suggests improvements
- **Fine-tune Advisor** — analyzes prior runs, recommends hyperparameter changes

With a **Human Approval Gate** — generated code is always shown for review before execution.

### 🎨 Chat-Driven UI (The Experience Layer)
A conversational interface where the agent drives the workflow:
- User chats naturally: *"Analyze my dataset"*, *"Train a Random Forest"*, *"The model is overfitting"*
- **Code Viewer** with syntax highlighting shows generated training scripts
- **Plotly charts** render inline for EDA and results
- **Progress Tracker** shows real-time training progress (2s polling)

### ⚙️ Production Backend (The Execution Layer)
- **Django + Django REST Framework** — batteries-included backend with built-in auth, admin panel, ORM, and migrations
- **Django Admin** — free management UI for projects, datasets, training runs, and users
- **Celery + Redis** task queue (3 worker replicas, 16GB each) for 6+ hour training jobs
- **MLflow** experiment tracking for full reproducibility
- **PostgreSQL + S3/MinIO** for durable storage
- **9-layer sandboxed code execution** with whitelisted packages, memory limits, and network isolation

---

## 4. Key Features

### 4.1 Conversational ML Workflow
The entire workflow is driven by natural language chat with the LangGraph agent. The agent adapts to the user's needs and guides them through the ML lifecycle conversationally.

### 4.2 Automated EDA with LLM Insights
- Interactive Plotly.js visualizations (distributions, correlations, scatter matrices, box plots, missing value heatmaps)
- LLM-generated natural language insights grounded in actual computed statistics
- Data quality scoring and preprocessing recommendations
- Auto-detection of column types, target variable, and task type

### 4.3 Intelligent Model Suggestion
- LLM considers: dataset size, feature types, task type, class imbalance, user expertise
- Recommends ranked list with justifications, pros/cons, and default hyperparameters
- **Model tiering by dataset size**: <10K → sklearn; >100K → XGBoost/LightGBM; >1M → LightGBM/PyTorch

### 4.4 Transparent Code Generation with Human Approval Gate
- LLM generates complete, self-contained Python training scripts
- Code is **shown to the user** in a syntax-highlighted Code Viewer
- User reviews, requests changes, or approves for execution
- Nothing runs without explicit user consent

### 4.5 Long-Running Background Training
- Celery workers (3 replicas × 2 concurrency = 6 concurrent jobs)
- 2-second polling for real-time progress updates
- Sandboxed subprocess execution with 16GB memory limit, 6-hour timeout
- MLflow logging of all parameters, metrics, and artifacts

### 4.6 Rich Results & Comparison
- Side-by-side metrics table (accuracy, precision, recall, F1, RMSE, MAE, R²)
- Interactive Plotly charts: ROC curves, confusion matrices, learning curves, feature importance
- LLM-generated analysis: absolute performance, relative improvement, diagnostics, suggestions

### 4.7 Guided Fine-Tuning with Conversational Feedback
- LLM analyzes prior runs using Bayesian-style reasoning over hyperparameter space
- Diagnoses: overfitting, underfitting, class imbalance
- Fine-tuning lineage tracked via `parent_run` in MLflow

### 4.8 Django Admin Panel
- **Free management UI** at `/admin/` — zero additional code required
- Manage users, projects, datasets, experiments, training runs
- View and filter training history, monitor job status
- Manage periodic Celery Beat schedules from the admin

### 4.9 Model Export
- Download trained model files (.pkl, .pt, .h5, .joblib)
- Auto-generated Python inference script
- MLflow experiment history export as CSV

---

## 5. User Workflow

```
┌──────────────────────────────────────────────────────────────────┐
│                   MLForge Agent Lifecycle                        │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  💬 "Here's my dataset"                                          │
│       → Agent: data_analyzer profiles it, reports findings       │
│                                                                  │
│  💬 "Show me the distributions and correlations"                 │
│       → Agent: eda_generator creates Plotly charts + insights    │
│                                                                  │
│  💬 "What models should I try?"                                  │
│       → Agent: model_suggester recommends 2-3 candidates         │
│                                                                  │
│  💬 "Train a Random Forest to predict house prices"              │
│       → Agent: code_generator writes full training script        │
│       → Code Viewer: user reviews the generated code             │
│                                                                  │
│  💬 "Looks good, run it"                                         │
│       → Human Approval Gate: ✅ approved                         │
│       → Agent: dispatches to Celery, shows progress tracker      │
│                                                                  │
│  ⏳ Training runs in background (2s progress polling)            │
│       → Agent: result_interpreter explains results               │
│                                                                  │
│  💬 "The model is overfitting. Can you improve it?"              │
│       → Agent: finetune_advisor diagnoses + suggests changes     │
│       → Retrain → Compare before/after                           │
│                                                                  │
│  💬 "Great, let me download the model"                           │
│       → Export model + inference script                          │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 6. Technology Stack

| Layer | Technology | Justification |
|-------|-----------|---------------|
| **Frontend** | React 18+ / Vite 6 | Fast builds, rich component ecosystem |
| **State Management** | Zustand 5 | Minimal boilerplate, mid-complexity state |
| **Styling** | TailwindCSS 4 | Utility-first, glassmorphism, fast iteration |
| **Routing** | React Router 7 | Client-side routing |
| **Charts** | Plotly.js 2.35+ | Scientific-grade interactive charts |
| **Backend** | Django 5.x + DRF 3.15+ | Batteries-included: auth, admin, ORM, migrations, security |
| **Admin** | Django Admin | Free management UI — zero code |
| **Auth** | django.contrib.auth + simplejwt | Built-in user model, JWT tokens, permissions |
| **ORM** | Django ORM | Built-in models, migrations, querysets |
| **S3 Storage** | django-storages + boto3 | Seamless S3/MinIO integration |
| **CORS** | django-cors-headers | CORS middleware for React frontend |
| **LLM Agent** | LangGraph 0.3+ / LangChain 0.3+ | Stateful agent graphs, tool calling |
| **LLM Provider** | OpenAI GPT-4o (pluggable) | gpt-4o-mini for routing, gpt-4o for code gen |
| **Task Queue** | Celery 5.4+ / Redis 7 | 3 worker replicas, django-celery-results + django-celery-beat |
| **Database** | PostgreSQL 16 | Relational metadata, JSONB for semi-structured data |
| **Object Storage** | MinIO (dev) / AWS S3 (prod) | Datasets, models, artifacts |
| **Experiment Tracking** | MLflow 2.18+ | Parameters, metrics, artifacts |
| **ML Libraries** | scikit-learn, XGBoost, LightGBM, PyTorch, TensorFlow, statsmodels, Prophet | Comprehensive coverage |
| **Server** | Gunicorn + Uvicorn workers | Production ASGI server for Django |
| **Infrastructure** | Docker Compose (dev) / Kubernetes (prod) | Multi-service orchestration |

---

## 7. Competitive Advantage

| Differentiator | MLForge | Traditional AutoML |
|---------------|---------|-------------------|
| **Intelligence** | LLM agent that *reasons*, *explains*, and *converses* | Static algorithms, no explanation |
| **Transparency** | Generated code shown; nothing is a black box | Opaque internal pipelines |
| **Human-in-the-Loop** | Code Viewer + Approval Gate before execution | No code review |
| **Admin Panel** | Django Admin for full management visibility | Usually no admin interface |
| **Experiment Tracking** | Full MLflow integration with lineage tracking | Often no tracking |
| **Cost** | Self-hosted, open-source friendly | Cloud-locked, pay-per-prediction |

---

## 8. Phasing & Roadmap

### Phase 1 — MVP: Classification, Regression, Time Series with CSV + PostgreSQL
### Phase 2 — Extended Tasks: Clustering, NLP, additional data sources, WebSocket, GPU workers
### Phase 3 — Production: Model serving endpoints, scheduled retraining, team collaboration
### Phase 4 — Enterprise: Kubernetes + KEDA, A/B testing, Prometheus/Grafana, audit trail

---

## 9. Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| End-to-end workflow | < 30 minutes to trained model | Time-to-first-model |
| Model quality | Within 5% of manually tuned baselines | Benchmark vs kaggle |
| Code generation quality | > 95% execution success rate | Celery task success rate |
| Agent response latency | < 3s chat, < 5s code gen | API latency |

---

## 10. Risk & Mitigation

| Risk | Severity | Mitigation |
|------|----------|------------|
| LLM generates buggy code | High | Human Approval Gate; AST validation; sandbox; error auto-recovery |
| LLM hallucinations | Medium | Ground insights in computed statistics |
| Long jobs fail mid-way | High | Celery retry; checkpointing; progress in Redis |
| Code execution security | High | 9-layer sandbox (see Architecture §8.1) |
| API costs at scale | Medium | Model tiering; prompt caching; token budgets |

---

## Appendix: Project Independence

> [!NOTE]
> **MLForge is a brand new, standalone project built from scratch.** It will have its own repository and infrastructure.

---

*All technical decisions align with the canonical MLForge Architecture Document.*
