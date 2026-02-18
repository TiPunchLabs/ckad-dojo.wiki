# Architecture

## Mental Model

```
                          User
                       /        \
                      /          \
              [Python CLI]    [Browser]
              ckad_dojo.py        |
                   |         web/server.py ── index.html + app.js
                   |              |
              subprocess      subprocess
                   |              |
              scripts/ckad-*.sh ◄─┘
                   |
            ┌──────┼──────┐
            │      │      │
         kubectl  helm  docker
            │
      Kubernetes Cluster
```

The project follows a **layered architecture**:

1. **Presentation layer**: Interactive Python CLI or web interface
2. **Orchestration layer**: Bash scripts that execute the exam lifecycle
3. **Infrastructure layer**: kubectl, helm, docker for K8s operations

---

## Main Components

### Python CLI (`ckad_dojo.py`)

Main entry point. Provides an interactive menu and subcommands (`exam start`, `score`, `cleanup`, `list`, `info`, `status`, `completion`).

It acts as a **lightweight orchestrator**: it contains no business logic but delegates all operations to Bash scripts via `subprocess.run()`.

```
ckad_dojo.py
  ├── Interactive menu (no-argument mode)
  ├── argparse subcommands + argcomplete
  └── run_script() ──> scripts/ckad-*.sh
```

### Web Server (`web/server.py`)

Python standard library HTTP server (`http.server`) with no external framework. Launched by `ckad-exam.sh` in web mode. Listens on `localhost:9090`.

**Responsibilities**:

- Serves static files (`index.html`, `app.js`, `style.css`)
- Exposes a JSON REST API for the frontend
- Manages the exam timer in memory
- Runs scoring and cleanup via subprocess

**Main API endpoints**:

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/exams` | List available exams |
| GET | `/api/exam/{id}/questions` | Questions parsed from `questions.md` |
| GET | `/api/exam/{id}/config` | Exam configuration |
| GET | `/api/exam/{id}/solutions` | Solutions (post-exam) |
| GET | `/api/timer` | Timer state |
| GET | `/api/terminal/status` | Terminal (ttyd) status |
| GET | `/api/flags` | Flagged questions |
| POST | `/api/timer/start` | Start timer for an exam |
| POST | `/api/timer/stop` | Stop timer |
| POST | `/api/timer/pause` | Toggle pause |
| POST | `/api/score` | Stop timer + run scoring |
| POST | `/api/cleanup` | Run cleanup script |
| POST | `/api/flag` | Toggle flag on a question |
| POST | `/api/shutdown` | Graceful server shutdown |

### Frontend (`web/`)

Vanilla JavaScript application (ES6+) with no framework.

- **Markdown rendering**: `marked.js` + `highlight.js` for questions and solutions
- **Icons**: Lucide
- **Interface**: question panel (left) + embedded ttyd terminal (right, iframe)
- **Features**: question navigation, timer with pause, flags, dark/light theme, keyboard shortcuts, score modal with per-criteria details

### Bash Scripts (`scripts/`)

Operational core of the project. Four main scripts + shared libraries:

```
scripts/
  ├── ckad-setup.sh          # K8s environment preparation
  ├── ckad-exam.sh           # Exam launcher (web or terminal)
  ├── ckad-score.sh          # Answer evaluation
  ├── ckad-cleanup.sh        # Environment cleanup
  └── lib/
      ├── common.sh          # Utilities (colors, kubectl helpers, ttyd, state)
      ├── setup-functions.sh # Setup and cleanup functions
      ├── timer.sh           # File-based timer (PID, state, countdown)
      └── banner.sh          # ASCII banner for the terminal
```

---

## Exam Lifecycle

```
 1. SETUP                2. EXAM                 3. SCORE               4. CLEANUP
 ckad-setup.sh           ckad-exam.sh            ckad-score.sh          ckad-cleanup.sh
 ┌──────────────┐        ┌──────────────┐        ┌──────────────┐       ┌──────────────┐
 │ Create NS    │        │ Start ttyd   │        │ Load         │       │ Stop timer   │
 │ Deploy       │───────>│ Start        │───────>│  scoring-    │──────>│ Uninstall    │
 │  manifests   │        │  server.py   │        │  functions   │       │  Helm        │
 │ Copy         │        │ Open         │        │ Evaluate     │       │ Delete NS    │
 │  templates   │        │  browser     │        │  score_q1()  │       │ Delete PV    │
 │ Registry     │        │              │        │  ...         │       │ Remove       │
 │ Helm charts  │        │              │        │  score_qN()  │       │  registry    │
 │ Post-setup   │        │              │        │ Display      │       │ Clean up     │
 │              │        │              │        │  results     │       │  Docker      │
 └──────────────┘        └──────────────┘        └──────────────┘       └──────────────┘
        │                                                                       │
        └── State saved in /tmp/ckad-dojo/active-exam.state ────────────────────┘
```

---

## Exam Structure

Each exam is a self-contained directory under `exams/{exam-id}/`:

```
exams/ckad-simulation1/
  ├── exam.conf              # Configuration (duration, points, namespaces, options)
  ├── questions.md           # Questions in Markdown with metadata table
  ├── solutions.md           # Solutions for post-exam review
  ├── scoring-functions.sh   # Bash functions: score_q1(), score_q2(), ...
  ├── manifests/
  │   └── setup/
  │       ├── namespaces.yaml    # Namespace definitions
  │       └── *.yaml             # Pre-existing K8s resources
  └── templates/
      ├── q01-file.yaml          # Files copied to exam/course/N/
      └── q11-image/             # Directories (Dockerfile, etc.)
```

**Key `exam.conf` variables**:

| Variable | Description |
|----------|-------------|
| `EXAM_NAME` | Display name |
| `EXAM_DURATION` | Duration in minutes |
| `TOTAL_QUESTIONS` / `TOTAL_POINTS` | Exam dimensions |
| `PASSING_PERCENTAGE` | Pass threshold (default 66%) |
| `EXAM_NAMESPACES=()` | Array of namespaces to create |
| `HELM_RELEASES=()` | Helm releases to install |
| `ALLOW_TIMER_PAUSE` | Allow timer pause |
| `ALLOW_HINTS` | Allow hints |
| `DOJO_NAME` / `DOJO_EMOJI` | Dojo thematic identity |

---

## Tech Stack

| Technology | Usage |
|------------|-------|
| Bash 4.0+ | Scripts (setup, exam, scoring, cleanup) |
| Python 3.10+ | Web server (stdlib only), CLI |
| JavaScript ES6+ | Frontend (vanilla, no framework) |
| kubectl | Kubernetes operations |
| helm 3.x | Helm chart management |
| docker | Local registry (`localhost:5000`) |
| ttyd | Embedded web terminal (iframe on port 7681) |
| uv | Python package manager and runner |
| marked.js | Markdown rendering |
| highlight.js | Code syntax highlighting |
| Lucide | Icons |

---

## External Integrations

| Tool | Role |
|------|------|
| **kubectl** | Setup (create/apply), scoring (get/describe), cleanup (delete) |
| **helm** | Install releases for Helm-related questions |
| **docker** | `registry:2` on `localhost:5000` for build/push questions |
| **ttyd** | Embedded terminal in the web interface via iframe |
| **uv** | Runs the server, tests, and linting |
