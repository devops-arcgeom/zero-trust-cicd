<div align="right">
  🌍 <b>English</b> &nbsp;|&nbsp; <a href="README.ru.md"><b>Русский</b></a>
</div>

<div align="left">
  ⬅️ Back to <a href="https://github.com/devops-arcgeom/devops-portfolio#track-c"><b>DevOps Portfolio</b></a> &nbsp;·&nbsp; <b>Topic:</b> delivery &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/helm-platform-charts"><b>helm-platform-charts</b></a> &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/gitops-flux-canary"><b>gitops-flux-canary</b></a>
</div>

<div align="center">

# Zero-Trust CI/CD &amp; Remote BuildKit

### Build Once. Scan Everything. Zero GitOps Write Keys.

**Hardened 4-stage GitLab CI pipeline running unprivileged job pods against an isolated BuildKit daemon.**

<br />

[![Speed](https://img.shields.io/badge/BUILDS-~60%25%20FASTER-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)](#overview)
[![Runners](https://img.shields.io/badge/PRIVILEGED%20JOBS-0%20PODS-2496ED?style=for-the-badge&logo=docker&logoColor=white)](#security)
[![Zero Trust](https://img.shields.io/badge/GITOPS%20WRITE%20KEYS-0%20IN%20CI-10B981?style=for-the-badge)](#overview)
[![Trivy](https://img.shields.io/badge/SCAN-TRIVY%20CVE-1904DA?style=for-the-badge)](#features)

<p>
  <a href="#overview">💎 <b>Overview</b></a> &nbsp;·&nbsp;
  <a href="#features">✨ <b>Features</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works">⚡ <b>How It Works</b></a> &nbsp;·&nbsp;
  <a href="#security">🛡️ <b>Security</b></a> &nbsp;·&nbsp;
  <a href="#deploy">🚀 <b>Quick Start</b></a> &nbsp;·&nbsp;
  <a href="#files">📚 <b>Files</b></a> &nbsp;·&nbsp;
  <a href="#faq">❓ <b>FAQ</b></a>
</p>

<p>
  <a href="#deploy"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20QUICK%20START-0066FF?style=for-the-badge" alt="Quick Start" /></a>
  <a href="pipeline/.gitlab-ci.yml"><img src="https://img.shields.io/badge/INSPECT%20PIPELINE-181717?style=for-the-badge&logo=gitlab&logoColor=white" alt="Inspect Pipeline" /></a>
  <a href="https://github.com/devops-arcgeom/devops-portfolio#projects"><img src="https://img.shields.io/badge/%E2%AC%85%20ALL%20REPOS-10B981?style=for-the-badge" alt="All Repos" /></a>
</p>

</div>

---

<a id="overview"></a>
## 💎 Overview &amp; Measured Impact

Separates **artifact creation (CI)** from **cluster deployment (GitOps)**. Every image and OCI Helm chart is built once, scanned by Trivy, and promoted across environments without rebuilding.

| Challenge | Before | **After (Measured Impact)** |
| :--- | :--- | :--- |
| **Slow Monolithic Runs** | Every edit runs full build + tests | **~60% faster builds** via BuildKit cache &amp; path-scoped DAG |
| **Over-Privileged CI** | CI holds SSH keys to prod GitOps repo | **0 GitOps write keys** — CI publishes artifacts only |
| **Privileged Job Pods** | Docker-in-Docker exposes host nodes | **0 privileged job pods** — isolated remote BuildKit |
| **Rebuild Drift** | Separate builds for dev, stage, prod | **1x immutable build** promoted across all environments |

> 🚀 Topic: **delivery** — feeds directly into **[gitops-flux-canary →](https://github.com/devops-arcgeom/gitops-flux-canary)**.

---

<a id="features"></a>
## ✨ Key Features

<table>
<tr>
<td valign="top" width="50%">

### ⚡ Fast Supply Chain
* **4 reusable templates** for Go tests, BuildKit, Trivy, and OCI Helm publish
* **MR dry-run builds** verify Dockerfile without polluting registries
* **Persistent cache PVC** with automatic garbage collection cap

</td>
<td valign="top" width="50%">

### 🔐 Hardened Runtime
* **Static Go binary** (CGO disabled, embedded tzdata) running as UID 10001
* **Trivy CVE gate** checking HIGH and CRITICAL vulnerabilities
* **Vault + ESO v1** mounting read-only registry credentials into runners

</td>
</tr>
</table>

---

<a id="how-it-works"></a>
## ⚡ How It Works

1. **Trigger path-scoped tests** — runs Go checks or Helm lint only for changed files.
2. **Build once via remote BuildKit** — unprivileged client delegates compilation to buildkitd on port 1234.
3. **Scan with Trivy** — inspects compiled image for unpatched HIGH/CRITICAL vulnerabilities.
4. **Publish immutable OCI chart** — pushes matching SemVer chart for FluxCD to reconcile.

```mermaid
flowchart LR
    GIT["MR / main / Tag"] --> TEST["1 · test\nGo + Helm Lint"] --> BUILD["2 · build\nRemote BuildKit"] --> SCAN["3 · scan\nTrivy CVE"] --> PUB["4 · publish-chart\nOCI Helm Registry"]
```

---

<a id="security"></a>
## 🛡️ Security &amp; Reliability

<table>
<tr>
<td valign="top" width="50%">

### 🚫 Zero GitOps Write Access
Compromised CI jobs cannot modify production manifests or bypass PR review.

</td>
<td valign="top" width="50%">

### 🔒 NetworkPolicy Isolation
BuildKit port 1234 accepts connections strictly from the ci-runner namespace.

</td>
</tr>
<tr>
<td valign="top" width="50%">

### 👤 Non-Privileged Job Pods
Runner pods execute without privileged kernel capabilities.

</td>
<td valign="top" width="50%">

### 🧱 Immutable Static Image
ALLOW_ONCE tags, non-root UID 10001, and zero runtime package installs.

</td>
</tr>
</table>

---

<a id="deploy"></a>
## 🚀 Quick Start

| Step | Component | Key Check |
| :-: | :--- | :--- |
| **1** | manifests/buildkitd.yaml | buildctl debug workers lists linux/amd64 |
| **2** | manifests/runner-values.yaml | Runner online with tag k8s-runner |
| **3** | pipeline/.gitlab-ci.yml | Path-scoped DAG passes on MR &amp; main |

<details>
<summary>📋 <b>View Deployment Commands</b></summary>

```console
kubectl apply -f manifests/buildkitd.yaml
kubectl -n buildkit rollout status deploy/buildkitd --timeout=180s
helm repo add gitlab https://charts.gitlab.io
helm upgrade --install ci-runner gitlab/gitlab-runner \
  --namespace ci-runner --create-namespace \
  -f manifests/runner-values.yaml --wait
```

</details>

---

<a id="files"></a>
## 🏗️ Tech Stack &amp; Key Files

<div align="center">
  <img src="https://skillicons.dev/icons?i=gitlab,docker,kubernetes,go" alt="GitLab CI, Docker, Kubernetes, Go" />
</div>

<br />

| File | Purpose |
| :--- | :--- |
| **[pipeline/.gitlab-ci.yml](pipeline/.gitlab-ci.yml)** | 4-stage Zero-Trust DAG pipeline |
| **[pipeline/templates/buildkit.gitlab-ci.yml](pipeline/templates/buildkit.gitlab-ci.yml)** | Remote BuildKit client template |
| **[pipeline/templates/trivy.gitlab-ci.yml](pipeline/templates/trivy.gitlab-ci.yml)** | Trivy vulnerability scan template |
| **[docker/Dockerfile](docker/Dockerfile)** | Hardened static multi-stage Go build |
| **[manifests/buildkitd.yaml](manifests/buildkitd.yaml)** | Isolated daemon, PVC, ESO &amp; NetworkPolicy |
| **[manifests/runner-values.yaml](manifests/runner-values.yaml)** | Unprivileged runner Helm values |

<details>
<summary>📂 <b>View Directory Tree</b></summary>

```text
zero-trust-cicd/
├── docker/     # Hardened multi-stage Dockerfile
├── manifests/  # buildkitd.yaml, runner-values.yaml
├── pipeline/   # .gitlab-ci.yml + templates (go, buildkit, trivy, helm-oci)
├── .gitignore
├── LICENSE
├── README.md
└── README.ru.md
```

</details>

---

<a id="faq"></a>
## ❓ Quick FAQ

<details>
<summary><b>Why not deploy directly from GitLab CI?</b></summary>

Direct push deploys grant CI cluster-admin access and cause drift. Publishing OCI artifacts lets FluxCD enforce least privilege and self-healing reconciliation.

</details>

<details>
<summary><b>How is BuildKit disk usage kept bounded?</b></summary>

Built-in garbage collection caps cache growth automatically on the persistent PVC.

</details>

---

<div align="center">

<p>
  <a href="https://github.com/devops-arcgeom/devops-portfolio#track-c">🏠 <b>Back to Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/helm-platform-charts"><b>helm-platform-charts</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/gitops-flux-canary"><b>gitops-flux-canary</b></a> &nbsp;·&nbsp;
  <a href="#deploy">quick start</a> &nbsp;·&nbsp;
  <a href="#security">security</a> &nbsp;·&nbsp;
  <a href="#faq">faq</a>
</p>

<p><b>Part of the <a href="https://github.com/devops-arcgeom/devops-portfolio">DevOps Portfolio</a> — Topic: delivery.</b></p>

<p><sub>#CICD &nbsp;·&nbsp; #GitLabCI &nbsp;·&nbsp; #BuildKit &nbsp;·&nbsp; #Trivy &nbsp;·&nbsp; #ZeroTrust</sub></p>

</div>
