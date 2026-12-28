<div align="center">

# ♻️ FinTech Reusable GitHub Actions Workflows

### One enterprise pipeline standard for every microservice — build, scan, image, deploy — written once, reused everywhere.

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-reusable-2088FF?style=for-the-badge&logo=githubactions) ![Trivy](https://img.shields.io/badge/Trivy-scanning-1904DA?style=for-the-badge) ![SonarCloud](https://img.shields.io/badge/SonarCloud-quality-F3702A?style=for-the-badge&logo=sonarcloud) ![OIDC](https://img.shields.io/badge/OIDC-AWS%20auth-FF9900?style=for-the-badge&logo=amazonaws)

</div>

---

## 📖 Overview

This repo is the pipeline platform for the whole FinTech project. Instead of copy-pasting CI YAML into every service, each microservice repo contains a tiny caller workflow that invokes these reusable workflows. Fix a pipeline once here, and every service inherits the improvement instantly.

## 🏗️ Architecture

![Architecture](docs/diagrams/reusable-workflow-library.svg)

## 🔄 How It Works

1. A service repo's caller workflow invokes `go-build`, `node-build` or `java-build` with its SonarCloud project inputs.
2. Build job runs Gitleaks, unit tests with coverage, dependency/vulnerability scans, Trivy filesystem scan and SonarCloud analysis.
3. `container-image` builds the Docker image, scans it with Trivy, pushes to ECR via OIDC, and uploads reports to S3.
4. Image tags are derived automatically: `fb-<run>-<sha>` for feature builds, `rel-` for releases.
5. `cd-repo-trigger` dispatches `deploy.yml` in the service's CD repo with registry, repo, tag and target environment.
6. Argo CD takes it from there — GitOps sync and blue-green rollout.

## 🧰 Tech Stack

| Component | Technology |
|---|---|
| go-build.yaml | Go build/test/coverage, govulncheck |
| node-build.yaml | npm ci, tests, audit, coverage |
| java-build.yaml | Maven build/test/coverage |
| container-image.yaml | Docker, Trivy image scan, ECR, S3 reports |
| cd-repo-trigger.yaml | Dispatch CD repo deploy workflow |

## 📁 Repository Structure

```text
.github/workflows/
  go-build.yaml
  node-build.yaml
  java-build.yaml
  container-image.yaml
  cd-repo-trigger.yaml
```

## ⚙️ Environments & Configuration

| Item | Value | Notes |
|---|---|---|
| `SONARCLOUD` | secret | SonarCloud token |
| `AWS_OIDC_ROLE_ARN` | secret | OIDC role for ECR push |
| `GH_PAT` | secret | Token to dispatch CD workflows |
| `build / build` | required check | Branch protection status check |

## 🚀 CI/CD & GitOps Flow

![Flow](docs/diagrams/pipeline-chain.svg)

Caller workflows keep job conditions consistent across services: build runs on open PRs (so required checks report), while image-build and deploy run only on feature pushes, manual runs, or merged PRs.

## 🔐 Security

Gitleaks on every build, Trivy filesystem + image scanning, SonarCloud quality gates, OIDC short-lived AWS credentials — no long-lived access keys in CI.

## 📊 Observability

Build reports uploaded as artifacts and to S3 (`fintech-cicd-reports-bucket`), coverage tracked in SonarCloud.

## 🏁 Getting Started

```bash
uses: muntaha747/FinTech-Github-Actions-Workflows-Reuseables/.github/workflows/go-build.yaml@main
```

## 🏆 Project Highlights

- ⭐ DRY pipelines — one standard, every service
- ⭐ Security gates built in, not bolted on
- ⭐ OIDC authentication, zero static AWS keys
- ⭐ Consistent image tagging and CD handoff

---

<div align="center">

**Part of the FinTech Enterprise Platform** — microservices, GitOps delivery, and a full Kubernetes platform, built end to end.

</div>
