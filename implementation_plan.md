# MLForge — Implementation Plan

Build MLForge, a no-code LLM-powered ML platform, as a **standalone project from scratch** using **Django 5.x + Django REST Framework**.

> [!IMPORTANT]
> **This plan aligns with the canonical Architecture Document.** All decisions (Django + DRF, Zustand, TailwindCSS, chat-first UX, Human Approval Gate, JWT auth, model tiering, 9-layer sandbox) are sourced from that document.

> [!NOTE]
> **MLForge is a brand new, independent project** at `/Users/abhishekroy/Documents/Gen_AI/mlforge/` with its own repo, backend, frontend, and Docker infrastructure.

## Open Questions

> [!IMPORTANT]
> **Q1**: CPU-only for MVP? **Recommendation**: Yes. GPU adds NVIDIA Docker complexity. Architecture supports GPU workers later.

> [!NOTE]
> **Q2**: ClamAV in MVP? **Recommendation**: Defer. Validate MIME type + file size only for now.

---

## Proposed Changes

### Phase 1: Foundation (Infrastructure + Django Scaffold)

---

#### [NEW] [mlforge/](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/)
Root project directory — standalone.

#### [NEW] [docker-compose.yml](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/docker-compose.yml)
Docker Compose (v3.9) with 8 services:
- `react-app` — Node 20 Alpine, port 5173
- `django-app` — Python 3.12, Gunicorn + Uvicorn workers, port 8000
- `celery-worker` — 3 replicas, 16GB/4CPU, queues: training,eda,default, concurrency=2
- `celery-beat` — `django_celery_beat.schedulers:DatabaseScheduler`
- `postgres` — PostgreSQL 16, volume `pg_data`
- `redis` — Redis 7 Alpine, volume `redis_data`
- `minio` — MinIO, ports 9000/9001, volume `minio_data`
- `mlflow-server` — port 5000, backend → PostgreSQL, artifacts → MinIO

#### [NEW] [.env.example](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/.env.example)
`OPENAI_API_KEY`, `PG_PASSWORD`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `DJANGO_SECRET_KEY`, `REDIS_URL`, `SANDBOX_TIMEOUT` (21600), `SANDBOX_MEMORY_LIMIT` (16384).

---

#### [NEW] [backend/requirements.txt](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/requirements.txt)
Django>=5.0, djangorestframework>=3.15, djangorestframework-simplejwt, django-cors-headers, django-storages, django-redis, django-celery-results, django-celery-beat, celery[redis], redis, boto3, gunicorn, uvicorn[standard], psycopg2-binary, mlflow, langgraph>=0.3, langchain>=0.3, langchain-openai, pandas, numpy, scikit-learn, xgboost, lightgbm, plotly, python-dotenv.

#### [NEW] [backend/manage.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/manage.py)
Django management script.

#### [NEW] [backend/mlforge/](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/mlforge/)
Django project package.

#### [NEW] [backend/mlforge/settings.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/mlforge/settings.py)
Django settings:
- `INSTALLED_APPS`: django.contrib.admin, auth, contenttypes, sessions, rest_framework, corsheaders, django_celery_results, django_celery_beat, accounts, projects, datasets, agent, training, experiments
- `REST_FRAMEWORK`: default auth = `JWTAuthentication`, pagination = `PageNumberPagination(page_size=20)`
- `SIMPLE_JWT`: access TTL = 15min, refresh TTL = 7 days
- `CORS_ALLOWED_ORIGINS`: localhost:5173
- `DATABASES`: PostgreSQL via `psycopg2`
- `CACHES`: django-redis
- `CELERY_BROKER_URL`, `CELERY_RESULT_BACKEND`: Redis
- `DEFAULT_FILE_STORAGE`: django-storages S3
- `AWS_S3_ENDPOINT_URL`: MinIO endpoint
- Custom settings: `OPENAI_API_KEY`, `LLM_ROUTER_MODEL`, `LLM_CODEGEN_MODEL`, `SANDBOX_TIMEOUT`, `SANDBOX_MEMORY_LIMIT`

