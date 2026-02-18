# Contributing

Contributions to ckad-dojo are welcome! This guide explains how to contribute questions, scoring functions, and code improvements.

## Getting Started

### Development Setup

This project uses [direnv](https://direnv.net/) and [pre-commit](https://pre-commit.com/) for a consistent development environment.

```bash
# 1. Clone the repository
git clone https://github.com/TiPunchLabs/ckad-dojo.git
cd ckad-dojo

# 2. Install direnv (if not already installed)
# Ubuntu/Debian: sudo apt install direnv
# macOS: brew install direnv

# 3. Allow direnv for this project
direnv allow

# 4. Install pre-commit hooks
uv sync --group dev
pre-commit install
pre-commit install --hook-type commit-msg
```

### Pre-commit Hooks

| Hook | Purpose |
|------|---------|
| `shellcheck` | Shell script linting |
| `shfmt` | Shell script formatting |
| `ruff` | Python linting and formatting |
| `mypy` | Python type checking |
| `yamllint` | YAML validation |
| `markdownlint` | Markdown formatting |
| `gitleaks` | Secret detection |
| `commitizen` | Conventional commit messages |
| `check-added-large-files` | Prevents files > 500KB |

---

## How to Add a New Question

Adding a question involves editing 3-4 files in an existing exam directory.

### 1. Add the Question Text

Edit `exams/{exam-id}/questions.md` and add a new question section:

```markdown
## Question N | Topic Name

| | |
|---|---|
| **Points** | 5/112 (4%) |
| **Namespace** | `namespace-name` |
| **Resources** | Pod, Service |
| **File to create** | `exam/course/N/filename.yaml` |

Description of the task...

Create a Pod named `my-pod` in namespace `namespace-name` with image `nginx:1.21`.

> **Hint**: Use `kubectl run` with `--dry-run=client -oyaml`.
```

### 2. Add the Solution

Edit `exams/{exam-id}/solutions.md` and add the corresponding solution:

```markdown
## Question N | Topic Name

### Solution

Description of the approach...

```bash
kubectl run my-pod --image=nginx:1.21 -n namespace-name
```

### 3. Add the Scoring Function

Edit `exams/{exam-id}/scoring-functions.sh` and add a scoring function:

```bash
score_qN() {
    local score=0
    local total=5

    echo "Question N | Topic Name"

    # Check Pod exists
    local pod_exists=$(kubectl get pod my-pod -n namespace-name >/dev/null 2>&1 && echo true || echo false)
    check_criterion "Pod my-pod exists in namespace-name" "$pod_exists" && ((score++))

    # Check image
    local image=$(kubectl get pod my-pod -n namespace-name -o jsonpath='{.spec.containers[0].image}' 2>/dev/null)
    check_criterion "Image is nginx:1.21" "$([ "$image" = "nginx:1.21" ] && echo true || echo false)" && ((score++))

    # ... more checks

    echo "$score/$total"
    echo "DETAILS:Pod my-pod exists. Image is correct."
    return 0
}
```

**Scoring function requirements:**

- Function name must be `score_qN` where N is the question number
- Must output `score/max_points` on a line by itself
- Must output `DETAILS:` followed by per-criterion descriptions
- Use `check_criterion` helper for consistent pass/fail output
- Always `return 0` (non-zero breaks the scoring loop)

### 4. Add Setup Resources (if needed)

If your question requires pre-existing Kubernetes resources:

- Add YAML manifests to `exams/{exam-id}/manifests/setup/`
- Add template files to `exams/{exam-id}/templates/`

### 5. Update exam.conf

Update `TOTAL_QUESTIONS` and `TOTAL_POINTS` in `exams/{exam-id}/exam.conf`.

---

## How to Add a New Exam (Dojo)

1. Create a new directory: `exams/ckad-simulationN/`
2. Copy the structure from an existing exam:
   ```
   exam.conf
   questions.md
   solutions.md
   scoring-functions.sh
   manifests/setup/namespaces.yaml
   templates/
   ```
3. Define unique namespace names in `exam.conf` (themed names are encouraged)
4. Write questions, solutions, and scoring functions
5. Test the full lifecycle: setup → exam → score → cleanup

---

## Naming Conventions

| Item | Convention | Example |
|------|-----------|---------|
| Exam directory | `ckad-simulationN` | `ckad-simulation5` |
| Namespaces | Themed, lowercase | `phoenix`, `ember`, `solar` |
| Scoring function | `score_qN` | `score_q15` |
| Preview question | `score_preview_qN` | `score_preview_q1` |
| Setup manifests | Descriptive YAML | `q02-deployment.yaml` |
| Templates | `qNN-description` | `q11-image/Dockerfile` |

---

## Running Tests

```bash
# Run Bash unit tests
./tests/run-tests.sh

# Run Python unit tests
uv run pytest

# Run all pre-commit checks
pre-commit run --all-files

# Lint Python code
uvx ruff check web/

# Lint shell scripts
shellcheck --severity=warning scripts/*.sh scripts/lib/*.sh
```

---

## Submitting a Pull Request

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Make your changes
4. Test your changes (`./tests/run-tests.sh`)
5. Run pre-commit checks (`pre-commit run --all-files`)
6. Commit with a [conventional message](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, etc.)
7. Open a Pull Request

---

## Reporting Issues

### Bug Reports

[Open a bug report](https://github.com/TiPunchLabs/ckad-dojo/issues/new?template=bug_report.md) with:

- A clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Your environment (OS, kubectl version, etc.)

### Feature Requests

[Create a feature request](https://github.com/TiPunchLabs/ckad-dojo/issues/new?template=feature_request.md) with:

- Description of the proposed feature
- Use case and benefits
- Implementation ideas (optional)

---

## License

All contributions must respect the [CC BY-NC-SA 4.0](https://github.com/TiPunchLabs/ckad-dojo/blob/main/LICENSE) license.
