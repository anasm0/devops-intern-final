# DevOps Intern Final Assessment

[![DevOps CI](https://github.com/anasm0/devops-intern-final/actions/workflows/ci.yml/badge.svg)](https://github.com/anasm0/devops-intern-final/actions/workflows/ci.yml)

**Name:** Muhammad Anas Farooq  
**Date:** 05 August 2026

---

# Project Overview

This repository demonstrates a basic DevOps workflow using open-source tools. It includes Git & GitHub, Linux scripting, Docker containerization, GitHub Actions for CI, Nomad job deployment, and Grafana Loki monitoring.

---

# Project Structure

```
devops-intern-final/
│
├── hello.py
├── Dockerfile
├── README.md
│
├── scripts/
│   └── sysinfo.sh
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── nomad/
│   └── hello.nomad
│
├── monitoring/
│   └── loki_setup.txt
│
└── screenshots/
    ├── docker-build.png
    ├── docker-run.png
    └── github-actions.png
```

---

# Step 1 - Git & GitHub

A public GitHub repository was created and initialized.

A simple Python program (`hello.py`) prints:

```
Hello, DevOps!
```

Run:

```bash
python hello.py
```

---

# Step 2 - Linux Scripting

The Linux shell script (`scripts/sysinfo.sh`) displays:

- Current User
- Current Date
- Disk Usage

Run:

```bash
chmod +x scripts/sysinfo.sh
./scripts/sysinfo.sh
```

---

# Step 3 - Docker

The application is containerized using Docker.

### Build Docker Image

```bash
docker build -t hello-devops .
```

### Run Container

```bash
docker run --rm hello-devops
```

Expected Output:

```
Hello, DevOps!
```

---

# Step 4 - GitHub Actions (CI/CD)

A GitHub Actions workflow automatically runs:

```
python hello.py
```

every time code is pushed to the **main** branch.

Workflow file:

```
.github/workflows/ci.yml
```

---

# Step 5 - Nomad Deployment

Nomad job file:

```
nomad/hello.nomad
```

Run:

```bash
nomad job run nomad/hello.nomad
```

---

# Step 6 - Monitoring (Grafana Loki)

Monitoring notes are available in:

```
monitoring/loki_setup.txt
```

Example:

```bash
docker run -d --name loki -p 3100:3100 grafana/loki
```

View logs:

```bash
docker logs loki
```

---

# Technologies Used

- Git
- GitHub
- Linux
- Bash
- Python
- Docker
- GitHub Actions
- Nomad
- Grafana Loki

---

# Repository

GitHub Repository:

https://github.com/anasm0/devops-intern-final

---

# Screenshots

## Docker Build

![Docker Build](screenshots/docker-build.png)

## Docker Run

![Docker Run](screenshots/docker-run.png)

## GitHub Actions

![GitHub Actions](screenshots/github-actions.png)

---

# Author

**Muhammad Anas Farooq**

DevOps Intern Assessment