#### [NEW] [backend/mlforge/urls.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/mlforge/urls.py)
Root URL config: `admin/`, `api/auth/` → accounts, `api/projects/` → projects, `api/datasets/` → datasets, `api/agent/` → agent, `api/training/` → training, `api/experiments/` → experiments, `api/models/` → training (models endpoints), `api/tasks/` → training (task polling).

#### [NEW] [backend/mlforge/celery.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/mlforge/celery.py)
Celery app config: `os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'mlforge.settings')`, autodiscover tasks, task queues (training, eda, default), task routes.

#### [NEW] [backend/mlforge/asgi.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/mlforge/asgi.py)
ASGI application for Gunicorn + Uvicorn workers.

#### [NEW] [backend/mlforge/wsgi.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/mlforge/wsgi.py)
WSGI application (fallback).

---

#### [NEW] [backend/accounts/](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/accounts/)
Auth Django app.

#### [NEW] [backend/accounts/models.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/accounts/models.py)
Custom `User` model extending `AbstractUser`: add `preferences` JSONField. Set `AUTH_USER_MODEL = 'accounts.User'` in settings.

#### [NEW] [backend/accounts/admin.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/accounts/admin.py)
Register User in Django Admin with `UserAdmin`.

---

#### [NEW] [backend/projects/models.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/projects/models.py)
`Project` model: uuid PK, user FK, name, description, status (active|archived), config JSONField, timestamps.

#### [NEW] [backend/projects/admin.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/projects/admin.py)
Register with list_display, list_filter, search_fields.

---

#### [NEW] [backend/datasets/models.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/datasets/models.py)
`Dataset` model: uuid PK, project FK, filename, source_type, file_size_bytes, s3_raw_path, s3_processed_path, schema_info JSONField, row_count, column_count, status, created_at.

#### [NEW] [backend/datasets/admin.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/datasets/admin.py)
Register with list_display, list_filter.

---

#### [NEW] [backend/experiments/models.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/experiments/models.py)
`Experiment` model: uuid PK, project FK, mlflow_experiment_id, name, description, created_at.

#### [NEW] [backend/experiments/admin.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/experiments/admin.py)
Register.

---

#### [NEW] [backend/training/models.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/training/models.py)
`TrainingRun` model: uuid PK, experiment FK, dataset FK, mlflow_run_id, model_type, hyperparameters JSONField, preprocessing_config JSONField, generated_code TextField, status (queued|running|completed|failed|cancelled), metrics JSONField, model_s3_path, celery_task_id, parent_run FK (self, for fine-tuning lineage), duration_seconds, started_at, completed_at, created_at. Indexes on status, experiment.

`MLModel` model: uuid PK, training_run FK, project FK, name, framework, s3_path, file_size_bytes, metadata JSONField, is_production bool, created_at.

#### [NEW] [backend/training/admin.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/training/admin.py)
Register TrainingRun with list_display=[model_type, status, duration], list_filter=[status, model_type], readonly_fields=[generated_code, metrics]. Register MLModel.

---

#### [NEW] [backend/agent/models.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/models.py)
`AgentConversation` model: uuid PK, project FK, user FK, messages JSONField, agent_state JSONField, timestamps. Composite index on (project_id, user_id).

#### [NEW] [backend/agent/admin.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/admin.py)
Register.

---

#### [NEW] [backend/common/](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/common/)
Shared utilities.

#### [NEW] [backend/common/storage.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/common/storage.py)
S3/MinIO client using boto3: `upload_file()`, `download_file()`, `get_presigned_url()`, `delete_file()`.

#### [NEW] [backend/common/pagination.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/common/pagination.py)
DRF pagination: `StandardResultsPagination(page_size=20, max_page_size=100)`.

#### [NEW] [backend/common/permissions.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/common/permissions.py)
Custom DRF permissions: `IsProjectOwner` — check `request.user == project.user`.

---

#### [NEW] [backend/Dockerfile](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/Dockerfile)
Python 3.12 Slim. Copy requirements.txt, pip install, copy app code, expose 8000.

#### [NEW] [frontend/Dockerfile](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/Dockerfile)
Node 20 Alpine. npm install, copy source, expose 5173.

---

#### [NEW] [frontend/package.json](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/package.json)
react 18, vite 6, react-router 7, zustand 5, react-plotly.js, plotly.js, axios. DevDeps: tailwindcss 4, @tailwindcss/vite.

