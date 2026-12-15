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

## 4. Python Version Compatibility Research

I selected Python 3.12 after checking the official compatibility
documentation for the two main tools planned for this project.

- Apache Airflow 3.4.1 tests Python 3.11, 3.12, 3.13 and 3.14.
- dbt Core v1.13 supports Python 3.11, 3.12, 3.13 and 3.14.
- Older dbt releases have narrower compatibility. For example,
  dbt v1.10 supports Python 3.12, while Python 3.13 support is
  limited to the PostgreSQL adapter.

Python 3.12 is therefore a conservative choice with broad compatibility
across the planned tools. Adapter-specific compatibility must still
be checked before installing individual dbt adapters.

References:
- Airflow prerequisites:
  https://airflow.apache.org/docs/apache-airflow/stable/installation/prerequisites.html
- dbt Python compatibility:
  https://docs.getdbt.com/faqs/Core/install-python-compatibility

## 5. Docker Verification

Docker Desktop was installed on Windows, with WSL integration enabled for Ubuntu.

Verification commands: `docker --version`, `docker compose version`, `docker run hello-world`

The `hello-world` test completed successfully without requiring sudo.

## 6. Environment Questions

### Why pin a Python version for a project?

Pinning the Python interpreter prevents unexpected changes in the
runtime between development environments. For example, Python 3.12
removed the `distutils` module from the standard library, so code
depending on it can break when moving from Python 3.11 to Python 3.12.

Pinning the interpreter is different from pinning dependencies:
the Python pin selects the runtime version, while dependency
pinning controls the versions of external packages installed
in that runtime.


### What does running a small test container prove about Docker, and what does it not prove?

Running `docker run hello-world` proves that the Docker client
can communicate with the Docker daemon, download images, create
containers, and execute programs inside them.

However, it does not prove that my own application works correctly
inside Docker, or that its dependencies, networking, and other
services are properly configured.

It also does not test whether files can be correctly mounted
from the host into a container (bind mounts), or whether container
ports can be published and accessed from the host.

## Environment Verification Output

```text
Python 3.12.16
uv 0.13.15 (x86_64-unknown-linux-gnu)
Docker version 29.10.1, build c48360f
Docker Compose version v5.8.1
```
