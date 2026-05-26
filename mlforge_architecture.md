# MLForge — System Architecture Document

> **No-Code, LLM-Powered Machine Learning Platform**
> Version 2.0 · May 2026

> [!NOTE]
> This document is the canonical architecture reference for MLForge. It is intended for the engineering team responsible for building, deploying, and maintaining the platform. Every section is designed to be actionable — treat it as the blueprint.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Component Architecture](#2-component-architecture)
3. [Data Flow Diagrams](#3-data-flow-diagrams)
4. [Database Schema](#4-database-schema)
5. [API Design](#5-api-design)
6. [LangGraph Agent Architecture](#6-langgraph-agent-architecture)
7. [Infrastructure & Deployment](#7-infrastructure--deployment)
8. [Security Considerations](#8-security-considerations)
9. [Scalability & Performance](#9-scalability--performance)
10. [Technology Stack Summary](#10-technology-stack-summary)

---

## 1. System Overview

MLForge enables users with zero ML coding experience to upload datasets, explore data visually, train production-grade models, and iteratively fine-tune them — all guided by a conversational LLM agent. The LLM doesn't just advise; it **generates and executes real Python code** in a sandboxed environment, logging every experiment to MLflow.

### 1.1 High-Level System Diagram

```mermaid
flowchart TB
    subgraph Client["🖥️ Client Layer"]
        UI["React 18 + Vite SPA\n(Dark Mode / Glassmorphism)"]
        Plotly["Plotly.js\nInteractive Charts"]
    end

    subgraph API["⚡ Backend"]
        Django["Django 5.x + DRF\n(Gunicorn + Uvicorn Workers)"]
        Admin["Django Admin\nManagement UI"]
        Middleware["Auth · CORS · Rate Limit\nCSRF · Security"]
    end

    subgraph Brain["🧠 Agent Brain"]
        LangGraph["LangGraph StateGraph"]
        LLM["OpenAI GPT-4o\n(Pluggable Provider)"]
        Tools["LangChain Tools\n(6 custom tools)"]
    end

    subgraph Workers["⚙️ Task Workers"]
        Celery["Celery Workers\n(auto-scaled)"]
        Beat["Celery Beat\n(periodic tasks)"]
        Sandbox["Sandboxed Subprocess\n(code execution)"]
    end

    subgraph Data["💾 Data Layer"]
        PG["PostgreSQL 16\nApp Metadata"]
        Redis["Redis 7\nTask Queue · Cache"]
        S3["S3 / MinIO\nDatasets · Models · Artifacts"]
        MLflow["MLflow Tracking Server\nExperiments · Metrics"]
    end

    UI -->|REST API| Django
    Plotly -.->|chart specs| UI
    Django --> Admin
    Django --> Middleware
    Middleware --> LangGraph
    LangGraph <-->|invoke| LLM
    LangGraph <-->|execute| Tools
    Tools -->|enqueue| Celery
    Celery -->|spawn| Sandbox
    Sandbox -->|read/write| S3
    Sandbox -->|log metrics| MLflow
    Celery -->|progress| Redis
    Beat -->|schedule| Celery
    Django -->|poll| Redis
    Django <-->|ORM| PG
    MLflow -->|store artifacts| S3
    MLflow -->|store metadata| PG

    style Client fill:#1a1a2e,stroke:#e94560,color:#fff
    style API fill:#16213e,stroke:#0f3460,color:#fff
    style Brain fill:#0f3460,stroke:#e94560,color:#fff
    style Workers fill:#1a1a2e,stroke:#533483,color:#fff
    style Data fill:#16213e,stroke:#533483,color:#fff
```

### 1.2 Design Principles

| Principle | Implementation |
|---|---|
| **No-code first** | Every ML workflow is driven by natural language; the LLM generates all code |
| **Transparency** | Generated code is shown to the user; nothing is a black box |
| **Reproducibility** | Every experiment is tracked in MLflow with full parameter lineage |
| **Safety** | Code runs in sandboxed subprocesses with whitelisted packages, timeout, and memory caps |
| **Pluggability** | LLM provider, object storage, and ML libraries are all swappable |
| **Batteries-included** | Django provides auth, admin, ORM, migrations, security — less custom code |
| **Async where it matters** | Django 5.x async views for LLM calls; Celery for long-running tasks |

### 1.3 Why Django

| Capability | Django Advantage |
|---|---|
| **Auth** | Built-in User model, permissions, groups, password hashing, session management |
| **Admin Panel** | Free management UI at `/admin/` for projects, datasets, runs, users — zero code |
| **ORM + Migrations** | `makemigrations` + `migrate` — no Alembic/SQLAlchemy setup |
| **Celery Integration** | `django-celery-results` + `django-celery-beat` — manage periodic tasks from admin |
| **Security** | CSRF, XSS, SQL injection, clickjacking protection built-in |
| **Maturity** | 18 years, massive ecosystem, answers for everything |

---

## 2. Component Architecture

### 2.1 Frontend — React SPA

```mermaid
flowchart LR
    subgraph Pages["Pages"]
        Login["Login / Register"]
        Dashboard["Dashboard"]
        ProjectView["Project View\n(main workspace)"]
        Settings["Settings"]
    end

    subgraph State["State Management (Zustand)"]
        ProjectStore["projectStore"]
        DatasetStore["datasetStore"]
        AgentStore["agentStore\n(chat history)"]
        TrainingStore["trainingStore\n(progress, results)"]
    end

    subgraph Shared["Shared Components"]
        ChatPanel["Chat Panel\n(agent conversation)"]
        CodeViewer["Code Viewer\n(syntax-highlighted)"]
        ChartRenderer["Chart Renderer\n(Plotly.js wrapper)"]
        ProgressTracker["Progress Tracker\n(polling-based)"]
    end

    Dashboard --> ProjectStore
    ProjectView --> AgentStore
    ProjectView --> ChatPanel
    ProjectView --> CodeViewer
    ProjectView --> ChartRenderer
    ProjectView --> ProgressTracker
    ProjectView --> DatasetStore
    ProjectView --> TrainingStore
```

**Key frontend decisions:**

- **Zustand** over Redux — minimal boilerplate, perfect for mid-complexity state
- **Plotly.js** for all charts — the LLM agent returns Plotly JSON specs directly, rendered without transformation
- **TailwindCSS 4** — utility-first CSS, glassmorphism utilities, dark mode
- **Polling** for training progress — `setInterval` at 2-second cadence hitting `/api/tasks/{id}/status`

### 2.2 Backend — Django + DRF

```mermaid
flowchart TB
    subgraph Middleware["Django Middleware Stack"]
        direction LR
        Security["SecurityMiddleware"]
        CORS["CorsMiddleware"]
        Session["SessionMiddleware"]
        CSRF["CsrfViewMiddleware"]
        Auth["AuthenticationMiddleware"]
        RateLimit["RateLimitMiddleware\n(custom, Redis-backed)"]
    end

    subgraph Apps["Django Apps"]
        direction TB
        AuthApp["accounts app\nUser model · JWT endpoints"]
        ProjectApp["projects app\nProject CRUD"]
        DatasetApp["datasets app\nUpload · Preview · Stats"]
        AgentApp["agent app\nChat · LangGraph orchestrator"]
        TrainingApp["training app\nJobs · Progress · Results"]
        ExperimentApp["experiments app\nMLflow proxy · Comparison"]
        ModelApp["models app\nRegistry · Download · Promote"]
    end

    subgraph Services["Service Layer"]
        AgentService["AgentService\n→ LangGraph orchestrator"]
        TrainingService["TrainingService\n→ Celery dispatcher"]
        DataService["DataService\n→ S3 + Django ORM"]
        MLflowService["MLflowService\n→ MLflow client"]
    end

    subgraph DjangoAdmin["Django Admin"]
        AdminSite["admin.site\nUser · Project · Dataset\nExperiment · TrainingRun\nModel · Conversation"]
    end

    Middleware --> Apps
    AgentApp --> AgentService
    TrainingApp --> TrainingService
    DatasetApp --> DataService
    ExperimentApp --> MLflowService
    Apps --> DjangoAdmin
```

> [!IMPORTANT]
> Django provides built-in auth, admin, ORM, migrations, CSRF, XSS, and SQL injection protection out of the box. JWT authentication via `djangorestframework-simplejwt` is layered on top for the React SPA.

**Django project structure:**

```
backend/
├── manage.py
├── mlforge/                    # Django project settings
│   ├── settings.py
│   ├── urls.py
│   ├── celery.py               # Celery app config
│   ├── asgi.py
│   └── wsgi.py
├── accounts/                   # Auth app
│   ├── models.py               # Custom User model (extends AbstractUser)
│   ├── serializers.py          # DRF serializers
│   ├── views.py                # JWT endpoints (via simplejwt)
│   ├── urls.py
│   └── admin.py
├── projects/                   # Projects app
│   ├── models.py
│   ├── serializers.py
│   ├── views.py                # DRF ViewSets
│   ├── urls.py
│   └── admin.py
├── datasets/                   # Datasets app
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   └── services.py             # S3 upload, preview, stats
├── agent/                      # LangGraph agent app
│   ├── models.py               # AgentConversation
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   ├── services.py             # AgentService (LangGraph orchestrator)
│   ├── state.py                # AgentState TypedDict
│   ├── graph.py                # StateGraph assembly
│   ├── config.py               # LLM provider factory
│   ├── prompts.py              # System prompts for each node
│   ├── nodes/                  # Agent nodes
│   │   ├── intent_router.py
│   │   ├── data_analyzer.py
│   │   ├── eda_generator.py
│   │   ├── model_suggester.py
│   │   ├── code_generator.py
│   │   ├── human_gate.py
│   │   ├── code_executor.py
│   │   ├── result_interpreter.py
│   │   ├── finetune_advisor.py
│   │   └── general_responder.py
│   └── tools/                  # LangChain tools
│       ├── data_tools.py
│       ├── eda_tools.py
│       ├── code_tools.py
│       └── mlflow_tools.py
├── training/                   # Training app
│   ├── models.py               # TrainingRun, Model
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   ├── tasks.py                # Celery tasks (train_model, run_eda)
│   └── sandbox/                # Code execution sandbox
│       ├── executor.py
│       └── security.py
├── experiments/                # Experiments app
│   ├── models.py               # Experiment
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   └── admin.py
└── common/                     # Shared utilities
    ├── storage.py              # S3/MinIO client (boto3)
    ├── pagination.py           # DRF pagination classes
    └── permissions.py          # Custom DRF permissions
```

### 2.3 LLM Agent Brain — LangGraph

This is the intellectual core of MLForge. The agent is a **LangGraph StateGraph** that routes user intent through specialized nodes, each backed by LangChain tools. See [Section 6](#6-langgraph-agent-architecture) for the full deep-dive.

### 2.4 Celery Workers

| Task Type | Queue | Timeout | Description |
|---|---|---|---|
| `train_model` | `training` | 6 hours | Executes LLM-generated training code in a sandboxed subprocess |
| `run_eda` | `eda` | 10 min | Generates EDA charts and statistical summaries |
| `evaluate_model` | `training` | 30 min | Runs evaluation metrics on a trained model |
| `export_model` | `default` | 5 min | Serializes and uploads a trained model to S3 |
| `cleanup_artifacts` | `default` | 2 min | Removes expired temporary files from S3 |

**Progress reporting:** Each Celery task updates a Redis key (`task:{task_id}:progress`) with a JSON payload containing `percent`, `stage`, `message`, and `metrics_so_far`. The Django status endpoint reads this key.

**Django integration:**
- `django-celery-results` — stores task results in the database (viewable in Django Admin)
- `django-celery-beat` — periodic task scheduling managed from Django Admin

### 2.5 Data Layer

#### PostgreSQL — App Metadata

Stores all application data via Django ORM. Full schema in [Section 4](#4-database-schema).

#### S3 / MinIO — Object Storage

```
mlforge-bucket/
├── datasets/
│   └── {project_id}/
│       └── {dataset_id}/
│           ├── raw/           # Original uploaded file
│           ├── processed/     # Cleaned/transformed versions
│           └── splits/        # train.csv, val.csv, test.csv
├── models/
│   └── {project_id}/
│       └── {run_id}/
│           ├── model.pkl      # or model.pt, model.h5
│           ├── metadata.json
│           └── requirements.txt
├── artifacts/
│   └── {project_id}/
│       └── {run_id}/
│           ├── charts/        # EDA & evaluation plots
│           ├── code/          # Generated Python scripts
│           └── logs/          # Execution stdout/stderr
└── temp/
    └── {session_id}/          # Ephemeral working files
```

### 2.6 MLflow Integration

MLflow runs as a standalone tracking server. MLForge logs to it via the `mlflow` Python SDK from within Celery workers.

| MLflow Concept | MLForge Mapping |
|---|---|
| Experiment | One per MLForge Project |
| Run | One per training/fine-tuning execution |
| Parameters | Model hyperparameters, preprocessing steps |
| Metrics | accuracy, f1, rmse, loss curves (logged per epoch) |
| Artifacts | Trained model files, confusion matrices, feature importance |
| Tags | `mlforge.project_id`, `mlforge.user_id`, `mlforge.agent_run_id` |

---

## 3. Data Flow Diagrams

### 3.1 Dataset Upload Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as React Frontend
    participant API as Django + DRF
    participant S3 as S3 / MinIO
    participant DB as PostgreSQL (Django ORM)
    participant Agent as LangGraph Agent

    User->>UI: Select file (CSV) or enter PG connection
    UI->>API: POST /api/datasets/upload<br/>(multipart/form-data)
    API->>API: Validate file type, size ≤ 500MB
    API->>S3: Upload raw file to<br/>datasets/{project_id}/{dataset_id}/raw/
    API->>DB: Dataset.objects.create()<br/>(filename, size, s3_path, status='uploaded')
    API-->>UI: 201 Created {dataset_id}
    
    UI->>API: POST /api/agent/chat<br/>{"message": "Analyze my dataset"}
    API->>Agent: Invoke data_analyzer node
    Agent->>S3: Download & read dataset (first 10K rows)
    Agent->>Agent: Profile columns: types, nulls,<br/>cardinality, distributions
    Agent->>DB: dataset.schema_info = ...<br/>dataset.status = 'analyzed'<br/>dataset.save()
    Agent-->>API: Return analysis summary + recommendations
    API-->>UI: Stream analysis to chat panel
```

### 3.2 EDA Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as React Frontend
    participant API as Django + DRF
    participant Agent as LangGraph Agent
    participant EDA as eda_generator Node
    participant Tool as run_eda Tool
    participant Celery as Celery Worker
    participant S3 as S3 / MinIO

    User->>UI: "Show me the data distribution<br/>and correlations"
    UI->>API: POST /api/agent/chat
    API->>Agent: Route to eda_generator node
    
    Agent->>EDA: Determine required charts:<br/>histograms, correlation heatmap,<br/>box plots, scatter matrix
    EDA->>EDA: Generate Python code using<br/>Plotly + pandas
    EDA->>Tool: run_eda(code, dataset_path)
    Tool->>Celery: Enqueue EDA task
    Celery->>Celery: Execute in sandbox:<br/>- Load dataset<br/>- Generate Plotly JSON specs<br/>- Compute summary statistics
    Celery->>S3: Save chart specs + images
    Celery-->>Tool: Return chart specs + insights
    
    Tool-->>EDA: Charts + statistics
    EDA->>Agent: Interpret results, generate<br/>natural language insights
    Agent-->>API: Return charts (Plotly JSON) +<br/>narrative insights
    API-->>UI: Stream response
    UI->>UI: Render Plotly charts
```

### 3.3 Model Training Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as React Frontend
    participant API as Django + DRF
    participant Agent as LangGraph Agent
    participant CodeGen as code_generator Node
    participant Celery as Celery Worker
    participant Sandbox as Sandboxed Subprocess
    participant Redis as Redis
    participant MLflow as MLflow
    participant S3 as S3 / MinIO
    participant DB as PostgreSQL (Django ORM)

    User->>UI: "Train a Random Forest<br/>to predict house prices"
    UI->>API: POST /api/agent/chat
    API->>Agent: Route to model_suggester → code_generator
    
    Agent->>Agent: model_suggester: Validate choice,<br/>suggest hyperparameters
    Agent->>CodeGen: Generate full training script
    
    Agent-->>API: Return generated code for review
    API-->>UI: Display code in Code Viewer
    User->>UI: "Looks good, run it"
    UI->>API: POST /api/training/start<br/>{code, dataset_id, config}
    
    API->>DB: TrainingRun.objects.create(status='queued')
    API->>Celery: train_model.delay(code, dataset, config)
    API-->>UI: 202 Accepted {task_id}
    
    loop Every 2 seconds
        UI->>API: GET /api/tasks/{task_id}/status
        API->>Redis: GET task:{task_id}:progress
        Redis-->>API: {percent, stage, message}
        API-->>UI: Progress update
    end
    
    Celery->>Sandbox: Spawn subprocess with limits
    Sandbox->>Sandbox: Execute generated code
    Sandbox->>Redis: Update progress at each stage
    Sandbox->>MLflow: Log params, metrics, model
    Sandbox->>S3: Upload trained model + artifacts
    Sandbox-->>Celery: Exit code + results
    
    Celery->>DB: run.status = 'completed'<br/>run.metrics = {...}<br/>run.save()
    Celery->>Redis: SET progress to 100%
    
    API->>Agent: Invoke result_interpreter
    Agent-->>API: Natural language summary
    API-->>UI: "Your Random Forest achieved<br/>R² = 0.94 on the test set..."
```

### 3.4 Fine-Tuning Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as React Frontend
    participant API as Django + DRF
    participant Agent as LangGraph Agent
    participant Advisor as finetune_advisor Node
    participant CodeGen as code_generator Node
    participant Celery as Celery Worker
    participant MLflow as MLflow

    User->>UI: "The model is overfitting.<br/>Can you improve it?"
    UI->>API: POST /api/agent/chat
    API->>Agent: Route to finetune_advisor
    
    Agent->>Advisor: Analyze previous run
    Advisor->>MLflow: query_results: Fetch metrics
    MLflow-->>Advisor: Historical metrics + params
    
    Advisor->>Advisor: Diagnose: "Overfitting detected.<br/>Train R²=0.99, Val R²=0.82"
    Advisor->>Agent: Suggest changes with rationale
    
    Agent-->>API: Present suggestions
    API-->>UI: Display suggestions
    User->>UI: "Apply suggestions 1 and 3"
    
    API->>Agent: Route to code_generator
    Agent->>CodeGen: Modify training code
    CodeGen-->>Agent: Updated training script
    Agent-->>API: Show updated code
    
    User->>UI: "Run it"
    Note over Celery,MLflow: Same training flow as 3.3,<br/>new MLflow run linked via parent_run
    
    Celery->>MLflow: Log new run with tag<br/>"finetune_parent={prev_run_id}"
    
    Agent-->>API: "Val R² improved from 0.82 to<br/>0.91. Overfitting reduced."
    API-->>UI: Display comparison
```

---

## 4. Database Schema

### 4.1 Django Models (Entity-Relationship Diagram)

```mermaid
erDiagram
    User {
        int id PK
        varchar email UK
        varchar password "hashed"
        varchar first_name
        varchar last_name
        jsonb preferences
        datetime date_joined
        datetime last_login
    }

    Project {
        uuid id PK
        int user_id FK
        varchar name
        text description
        varchar status "active | archived"
        jsonb config
        datetime created_at
        datetime updated_at
    }

    Dataset {
        uuid id PK
        uuid project_id FK
        varchar filename
        varchar source_type "upload | postgres_connector"
        bigint file_size_bytes
        varchar s3_raw_path
        varchar s3_processed_path
        jsonb schema_info "column names, types, stats"
        int row_count
        int column_count
        varchar status "uploaded | analyzing | analyzed | error"
        datetime created_at
    }

    Experiment {
        uuid id PK
        uuid project_id FK
        varchar mlflow_experiment_id
        varchar name
        text description
        datetime created_at
    }

    TrainingRun {
        uuid id PK
        uuid experiment_id FK
        uuid dataset_id FK
        varchar mlflow_run_id
        varchar model_type "random_forest | xgboost | ..."
        jsonb hyperparameters
        jsonb preprocessing_config
        text generated_code
        varchar status "queued | running | completed | failed | cancelled"
        jsonb metrics "accuracy, f1, rmse, etc"
        varchar model_s3_path
        varchar celery_task_id
        uuid parent_run_id FK "fine-tuning lineage"
        int duration_seconds
        datetime started_at
        datetime completed_at
        datetime created_at
    }

    MLModel {
        uuid id PK
        uuid training_run_id FK
        uuid project_id FK
        varchar name
        varchar framework "sklearn | xgboost | pytorch"
        varchar s3_path
        bigint file_size_bytes
        jsonb metadata "feature names, input shape"
        boolean is_production
        datetime created_at
    }

    AgentConversation {
        uuid id PK
        uuid project_id FK
        int user_id FK
        jsonb messages "array of role/content/timestamp"
        jsonb agent_state "LangGraph state snapshot"
        datetime created_at
        datetime updated_at
    }

    User ||--o{ Project : "owns"
    Project ||--o{ Dataset : "contains"
    Project ||--o{ Experiment : "has"
    Project ||--o{ MLModel : "produces"
    Project ||--o{ AgentConversation : "has"
    Experiment ||--o{ TrainingRun : "tracks"
    Dataset ||--o{ TrainingRun : "used_by"
    TrainingRun ||--o| MLModel : "produces"
    TrainingRun ||--o| TrainingRun : "fine-tunes"
    User ||--o{ AgentConversation : "participates_in"
```

### 4.2 Key Details

> [!TIP]
> **JSONB columns** are intentional. ML metadata (schemas, hyperparameters, metrics) is inherently semi-structured. Django's `JSONField` (backed by PostgreSQL JSONB) gives flexibility without migrations for every new model type, while supporting indexed queries via GIN indexes.

**Django model example:**

```python
# training/models.py
import uuid
from django.db import models
from django.conf import settings

class TrainingRun(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    experiment = models.ForeignKey('experiments.Experiment', on_delete=models.CASCADE, related_name='runs')
    dataset = models.ForeignKey('datasets.Dataset', on_delete=models.PROTECT, related_name='training_runs')
    mlflow_run_id = models.CharField(max_length=64, blank=True)
    model_type = models.CharField(max_length=100)
    hyperparameters = models.JSONField(default=dict)
    preprocessing_config = models.JSONField(default=dict)
    generated_code = models.TextField(blank=True)
    status = models.CharField(max_length=20, default='queued',
        choices=[('queued','Queued'), ('running','Running'), ('completed','Completed'),
                 ('failed','Failed'), ('cancelled','Cancelled')])
    metrics = models.JSONField(default=dict, blank=True)
    model_s3_path = models.CharField(max_length=500, blank=True)
    celery_task_id = models.CharField(max_length=64, blank=True)
    parent_run = models.ForeignKey('self', null=True, blank=True, on_delete=models.SET_NULL,
        related_name='finetune_children')
    duration_seconds = models.IntegerField(null=True, blank=True)
    started_at = models.DateTimeField(null=True, blank=True)
    completed_at = models.DateTimeField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['status'], name='ix_run_status'),
            models.Index(fields=['experiment'], name='ix_run_experiment'),
        ]

    def __str__(self):
        return f"{self.model_type} — {self.status}"
```

**Django Admin registration:**

```python
# training/admin.py
from django.contrib import admin
from .models import TrainingRun

@admin.register(TrainingRun)
class TrainingRunAdmin(admin.ModelAdmin):
    list_display = ['id', 'model_type', 'status', 'experiment', 'duration_seconds', 'created_at']
    list_filter = ['status', 'model_type', 'created_at']
    search_fields = ['model_type', 'mlflow_run_id']
    readonly_fields = ['id', 'generated_code', 'metrics', 'celery_task_id']
```

**Indexes:**

| Table | Index | Type | Purpose |
|---|---|---|---|
| `training_trainingrun` | `ix_run_status` | B-tree | Filter by status for dashboard |
| `training_trainingrun` | `ix_run_experiment` | B-tree | List runs per experiment |
| `training_trainingrun` | GIN on `metrics` | GIN | Query by metric values |
| `datasets_dataset` | `ix_dataset_project` | B-tree | List datasets per project |
| `agent_agentconversation` | composite `(project_id, user_id)` | B-tree | Fetch conversation per project+user |

---

## 5. API Design

All endpoints are built with **Django REST Framework** ViewSets and Serializers. Authentication via `djangorestframework-simplejwt`.

### 5.1 Authentication

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register/` | Create a new user account |
| `POST` | `/api/auth/login/` | JWT access + refresh tokens (via simplejwt `TokenObtainPairView`) |
| `POST` | `/api/auth/refresh/` | Refresh an expired access token (via simplejwt `TokenRefreshView`) |
| `POST` | `/api/auth/logout/` | Blacklist the refresh token |

### 5.2 Projects

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/projects/` | List all projects (filtered by authenticated user) |
| `POST` | `/api/projects/` | Create a new project |
| `GET` | `/api/projects/{id}/` | Get project details |
| `PATCH` | `/api/projects/{id}/` | Update project |
| `DELETE` | `/api/projects/{id}/` | Soft-delete (archive) |

### 5.3 Datasets

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/datasets/upload/` | Upload CSV (multipart, max 500 MB) |
| `POST` | `/api/datasets/connect/` | Connect to external PostgreSQL table |
| `GET` | `/api/datasets/{id}/` | Get dataset metadata and schema info |
| `GET` | `/api/datasets/{id}/preview/` | First 100 rows as JSON |
| `GET` | `/api/datasets/{id}/stats/` | Column-level statistics |
| `DELETE` | `/api/datasets/{id}/` | Delete dataset and S3 objects |

### 5.4 Agent (Chat)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/agent/chat/` | Send message to LangGraph agent; returns response |
| `GET` | `/api/agent/history/{project_id}/` | Retrieve conversation history |
| `DELETE` | `/api/agent/history/{project_id}/` | Clear conversation (reset agent state) |

### 5.5 Training

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/training/start/` | Submit training job (code + config → Celery) |
| `POST` | `/api/training/{id}/stop/` | Cancel a running job |
| `GET` | `/api/training/{id}/status/` | Progress %, stage, partial metrics |
| `GET` | `/api/training/{id}/results/` | Final results, metrics, model path |
| `GET` | `/api/training/{id}/code/` | Generated training code |
| `GET` | `/api/training/{id}/logs/` | Execution logs (stdout/stderr) |

### 5.6 Experiments & Comparison

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/experiments/` | List experiments for a project |
| `GET` | `/api/experiments/{id}/runs/` | List training runs |
| `POST` | `/api/experiments/compare/` | Compare metrics across selected runs |
| `GET` | `/api/experiments/{id}/export/` | Export results as CSV |

### 5.7 Models

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/models/` | List registered models |
| `GET` | `/api/models/{id}/` | Model metadata + download link |
| `POST` | `/api/models/{id}/promote/` | Mark as production model |
| `GET` | `/api/models/{id}/download/` | Pre-signed S3 URL |

### 5.8 Tasks (Progress Polling)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/tasks/{task_id}/status/` | Poll progress from Redis |

---

## 6. LangGraph Agent Architecture

> [!IMPORTANT]
> This is the **core intellectual engine** of MLForge. The agent is a stateful, multi-step graph that routes through specialized nodes, invokes tools, and maintains context across an entire ML workflow. The agent lives in the Django `agent` app but is framework-agnostic — it uses LangGraph/LangChain directly.

### 6.1 Graph Topology

```mermaid
flowchart TB
    START((START)) --> Router

    Router{"🔀 Intent Router\n(LLM classification)"}

    Router -->|"analyze data"| DataAnalyzer["📊 data_analyzer\nProfile dataset, detect types,\nnulls, distributions"]
    Router -->|"explore / visualize"| EDAGenerator["📈 eda_generator\nGenerate charts, correlations,\noutlier detection"]
    Router -->|"suggest model"| ModelSuggester["🤖 model_suggester\nRecommend algorithms &\nhyperparameters"]
    Router -->|"train model"| CodeGenerator["💻 code_generator\nGenerate full training\nPython script"]
    Router -->|"interpret results"| ResultInterpreter["📋 result_interpreter\nExplain metrics, diagnose\nissues, suggest next steps"]
    Router -->|"fine-tune / improve"| FinetuneAdvisor["🔧 finetune_advisor\nAnalyze prior runs,\nrecommend improvements"]
    Router -->|"general question"| GeneralResponder["💬 general_responder\nAnswer ML questions,\nexplain concepts"]

    DataAnalyzer -->|"state updated"| Router
    EDAGenerator -->|"state updated"| Router
    ModelSuggester -->|"state updated"| Router
    CodeGenerator -->|"awaiting approval"| HumanGate{"👤 Human Approval\nGate"}
    HumanGate -->|"approved"| CodeExecutor["⚡ code_executor\nDispatch to Celery"]
    HumanGate -->|"rejected / edit"| CodeGenerator
    CodeExecutor -->|"results ready"| ResultInterpreter
    ResultInterpreter -->|"state updated"| Router
    FinetuneAdvisor -->|"new config"| CodeGenerator
    GeneralResponder -->|"state updated"| Router

    Router -->|"conversation complete"| END((END))

    style Router fill:#e94560,stroke:#fff,color:#fff
    style HumanGate fill:#f0a500,stroke:#fff,color:#000
    style CodeExecutor fill:#533483,stroke:#fff,color:#fff
```

### 6.2 State Schema

```python
from typing import TypedDict, Optional

class AgentState(TypedDict):
    # --- Conversation ---
    messages: list[dict]           # [{role, content, timestamp}]
    current_intent: str            # Classified user intent
    
    # --- Dataset Context ---
    dataset_info: Optional[dict]   # {path, columns, dtypes, shape, stats}
    data_quality_report: Optional[dict]
    
    # --- EDA ---
    eda_results: Optional[dict]    # {charts: [plotly_json], insights: [str]}
    
    # --- Model Selection ---
    task_type: Optional[str]       # "classification" | "regression" | "time_series"
    target_column: Optional[str]
    suggested_models: Optional[list[dict]]
    selected_model: Optional[dict]
    
    # --- Training ---
    training_config: Optional[dict]
    generated_code: Optional[str]
    code_approved: bool
    celery_task_id: Optional[str]
    
    # --- Results ---
    training_results: Optional[dict]
    model_s3_path: Optional[str]
    mlflow_run_id: Optional[str]
    
    # --- Fine-tuning ---
    finetune_history: list[dict]
    iteration_count: int
    
    # --- Metadata ---
    project_id: str
    dataset_id: str
    experiment_id: Optional[str]
```

### 6.3 Node Specifications

#### 6.3.1 `data_analyzer`
Profile uploaded dataset: load from S3 (first 10K rows), compute per-column stats, detect target, infer task type, generate data quality report, LLM summarizes findings.

#### 6.3.2 `eda_generator`
Generate Plotly charts based on data scenario. Charts selected contextually: numeric → scatter/histograms/heatmap; categorical → bar/box; time series → line/ACF; missing data → missingness heatmap.

#### 6.3.3 `model_suggester`
Pure LLM reasoning. Decision matrix: dataset size → library, feature types → model family, class imbalance → strategies. Returns 2-3 candidates ranked with justification.

#### 6.3.4 `code_generator`
Generates complete self-contained Python: imports, config, data loading, preprocessing, split, training, evaluation, MLflow logging, model save, JSON result stdout. **Code shown to user for review.**

#### 6.3.5 `result_interpreter`
5-step framework: absolute performance, relative performance, diagnostic signals, actionable suggestions, next steps.

#### 6.3.6 `finetune_advisor`
Queries MLflow for prior runs. Bayesian-style reasoning over hyperparameter space. Suggests changes not already tried.

### 6.4 Tool Definitions

| Tool | Description | Sandboxed? |
|---|---|---|
| `analyze_dataset` | Download from S3, pandas profiling → DatasetProfile | No |
| `run_eda` | Execute LLM-generated Plotly code in Celery sandbox → chart JSON | Yes |
| `generate_training_code` | LLM generates full Python script (no execution) | No |
| `execute_code` | Dispatch to Celery sandboxed subprocess → ExecutionResult | Yes |
| `log_to_mlflow` | Log params/metrics/artifacts to MLflow → run_id | No |
| `query_results` | Fetch/compare metrics across MLflow runs → ComparisonResult | No |

### 6.5 Prompt Engineering

| Node | System Prompt Summary |
|---|---|
| **Intent Router** | Classify to one label: `analyze_data`, `explore`, `suggest_model`, `train`, `interpret_results`, `finetune`, `general` |
| **data_analyzer** | Senior data scientist. Analyze profile, flag quality issues, recommend preprocessing. Cite actual numbers. |
| **eda_generator** | Visualization expert. Generate Plotly code using graph_objects/express. Return JSON specs. Interpret charts. |
| **model_suggester** | ML advisor. Suggest 2-3 models ranked by expected performance. Include rationale, default params, pros/cons. |
| **code_generator** | Expert ML engineer. Self-contained code. All imports. Error handling. MLflow logging. Save model. Print JSON result. Only whitelisted packages. |
| **result_interpreter** | Patient ML tutor. Explain results to non-technical user. Compare to baselines. Diagnose issues. Use analogies. |
| **finetune_advisor** | Hyperparameter optimization specialist. Analyze run history. Recommend specific changes with quantitative reasoning. Avoid already-tried changes. |

### 6.6 Routing Logic

```python
def route_intent(state: AgentState) -> str:
    intent = state["current_intent"]
    
    # Guard rails
    if intent == "train" and state["dataset_info"] is None:
        return "data_analyzer"  # Force analysis first
    if intent == "finetune" and not state["training_results"]:
        return "general_responder"  # Explain training needed first
    if intent == "execute" and not state["code_approved"]:
        return "human_approval_gate"
    
    return intent
```

### 6.7 Agent Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Idle: Agent initialized

    Idle --> Analyzing: User uploads dataset
    Analyzing --> DataReady: Analysis complete

    DataReady --> Exploring: User requests EDA
    Exploring --> DataReady: EDA delivered

    DataReady --> Suggesting: User asks for suggestions
    Suggesting --> ModelSelected: User picks model

    ModelSelected --> Generating: code_generator creates script
    Generating --> AwaitingApproval: Code shown to user

    AwaitingApproval --> Generating: User requests changes
    AwaitingApproval --> Training: User approves code

    Training --> ResultsReady: Training completes
    Training --> Failed: Training errors

    ResultsReady --> Interpreting: result_interpreter runs
    Interpreting --> DataReady: User continues

    ResultsReady --> FineTuning: User requests improvements
    FineTuning --> Generating: New config → new code
    
    Failed --> Generating: Agent fixes, regenerates
```

---

## 7. Infrastructure & Deployment

### 7.1 Docker Compose Architecture

```mermaid
flowchart TB
    subgraph DockerCompose["Docker Compose Stack"]
        subgraph Frontend
            ReactApp["react-app\nNode 20 Alpine\nPort 5173"]
        end

        subgraph Backend
            DjangoApp["django-app\nPython 3.12 + Gunicorn\nPort 8000"]
            CeleryWorker["celery-worker\nPython 3.12\n(x3 replicas)"]
            CeleryBeat["celery-beat\nPeriodic scheduler"]
        end

        subgraph Infrastructure
            Postgres["postgresql:16\nPort 5432\nVolume: pg_data"]
            Redis["redis:7-alpine\nPort 6379\nVolume: redis_data"]
            MinIO["minio/minio\nPort 9000 (API)\nPort 9001 (Console)\nVolume: minio_data"]
            MLflowServer["mlflow-server\nPort 5000\nArtifacts → MinIO\nBackend → PostgreSQL"]
        end
    end

    ReactApp -->|"proxy /api/*"| DjangoApp
    DjangoApp --> Postgres
    DjangoApp --> Redis
    DjangoApp --> MinIO
    CeleryWorker --> Redis
    CeleryWorker --> Postgres
    CeleryWorker --> MinIO
    CeleryWorker --> MLflowServer
    CeleryBeat --> Redis
    MLflowServer --> Postgres
    MLflowServer --> MinIO

    style Frontend fill:#1a1a2e,stroke:#e94560,color:#fff
    style Backend fill:#16213e,stroke:#0f3460,color:#fff
    style Infrastructure fill:#0f3460,stroke:#533483,color:#fff
```

### 7.2 Docker Compose Configuration

```yaml
# docker-compose.yml
version: "3.9"

services:
  react-app:
    build: ./frontend
    ports: ["5173:5173"]
    environment:
      - VITE_API_BASE_URL=http://localhost:8000

  django-app:
    build: ./backend
    ports: ["8000:8000"]
    env_file: .env
    depends_on: [postgres, redis, minio]
    command: >
      gunicorn mlforge.asgi:application
        -w 4
        -k uvicorn.workers.UvicornWorker
        --bind 0.0.0.0:8000

  celery-worker:
    build: ./backend
    command: >
      celery -A mlforge worker
        -Q training,eda,default
        --concurrency=2
    deploy:
      replicas: 3
      resources:
        limits: { memory: 16G, cpus: "4" }
    env_file: .env
    depends_on: [redis, postgres, minio, mlflow-server]

  celery-beat:
    build: ./backend
    command: >
      celery -A mlforge beat
        --scheduler django_celery_beat.schedulers:DatabaseScheduler
    depends_on: [redis, postgres]
    env_file: .env

  postgres:
    image: postgres:16
    volumes: ["pg_data:/var/lib/postgresql/data"]
    environment:
      POSTGRES_DB: mlforge
      POSTGRES_USER: mlforge
      POSTGRES_PASSWORD: ${PG_PASSWORD}

  redis:
    image: redis:7-alpine
    volumes: ["redis_data:/data"]

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    volumes: ["minio_data:/data"]
    ports: ["9000:9000", "9001:9001"]

  mlflow-server:
    build: ./mlflow
    ports: ["5000:5000"]
    command: >
      mlflow server
        --backend-store-uri postgresql://mlforge:${PG_PASSWORD}@postgres:5432/mlflow
        --default-artifact-root s3://mlforge-artifacts/
        --host 0.0.0.0 --port 5000
    environment:
      MLFLOW_S3_ENDPOINT_URL: http://minio:9000
      AWS_ACCESS_KEY_ID: ${MINIO_ACCESS_KEY}
      AWS_SECRET_ACCESS_KEY: ${MINIO_SECRET_KEY}

volumes:
  pg_data:
  redis_data:
  minio_data:
```

### 7.3 Environment Variables

| Variable | Service | Description |
|---|---|---|
| `OPENAI_API_KEY` | django-app, celery-worker | OpenAI API key |
| `PG_PASSWORD` | postgres, django-app, mlflow-server | PostgreSQL password |
| `MINIO_ACCESS_KEY` | minio, django-app, celery-worker, mlflow-server | MinIO access key |
| `MINIO_SECRET_KEY` | minio, django-app, celery-worker, mlflow-server | MinIO secret key |
| `DJANGO_SECRET_KEY` | django-app | Django secret key |
| `REDIS_URL` | django-app, celery-worker, celery-beat | Redis connection URL |
| `SANDBOX_TIMEOUT` | celery-worker | Max code execution time (default: 21600s) |
| `SANDBOX_MEMORY_LIMIT` | celery-worker | Max memory for sandbox (default: 16384 MB) |

### 7.4 Production Deployment

| Concern | Local (Docker Compose) | Production |
|---|---|---|
| **Object storage** | MinIO container | AWS S3 |
| **Database** | PostgreSQL container | AWS RDS / Cloud SQL |
| **Redis** | Redis container | AWS ElastiCache |
| **Orchestration** | Docker Compose | Kubernetes (EKS/GKE) |
| **Celery scaling** | Fixed 3 replicas | KEDA auto-scaler |
| **Monitoring** | Docker logs | Prometheus + Grafana + Sentry |
| **CI/CD** | Manual build | GitHub Actions → ECR → K8s |

---

## 8. Security Considerations

### 8.1 Code Sandbox Safety

> [!CAUTION]
> The LLM generates and executes arbitrary Python code. This is the highest-risk surface. The sandbox is a **security boundary**.

**9 sandboxing layers:**

| Layer | Mechanism | Purpose |
|---|---|---|
| **Package whitelist** | Only pre-installed: pandas, numpy, sklearn, xgboost, lightgbm, torch, tensorflow, statsmodels, prophet, plotly, mlflow, joblib | Prevent arbitrary installs |
| **Import restriction** | AST scan; block os, sys, subprocess, socket, shutil, importlib | Prevent filesystem/network access |
| **Process isolation** | `subprocess.Popen` with `preexec_fn` + `resource.setrlimit` | Isolate from Celery worker |
| **Memory limit** | `RLIMIT_AS` = 16 GB | Prevent OOM |
| **CPU timeout** | `RLIMIT_CPU` = task timeout | Kill runaway processes |
| **Wall-clock timeout** | `Popen.wait(timeout=...)` | Hard kill after timeout |
| **Network isolation** | Docker network policy: no internet; only MinIO/MLflow | Prevent data exfiltration |
| **Filesystem isolation** | Temp directory; dataset mounted read-only | Prevent writes outside sandbox |
| **Output sanitization** | stdout/stderr capped at 1 MB | Prevent log flooding |

### 8.2 Django Built-in Security

Django provides these protections **out of the box**:

| Protection | Mechanism |
|---|---|
| **CSRF** | `CsrfViewMiddleware` (DRF JWT endpoints exempt) |
| **XSS** | Template auto-escaping (frontend is React, so n/a for API) |
| **SQL Injection** | Django ORM parameterized queries |
| **Clickjacking** | `X-Frame-Options: DENY` via `XFrameOptionsMiddleware` |
| **HTTPS** | `SecurityMiddleware` with `SECURE_SSL_REDIRECT` in production |
| **Password hashing** | `PBKDF2` by default (bcrypt via `django[argon2]`) |
| **Host validation** | `ALLOWED_HOSTS` setting |

### 8.3 API Key & Data Isolation

- Secrets in `.env`, never committed. Production: AWS Secrets Manager.
- JWT: access token TTL = 15 min, refresh = 7 days.
- All queries scoped by `user_id` → `project_id` (enforced in DRF viewsets via `get_queryset()` filtering).
- S3 paths include `project_id`.
- File uploads: MIME type check, max 500 MB.

---

## 9. Scalability & Performance

### 9.1 Large Dataset Handling

| Size | Strategy |
|---|---|
| < 100 MB | Load entirely in memory |
| 100 MB – 1 GB | Chunked reading; sample for EDA |
| 1 – 10 GB | Dask DataFrames for preprocessing |
| > 10 GB | Reject; recommend database connector |

### 9.2 Concurrent Training

3 workers × 2 concurrency = **6 concurrent training jobs**. EDA on separate queue. Priority: fine-tuning > initial training.

### 9.3 Django Performance

| Optimization | Implementation |
|---|---|
| **Async views** | `async def` views for LLM calls (Django 5.x native ASGI) |
| **Connection pooling** | Django + `django-db-connection-pool` or pgbouncer sidecar |
| **Redis caching** | `django-redis` as cache backend; dataset metadata cached 5 min |
| **Pagination** | DRF `PageNumberPagination` (default 20, max 100) |
| **Gunicorn + Uvicorn** | 4 Uvicorn workers for async support |
| **select_related/prefetch_related** | Optimize ORM N+1 queries |

### 9.4 LLM Cost Optimization

| Strategy | Impact |
|---|---|
| **Model tiering** | Router: gpt-4o-mini; code gen: gpt-4o; others: gpt-4o-mini |
| **State compression** | Only relevant fields injected per node prompt |
| **Caching** | Identical analysis prompts cached 24h |
| **Token budgets** | Router=50, code_generator=4000, others=1000 |

---

## 10. Technology Stack Summary

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| **Frontend** | React | 18.3+ | Component-based SPA |
| **Frontend** | Vite | 6.x | Build tool, HMR dev server |
| **Frontend** | Zustand | 5.x | Lightweight state management |
| **Frontend** | Plotly.js | 2.35+ | Interactive data visualization |
| **Frontend** | TailwindCSS | 4.x | Utility-first CSS |
| **Frontend** | React Router | 7.x | Client-side routing |
| **Backend** | Python | 3.12 | Runtime |
| **Backend** | Django | 5.x | Web framework (auth, admin, ORM, security) |
| **Backend** | Django REST Framework | 3.15+ | REST API (serializers, viewsets, auth) |
| **Backend** | djangorestframework-simplejwt | 5.x | JWT authentication |
| **Backend** | django-cors-headers | 4.x | CORS middleware |
| **Backend** | django-storages | 1.14+ | S3/MinIO storage backend |
| **Backend** | django-redis | 5.x | Redis cache backend |
| **Backend** | django-celery-results | 2.x | Store task results in DB |
| **Backend** | django-celery-beat | 2.x | Periodic task scheduling via admin |
| **Backend** | Gunicorn | 22+ | Production WSGI/ASGI server |
| **Backend** | Uvicorn | 0.32+ | ASGI worker for async views |
| **Agent** | LangGraph | 0.3+ | Stateful agent graph |
| **Agent** | LangChain | 0.3+ | Tool framework, LLM abstractions |
| **Agent** | OpenAI API | GPT-4o | Primary LLM provider (pluggable) |
| **Task Queue** | Celery | 5.4+ | Distributed task queue |
| **Task Queue** | Redis | 7.x | Broker + result backend + cache |
| **Database** | PostgreSQL | 16.x | App metadata, MLflow backend store |
| **Storage** | MinIO | latest | S3-compatible (dev/staging) |
| **Storage** | AWS S3 | — | Object storage (production) |
| **ML Tracking** | MLflow | 2.18+ | Experiment tracking |
| **ML** | scikit-learn | 1.6+ | Classical ML |
| **ML** | XGBoost | 2.1+ | Gradient boosting |
| **ML** | LightGBM | 4.5+ | Gradient boosting (large datasets) |
| **ML** | PyTorch | 2.5+ | Deep learning |
| **ML** | TensorFlow | 2.18+ | Deep learning (alternative) |
| **ML** | statsmodels | 0.14+ | Statistical models |
| **ML** | Prophet | 1.1+ | Time series forecasting |
| **ML** | pandas | 2.2+ | Data manipulation |
| **ML** | numpy | 2.1+ | Numerical computing |
| **Infra** | Docker | 27+ | Containerization |
| **Infra** | Docker Compose | 2.30+ | Multi-container orchestration |

---

## Appendix: Glossary

| Term | Definition |
|---|---|
| **Node** | A function in the LangGraph StateGraph that processes one step |
| **Tool** | A LangChain tool callable by the agent to perform actions |
| **State** | The shared typed dictionary flowing through all nodes |
| **Run** | A single MLflow training execution |
| **Experiment** | An MLflow container grouping multiple runs |
| **Sandbox** | The isolated subprocess where LLM-generated code executes |
| **Intent Router** | The LLM classifier that routes user messages |
| **Human Approval Gate** | The mandatory code review step before execution |

---

> [!NOTE]
> Key future additions: WebSocket real-time updates, GPU worker pools, model serving API, visual pipeline builder.