#### [NEW] [frontend/vite.config.js](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/vite.config.js)
React plugin, TailwindCSS plugin, proxy `/api` → django:8000.

#### [NEW] [frontend/tailwind.config.js](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/tailwind.config.js)
Custom dark theme, glassmorphism utilities.

#### [NEW] [frontend/index.html](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/index.html)
Inter font, dark theme-color, SEO meta.

#### [NEW] [frontend/src/main.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/main.jsx)
React root with BrowserRouter.

#### [NEW] [frontend/src/App.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/App.jsx)
Routes: `/login`, `/dashboard`, `/projects/:id`, `/settings`.

#### [NEW] [frontend/src/index.css](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/index.css)
TailwindCSS imports + dark theme variables + glassmorphism utilities.

---

### Phase 2: Auth + Data Layer

---

#### [NEW] [backend/accounts/serializers.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/accounts/serializers.py)
DRF serializers: `RegisterSerializer` (email, password, first_name), `UserSerializer`.

#### [NEW] [backend/accounts/views.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/accounts/views.py)
`RegisterView` (CreateAPIView), `LoginView` (simplejwt TokenObtainPairView), `RefreshView` (simplejwt TokenRefreshView), `LogoutView` (blacklist refresh token).

#### [NEW] [backend/accounts/urls.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/accounts/urls.py)
`register/`, `login/`, `refresh/`, `logout/`.

---

#### [NEW] [backend/projects/serializers.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/projects/serializers.py)
`ProjectSerializer` — nested dataset/experiment counts.

#### [NEW] [backend/projects/views.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/projects/views.py)
`ProjectViewSet` (ModelViewSet). `get_queryset()` filtered by `request.user`. Soft-delete via `status='archived'`.

#### [NEW] [backend/projects/urls.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/projects/urls.py)
DRF router for ProjectViewSet.

---

#### [NEW] [backend/datasets/serializers.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/datasets/serializers.py)
`DatasetSerializer`, `DatasetUploadSerializer` (file field), `DatasetPreviewSerializer`, `DatasetStatsSerializer`, `PostgreSQLConnectSerializer`.

#### [NEW] [backend/datasets/views.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/datasets/views.py)
`DatasetViewSet`:
- `upload` action — accept multipart CSV, validate size ≤ 500MB, MIME check, upload to S3 via `common.storage`, parse with pandas, create Dataset, return preview.
- `connect` action — validate PostgreSQL connection, execute SELECT query, save as CSV to S3.
- `preview` action — load first 100 rows from S3, return as JSON.
- `stats` action — column-level statistics (describe, missing %, unique counts).
All scoped by project ownership.

#### [NEW] [backend/datasets/urls.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/datasets/urls.py)
DRF router + custom action URLs.

#### [NEW] [backend/datasets/services.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/datasets/services.py)
`DataService`: S3 upload logic, pandas parsing, statistics computation.

---

### Phase 3: LangGraph Agent Brain

---

#### [NEW] [backend/agent/state.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/state.py)
`AgentState` TypedDict with 21 fields across 7 groups (conversation, dataset, EDA, model selection, training, results, fine-tuning, metadata).

#### [NEW] [backend/agent/graph.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/graph.py)
LangGraph StateGraph assembly:
```
START → intent_router → {data_analyzer | eda_generator | model_suggester | 
    code_generator | result_interpreter | finetune_advisor | general_responder}
code_generator → human_gate → {code_executor | code_generator}
code_executor → result_interpreter → intent_router
finetune_advisor → code_generator
All other nodes → intent_router (loop)
intent_router → END (when complete)
```
Conditional edges via `route_intent()` with guard rails.

#### [NEW] [backend/agent/config.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/config.py)
LLM provider factory with model tiering:
- `get_router_llm()` → gpt-4o-mini (50 output tokens)
- `get_codegen_llm()` → gpt-4o (4000 output tokens)
- `get_default_llm()` → gpt-4o-mini (1000 output tokens)
Reads `OPENAI_API_KEY` from Django settings.

#### [NEW] [backend/agent/prompts.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/prompts.py)
7 system prompts: intent router, data_analyzer, eda_generator, model_suggester, code_generator, result_interpreter, finetune_advisor.

