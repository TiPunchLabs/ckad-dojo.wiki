# Installation

## Prerequisites

### Required Tools

| Tool | Version | Purpose | Installation |
|------|---------|---------|--------------|
| Kubernetes cluster | 1.28+ | kubeadm, minikube, kind, etc. | [kubernetes.io](https://kubernetes.io/docs/setup/) |
| `kubectl` | 1.28+ | Kubernetes CLI | [Install kubectl](https://kubernetes.io/docs/tasks/tools/) |
| `helm` | 3.x | Package manager for K8s | [Install Helm](https://helm.sh/docs/intro/install/) |
| `docker` | 20.x+ | Container runtime | [Install Docker](https://docs.docker.com/engine/install/) |
| `ttyd` | 1.7+ | Embedded web terminal | `apt install ttyd` or [github.com/tsl0922/ttyd](https://github.com/tsl0922/ttyd) |
| `uv` | 0.4+ | Python package manager | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| `bash` | 4.0+ | Script execution | Pre-installed on Linux |

### Verify Prerequisites

```bash
kubectl cluster-info
kubectl version --client
helm version
docker --version
ttyd --version
uv --version
bash --version
```

---

## Installation Options

### Option 1: Global Installation (Recommended)

Install `ckad-dojo` globally so it's available from anywhere:

```bash
# Install from a local clone
git clone https://github.com/TiPunchLabs/ckad-dojo.git
uv tool install ./ckad-dojo

# Or install directly from GitHub
uv tool install git+https://github.com/TiPunchLabs/ckad-dojo.git
```

After installation, `ckad-dojo` is available system-wide:

```bash
ckad-dojo              # Interactive menu
ckad-dojo list         # List exams
ckad-dojo exam start   # Start an exam
```

**Manage the installation:**

```bash
uv tool list                 # List installed tools
uv tool upgrade ckad-dojo    # Upgrade to latest version
uv tool uninstall ckad-dojo  # Remove
```

### Option 2: Run from Repository

Run directly without global installation:

```bash
git clone https://github.com/TiPunchLabs/ckad-dojo.git
cd ckad-dojo
uv run ckad-dojo       # uv handles dependencies automatically
```

### Option 3: Bash Scripts Only

If you prefer not to use Python/uv:

```bash
git clone https://github.com/TiPunchLabs/ckad-dojo.git
cd ckad-dojo
./scripts/ckad-exam.sh   # Direct bash execution
```

---

## Verification

After installation, verify everything works:

```bash
# 1. Check the CLI
uv run ckad-dojo --version

# 2. List available exams
uv run ckad-dojo list

# 3. Check cluster connection
kubectl cluster-info

# 4. Start a practice session
uv run ckad-dojo
```

The web interface should open at `http://localhost:9090`.

---

## Shell Autocompletion

Enable tab completion for commands, options, and exam IDs.

### Bash

```bash
# If installed globally with uv tool install:
eval "$(register-python-argcomplete ckad-dojo)"

# If running with uv run, create a wrapper function:
ckad-dojo() {
    uv run --project /path/to/ckad-dojo ckad-dojo "$@"
}
eval "$(register-python-argcomplete ckad-dojo)"
```

Add the appropriate lines to your `~/.bashrc` and reload: `source ~/.bashrc`.

### Zsh

```bash
mkdir -p ~/.zfunc
echo 'fpath=(~/.zfunc $fpath)' >> ~/.zshrc
echo 'autoload -Uz compinit && compinit' >> ~/.zshrc
uv run ckad-dojo completion zsh > ~/.zfunc/_ckad-dojo
source ~/.zshrc
```

### Fish

```bash
mkdir -p ~/.config/fish/completions
uv run ckad-dojo completion fish > ~/.config/fish/completions/ckad-dojo.fish
```

---

## Troubleshooting

### Web interface not loading

```bash
uv --version                              # Check uv installed
lsof -i :9090                             # Check port availability
./scripts/ckad-exam.sh web --port 8888    # Use alternative port
```

### Q11 registry push fails

The local Docker registry must be configured as an insecure registry:

```bash
# Edit /etc/docker/daemon.json and add:
# { "insecure-registries": ["localhost:5000"] }
# Then restart Docker:
sudo systemctl restart docker
```

### Ingress creation fails with webhook error

If you see `failed calling webhook "validate.nginx.ingress.kubernetes.io"`:

```bash
# Check controller status
kubectl get pods -n ingress-nginx

# Restart the controller
kubectl rollout restart deployment ingress-nginx-controller -n ingress-nginx

# Or install ingress-nginx if missing
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```
