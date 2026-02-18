# Scoring

## How It Works

ckad-dojo includes an automated scoring system that evaluates your Kubernetes resources against predefined criteria. Scoring is performed by running `kubectl` commands to inspect the actual state of resources in your cluster.

### Scoring Flow

```
scoring-functions.sh                    web/server.py
┌─────────────────────┐                ┌──────────────────────┐
│ score_q1() {        │   stdout       │ run_scoring_script() │
│   # kubectl checks  │ ──────────────>│   parse output:      │
│   echo "2/3"        │                │   - regex Q(\d+)     │
│   echo "DETAILS:..."│                │   - regex TOTAL      │
│ }                   │                │   - parse DETAILS:   │
│ }                   │                │   return JSON        │
└─────────────────────┘                └──────────────────────┘
```

Each exam has its own `scoring-functions.sh` file containing one function per question (`score_q1()`, `score_q2()`, etc.). These functions:

1. **Inspect K8s resources** using `kubectl get`, `kubectl describe`, and helper functions
2. **Check each criterion** (e.g., "Pod exists", "Image is correct", "Replicas count matches")
3. **Print pass/fail markers** per criterion (checkmark or cross)
4. **Output score** in the format `score/max_points`
5. **Output details** in the format `DETAILS:item1. item2. item3.`

---

## Running the Scorer

### From the Web Interface

Click the **"Stop Exam"** button in the web UI. This stops the timer and automatically runs the scoring script. Results are displayed in a modal with:

- Overall percentage and pass/fail status
- Per-question score breakdown
- Expandable criteria details for each question

### From the CLI

```bash
# Score the default exam
uv run ckad-dojo score

# Score a specific exam
uv run ckad-dojo score -e ckad-simulation2
```

### Using Bash Scripts Directly

```bash
# Score all questions
./scripts/ckad-score.sh -e ckad-simulation1

# Score a specific question
./scripts/ckad-score.sh -e ckad-simulation1 -q 5

# Show summary only (no per-criteria details)
./scripts/ckad-score.sh -e ckad-simulation1 -s
```

---

## Understanding Results

### Score Output

```
═══════════════════════════════════════════════════════════════════
                           SCORE SUMMARY
═══════════════════════════════════════════════════════════════════

Question Score        Topic
-------- --------     -----------------------------
Q1       1/1          API Resources
Q2       6/6          Deployment Recreate Strategy
Q3       4/6          Job with Timeout
...

═══════════════════════════════════════════════════════════════════

TOTAL SCORE: 87 / 112 (78%)

PASS - Congratulations!
```

### Pass/Fail Thresholds

| Score Range | Status | Message |
|-------------|--------|---------|
| >= 66% | **PASS** | Congratulations! |
| 50-65% | **CLOSE** | Keep practicing! |
| < 50% | **NEEDS IMPROVEMENT** | Review the topics above |

The passing threshold is **66%** for all dojos, matching the approximate CKAD exam threshold.

---

## Types of Validation Criteria

The scoring functions check various aspects of Kubernetes resources:

| Criteria Type | What It Checks | Example |
|---------------|---------------|---------|
| **Resource existence** | Does the resource exist in the right namespace? | Pod `nginx` in namespace `phoenix` |
| **Image** | Correct container image and tag | `nginx:1.21` |
| **Replicas** | Deployment replica count | 3 replicas |
| **Strategy** | Deployment strategy type | `Recreate` or `RollingUpdate` |
| **Labels/Annotations** | Correct labels or annotations | `app=web` |
| **Container config** | Env vars, volume mounts, ports | `ENV_VAR=value` |
| **Probes** | Readiness/liveness probe configuration | HTTP probe on port 80 |
| **Resources** | CPU/memory requests and limits | `requests.cpu=100m` |
| **Service** | Service type, ports, selectors | NodePort on port 30080 |
| **NetworkPolicy** | Ingress/egress rules | Allow from namespace X |
| **Storage** | PV, PVC, StorageClass configuration | 1Gi PVC bound to PV |
| **File output** | Files saved in exam directory | `exam/course/2/file.yaml` |
| **Helm** | Helm release existence and values | Release `phoenix-web` installed |

---

## Scoring Helper Functions

The scoring functions use helper utilities from `scripts/lib/common.sh`:

| Helper | Purpose |
|--------|---------|
| `resource_exists <type> <name> <namespace>` | Check if a K8s resource exists |
| `get_resource_field <type> <name> <namespace> <jsonpath>` | Get a field value |
| `check_criterion <description> <true\|false>` | Print pass/fail and return status |
| `namespace_exists <name>` | Check namespace exists |
| `docker_container_running <name>` | Check Docker container status |

---

## Solutions

After scoring, you can view detailed solutions for each question:

- **Web UI**: Click "View Solutions" in the score modal to browse solutions with syntax-highlighted code blocks
- **File**: Solutions are in `exams/{exam-id}/solutions.md`

Solutions include step-by-step `kubectl` commands and YAML manifests for each question.

---

## Preview Questions

Some dojos include preview questions (prefixed with `P`) that do not count toward the total score. These are designed to help you get familiar with the exam format before tackling scored questions.