---

#### [NEW] [backend/agent/nodes/intent_router.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/nodes/intent_router.py)
LLM classifier → one of 7 labels. Uses gpt-4o-mini.

#### [NEW] [backend/agent/nodes/data_analyzer.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/nodes/data_analyzer.py)
6-step: load from S3, per-column profiling, target detection, task type inference, quality report, LLM summary.

#### [NEW] [backend/agent/nodes/eda_generator.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/nodes/eda_generator.py)
Contextual chart selection, Plotly code generation, execute via `run_eda` tool, LLM interpretation.

#### [NEW] [backend/agent/nodes/model_suggester.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/nodes/model_suggester.py)
Pure LLM reasoning with decision matrix. Returns 2-3 ranked candidates.

#### [NEW] [backend/agent/nodes/code_generator.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/nodes/code_generator.py)
Generates complete self-contained Python. Uses gpt-4o. Code shown to user.

#### [NEW] [backend/agent/nodes/human_gate.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/nodes/human_gate.py)
Checks `code_approved` flag. Routes to executor or back to generator.

#### [NEW] [backend/agent/nodes/code_executor.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/nodes/code_executor.py)
Dispatches to Celery `train_model` task. Returns `celery_task_id`.

#### [NEW] [backend/agent/nodes/result_interpreter.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/nodes/result_interpreter.py)
5-step interpretation: absolute, relative, diagnostic, actionable, next steps.

#### [NEW] [backend/agent/nodes/finetune_advisor.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/nodes/finetune_advisor.py)
Queries MLflow, Bayesian-style reasoning, suggests untried changes.

#### [NEW] [backend/agent/nodes/general_responder.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/nodes/general_responder.py)
Free-form ML Q&A.

---

#### [NEW] [backend/agent/tools/data_tools.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/tools/data_tools.py)
`analyze_dataset` — download from S3, pandas profiling → DatasetProfile.

#### [NEW] [backend/agent/tools/eda_tools.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/tools/eda_tools.py)
`run_eda` — execute Plotly code in Celery sandbox → chart JSON.

#### [NEW] [backend/agent/tools/code_tools.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/tools/code_tools.py)
`generate_training_code` (LLM), `execute_code` (Celery dispatch).

#### [NEW] [backend/agent/tools/mlflow_tools.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/tools/mlflow_tools.py)
`log_to_mlflow`, `query_results`.

---

#### [NEW] [backend/agent/serializers.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/serializers.py)
`ChatMessageSerializer`, `AgentResponseSerializer`, `ConversationSerializer`.

#### [NEW] [backend/agent/views.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/views.py)
`ChatView` (APIView):
- `POST /api/agent/chat/` — load/create AgentConversation, invoke LangGraph graph, persist state, return response.
`ConversationHistoryView`:
- `GET /api/agent/history/{project_id}/` — return messages.
- `DELETE /api/agent/history/{project_id}/` — clear and reset.

#### [NEW] [backend/agent/services.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/services.py)
`AgentService`: compile graph, manage state persistence, serialize/deserialize `AgentState` to/from `AgentConversation.agent_state` JSONField.

#### [NEW] [backend/agent/urls.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/agent/urls.py)
`chat/`, `history/<uuid:project_id>/`.

---

### Phase 4: Frontend — Chat-Driven UI

---

#### [NEW] [frontend/src/stores/projectStore.js](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/stores/projectStore.js)
Zustand: projects list, active project, CRUD actions.

#### [NEW] [frontend/src/stores/datasetStore.js](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/stores/datasetStore.js)
Zustand: dataset metadata, preview, upload state.

#### [NEW] [frontend/src/stores/agentStore.js](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/stores/agentStore.js)
Zustand: chat messages, agent state (charts, code, suggestions), sendMessage action.

#### [NEW] [frontend/src/stores/trainingStore.js](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/stores/trainingStore.js)
Zustand: training runs, progress polling (2s), results, comparison.

---

#### [NEW] [frontend/src/api/client.js](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/api/client.js)
Axios instance. JWT interceptor (auto-attach, auto-refresh on 401).

