# Development Environment

**Date:** December 12, 2026

## 1. Operating System

- Host OS: Windows 11
- Development environment: Ubuntu 26.04.1 LTS running through WSL2
- Architecture: x86_64

Verification commands: `uname -a`, `cat /etc/os-release`

## 2. Development Tools

| Tool | Version | Verification command |
|---|---|---|
| System Python | 3.14.4 | `python3 --version` |
| Project Python | 3.12.16 | `python --version` |
| uv | 0.13.15 | `uv --version` |
| Git | 2.53.0 | `git --version` |
| Docker | 29.10.1 | `docker --version` |
| Docker Compose | 5.8.1 | `docker compose version` |
| VS Code CLI | 1.138.0 | `code --version` |

## 3. Python Environment

The system provides Python 3.14.4. Instead of replacing the system interpreter, I installed Python 3.12.16 using uv and created an isolated virtual environment for this project.

Setup commands:

- `uv python install 3.12`
- `uv venv --python 3.12`
- `source .venv/bin/activate`

The project uses the Python interpreter inside `.venv`, while the system Python installation remains unchanged.

Verification commands: `python --version`, `which python`, `python -c "import sys; print(sys.version); print(sys.executable)"`

## 4. Docker Verification

Docker Desktop was installed on Windows, with WSL integration enabled for Ubuntu.

Verification commands: `docker --version`, `docker compose version`, `docker run hello-world`

The `hello-world` test completed successfully without requiring sudo.

## 5. Environment Questions

### Why pin a Python version for a project?

Pinning a Python version ensures consistency and reproducibility across development environments. It prevents unexpected compatibility issues caused by differences between Python versions and helps developers work with the same runtime.

### What does running a small test container prove about Docker, and what does it not prove?

Running `docker run hello-world` proves that the Docker client can communicate with the Docker daemon, download images, create containers, and execute programs inside them.

However, it does not prove that my own application works correctly inside Docker, or that its dependencies, networking, and other services are properly configured.