#### [NEW] [frontend/src/api/endpoints.js](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/api/endpoints.js)
`login()`, `register()`, `listProjects()`, `uploadDataset()`, `sendChatMessage()`, `startTraining()`, `getTaskStatus()`, `compareRuns()`, `downloadModel()`.

---

#### [NEW] [frontend/src/pages/LoginPage.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/pages/LoginPage.jsx)
Login/register. Dark glassmorphism card. JWT in localStorage.

#### [NEW] [frontend/src/pages/DashboardPage.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/pages/DashboardPage.jsx)
Project list + create button. Cards with name, dataset count, last status.

#### [NEW] [frontend/src/pages/ProjectView.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/pages/ProjectView.jsx)
Main workspace: left sidebar (Data Explorer), center (Chat Panel), right (Code Viewer / Charts / Progress / Results — context-dependent).

#### [NEW] [frontend/src/pages/SettingsPage.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/pages/SettingsPage.jsx)
User preferences, LLM config.

---

#### [NEW] [frontend/src/components/ChatPanel.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/components/ChatPanel.jsx)
Agent conversation UI: message bubbles, input, send, auto-scroll, typing indicator.

#### [NEW] [frontend/src/components/CodeViewer.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/components/CodeViewer.jsx)
Syntax-highlighted code. "Approve & Run" + "Request Changes" buttons. Line numbers, copy button.

#### [NEW] [frontend/src/components/ChartRenderer.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/components/ChartRenderer.jsx)
Plotly.js wrapper. Renders agent chart JSON specs. Dark theme.

#### [NEW] [frontend/src/components/ProgressTracker.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/components/ProgressTracker.jsx)
Polls `/api/tasks/{id}/status/` every 2s. Progress bar, stage, metrics, cancel.

#### [NEW] [frontend/src/components/ResultsPanel.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/components/ResultsPanel.jsx)
Metrics comparison table. Plotly charts (ROC, confusion matrix, feature importance).

#### [NEW] [frontend/src/components/FileUploader.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/components/FileUploader.jsx)
Drag-drop CSV. 500MB limit. Progress bar.

#### [NEW] [frontend/src/components/DataPreview.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/components/DataPreview.jsx)
Table, column badges, row/column count.

---

### Phase 5: Training Execution

---

#### [NEW] [backend/training/sandbox/__init__.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/training/sandbox/__init__.py)
Package init.

#### [NEW] [backend/training/sandbox/executor.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/training/sandbox/executor.py)
9-layer sandbox: package whitelist, AST import restriction, Popen + setrlimit, RLIMIT_AS=16GB, RLIMIT_CPU, wall-clock timeout, network isolation, filesystem isolation, output sanitization (1MB cap).

#### [NEW] [backend/training/sandbox/security.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/training/sandbox/security.py)
`WHITELISTED_PACKAGES`, `BLOCKED_IMPORTS`, `validate_code_ast()`, `check_dangerous_patterns()`.

---

#### [NEW] [backend/training/tasks.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/training/tasks.py)
Celery tasks (auto-discovered by Django):
- `train_model` (queue: training, timeout: 6h): download dataset from S3, execute in sandbox, update Redis progress (`task:{task_id}:progress`), log to MLflow, upload model to S3, update TrainingRun (status, metrics, model_s3_path, duration). Tag fine-tuning lineage via `parent_run`.
- `run_eda` (queue: eda, timeout: 10min): execute Plotly code in sandbox, save chart specs to S3.
- `cleanup_artifacts` (queue: default, periodic via Beat): remove expired temp files.

---

#### [NEW] [backend/training/serializers.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/training/serializers.py)
`TrainingRunSerializer`, `TrainingStartSerializer`, `TrainingProgressSerializer`, `TrainingResultSerializer`, `MLModelSerializer`, `ModelComparisonSerializer`.

#### [NEW] [backend/training/views.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/training/views.py)
- `TrainingStartView` — `POST /api/training/start/`: validate code, queue Celery task, create TrainingRun.
- `TrainingStopView` — `POST /api/training/{id}/stop/`: revoke Celery task.
- `TrainingStatusView` — `GET /api/training/{id}/status/`: read Redis progress.
- `TrainingResultView` — `GET /api/training/{id}/results/`: return metrics + model path.
- `TrainingCodeView` — `GET /api/training/{id}/code/`: return generated code.
- `TrainingLogView` — `GET /api/training/{id}/logs/`: stream stdout/stderr.
- `TaskStatusView` — `GET /api/tasks/{task_id}/status/`: Redis poll.
- `MLModelViewSet` — CRUD + `promote` + `download` actions.

#### [NEW] [backend/training/urls.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/training/urls.py)
URL patterns for all training + model + task endpoints.

---

#### [NEW] [backend/experiments/serializers.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/experiments/serializers.py)
`ExperimentSerializer`, `RunComparisonSerializer`, `ExportSerializer`.

#### [NEW] [backend/experiments/views.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/experiments/views.py)
`ExperimentViewSet`: list, runs, compare (accepts run IDs, returns side-by-side metrics + Plotly chart configs), export as CSV.

#### [NEW] [backend/experiments/urls.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/experiments/urls.py)
DRF router + custom actions.

---

### Phase 6: Polish & Testing

---

#### [NEW] [frontend/src/components/LoadingState.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/components/LoadingState.jsx)
Animated shimmer skeleton.

#### [NEW] [frontend/src/components/EmptyState.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/components/EmptyState.jsx)
Empty state with action button.

#### [NEW] [frontend/src/components/ErrorState.jsx](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/frontend/src/components/ErrorState.jsx)
Error display, stack trace toggle, retry.

---

#### [NEW] [backend/tests/](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/tests/)
Test directory.

#### [NEW] [backend/tests/test_agent.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/tests/test_agent.py)
Unit tests: mock LLM, verify state transitions, test intent routing, test guard rails.

#### [NEW] [backend/tests/test_sandbox.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/tests/test_sandbox.py)
Security tests: blocked imports, timeout, memory limit, whitelisted imports, output sanitization.

#### [NEW] [backend/tests/test_api.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/tests/test_api.py)
Integration tests using Django TestCase + DRF APIClient: auth flow, upload, chat, training, polling, comparison.

#### [NEW] [backend/tests/test_auth.py](file:///Users/abhishekroy/Documents/Gen_AI/mlforge/backend/tests/test_auth.py)
Auth tests: register, login, JWT validation, refresh, logout, expired token.

---

## Verification Plan

### Automated Tests

```bash
# Run all Django tests
cd mlforge/backend && python manage.py test --verbosity=2

# Sandbox security tests (CRITICAL)
cd mlforge/backend && python manage.py test tests.test_sandbox --verbosity=2

# Check migrations
cd mlforge/backend && python manage.py makemigrations --check --dry-run

# Frontend lint
cd mlforge/frontend && npm run lint
```

### Manual Verification

1. **Infrastructure**: `docker compose up -d` → verify all 8 services healthy
2. **Django Admin**: Navigate to `localhost:8000/admin/` → login with superuser → verify all models visible
3. **Auth**: Register, login, verify JWT flow
4. **Data Upload**: Upload Iris CSV → verify S3 storage and preview
5. **Agent Chat**: "Analyze my dataset" → verify data_analyzer response
6. **EDA**: "Show distributions" → verify Plotly charts render
7. **Model Suggestion**: "What models should I try?" → verify ranked list
8. **Code Generation**: "Train a Random Forest" → verify Code Viewer shows code
9. **Human Gate**: Click "Approve & Run" → verify training starts
10. **Progress**: Verify 2s polling shows progress bar
11. **Results**: Verify metrics table + Plotly charts after training
12. **Fine-tuning**: "The model is overfitting" → verify advisor suggestions
13. **Export**: Download model + inference script
14. **MLflow**: Verify experiments and lineage at `localhost:5000`

### Test Datasets

| Dataset | Task | Purpose |
|---------|------|---------|
| Iris (150 rows) | Classification | Smoke test |
| Boston Housing (506 rows) | Regression | Regression validation |
| Airline Passengers (144 rows) | Time Series | Time series validation |
| Titanic (891 rows) | Classification | Missing values, mixed types |
| California Housing (20K rows) | Regression | Larger dataset performance |

---

*Implementation plan aligned with the canonical Architecture Document (Django + DRF version). Ready for review and approval.*
