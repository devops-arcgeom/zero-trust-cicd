<div align="right">
  🌍 <a href="README.md"><b>English</b></a> &nbsp;|&nbsp; <b>Русский</b>
</div>

<div align="left">
  ⬅️ Назад к <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#track-c"><b>DevOps-портфолио</b></a> &nbsp;·&nbsp; <b>Тег:</b> delivery &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/helm-platform-charts/blob/main/README.ru.md"><b>helm-platform-charts</b></a> &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/gitops-flux-canary/blob/main/README.ru.md"><b>gitops-flux-canary</b></a>
</div>

<div align="center">

# Zero-Trust CI/CD и удалённый BuildKit

### Сборка один раз. Полный скан. Ноль ключей GitOps в CI.

**Защищённый 4-этапный GitLab CI пайплайн с unprivileged job-подами и изолированным демоном BuildKit.**

<br />

[![Speed](https://img.shields.io/badge/СБОРКА-~60%25%20БЫСТРЕЕ-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)](#overview)
[![Runners](https://img.shields.io/badge/PRIVILEGED%20ЗАДАЧИ-0%20ПОДОВ-2496ED?style=for-the-badge&logo=docker&logoColor=white)](#security)
[![Zero Trust](https://img.shields.io/badge/КЛЮЧИ%20GITOPS-0%20В%20CI-10B981?style=for-the-badge)](#overview)
[![Trivy](https://img.shields.io/badge/СКАН-TRIVY%20CVE-1904DA?style=for-the-badge)](#features)

<p>
  <a href="#overview">💎 <b>Обзор</b></a> &nbsp;·&nbsp;
  <a href="#features">✨ <b>Возможности</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works">⚡ <b>Как работает</b></a> &nbsp;·&nbsp;
  <a href="#security">🛡️ <b>Безопасность</b></a> &nbsp;·&nbsp;
  <a href="#deploy">🚀 <b>Запуск</b></a> &nbsp;·&nbsp;
  <a href="#files">📚 <b>Файлы</b></a> &nbsp;·&nbsp;
  <a href="#faq">❓ <b>FAQ</b></a>
</p>

<p>
  <a href="#deploy"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20БЫСТРЫЙ%20СТАРТ-0066FF?style=for-the-badge" alt="Быстрый старт" /></a>
  <a href="pipeline/.gitlab-ci.yml"><img src="https://img.shields.io/badge/СМОТРЕТЬ%20ПАЙПЛАЙН-181717?style=for-the-badge&logo=gitlab&logoColor=white" alt="Смотреть пайплайн" /></a>
  <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#projects"><img src="https://img.shields.io/badge/%E2%AC%85%20ВСЕ%20РЕПО-10B981?style=for-the-badge" alt="Все репо" /></a>
</p>

</div>

---

<a id="overview"></a>
## 💎 Обзор и измеримый эффект

Отделяет **сборку артефактов (CI)** от **деплоя в кластер (GitOps)**. Каждый образ и OCI Helm-чарт собирается один раз, проверяется Trivy и продвигается по окружениям без пересборки.

| Задача | Было | **Стало (измеримый эффект)** |
| :--- | :--- | :--- |
| **Медленный монолит** | Любая правка гоняет всё подряд | **~60% быстрее сборка** (кэш BuildKit + DAG по путям) |
| **Избыточные права CI** | SSH-ключ от prod GitOps в раннере | **0 ключей GitOps в CI** — только публикация артефактов |
| **Privileged job-поды** | Docker-in-Docker открывает ноды | **0 privileged job-подов** — удалённый BuildKit |
| **Дрифт пересборок** | Разные образы для dev/stage/prod | **1x неизменяемая сборка** на все окружения |

> 🚀 Тег: **delivery** — напрямую питает **[gitops-flux-canary →](https://github.com/devops-arcgeom/gitops-flux-canary/blob/main/README.ru.md)**.

---

<a id="features"></a>
## ✨ Ключевые возможности

<table>
<tr>
<td valign="top" width="50%">

### ⚡ Быстрая поставка
* **4 переиспользуемых шаблона:** тесты Go, BuildKit, Trivy и публикация OCI Helm
* **Dry-run в MR** проверяет Dockerfile без засорения registry
* **Постоянный PVC кэша** с автоматической очисткой (GC)

</td>
<td valign="top" width="50%">

### 🔐 Защищённый runtime
* **Статический Go-бинарник** (без CGO, со встроенным tzdata) под UID 10001
* **Контроль Trivy CVE** на уязвимости уровней HIGH и CRITICAL
* **Vault + ESO v1** монтируют read-only доступы к registry в раннер

</td>
</tr>
</table>

---

<a id="how-it-works"></a>
## ⚡ Как это работает

1. **Запуск тестов по изменённым путям** — проверки Go или Helm lint стартуют только при правке нужных файлов.
2. **Сборка один раз в удалённом BuildKit** — unprivileged клиент шлёт контекст на buildkitd:1234.
3. **Сканирование Trivy** — проверяет собранный образ на неисправленные HIGH/CRITICAL CVE.
4. **Публикация неизменяемого OCI-чарта** — выгружает SemVer-чарт для подхвата FluxCD.

```mermaid
flowchart LR
    GIT["MR / main / Tag"] --> TEST["1 · test\nGo + Helm Lint"] --> BUILD["2 · build\nRemote BuildKit"] --> SCAN["3 · scan\nTrivy CVE"] --> PUB["4 · publish-chart\nOCI Helm Registry"]
```

---

<a id="security"></a>
## 🛡️ Безопасность и надёжность

<table>
<tr>
<td valign="top" width="50%">

### 🚫 Ноль прав записи в GitOps
Даже скомпрометированный job не изменит prod-манифесты в обход ревью.

</td>
<td valign="top" width="50%">

### 🔒 Изоляция NetworkPolicy
Порт 1234 у BuildKit принимает подключения строго из namespace ci-runner.

</td>
</tr>
<tr>
<td valign="top" width="50%">

### 👤 Unprivileged job-поды
Сборочные задачи выполняются без повышенных привилегий ядра.

</td>
<td valign="top" width="50%">

### 🧱 Неизменяемый образ
Теги ALLOW_ONCE, non-root UID 10001 и ноль установок пакетов в runtime.

</td>
</tr>
</table>

---

<a id="deploy"></a>
## 🚀 Быстрый старт

| Шаг | Компонент | Проверка |
| :-: | :--- | :--- |
| **1** | manifests/buildkitd.yaml | buildctl debug workers показывает linux/amd64 |
| **2** | manifests/runner-values.yaml | Раннер online с тегом k8s-runner |
| **3** | pipeline/.gitlab-ci.yml | DAG по путям проходит на MR и main |

<details>
<summary>📋 <b>Показать команды развёртывания</b></summary>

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
## 🏗️ Стек и ключевые файлы

<div align="center">
  <img src="https://skillicons.dev/icons?i=gitlab,docker,kubernetes,go" alt="GitLab CI, Docker, Kubernetes, Go" />
</div>

<br />

| Файл | Назначение |
| :--- | :--- |
| **[pipeline/.gitlab-ci.yml](pipeline/.gitlab-ci.yml)** | 4-этапный Zero-Trust DAG пайплайн |
| **[pipeline/templates/buildkit.gitlab-ci.yml](pipeline/templates/buildkit.gitlab-ci.yml)** | Шаблон удалённого клиента BuildKit |
| **[pipeline/templates/trivy.gitlab-ci.yml](pipeline/templates/trivy.gitlab-ci.yml)** | Шаблон сканирования уязвимостей Trivy |
| **[docker/Dockerfile](docker/Dockerfile)** | Защищённая multi-stage сборка Go |
| **[manifests/buildkitd.yaml](manifests/buildkitd.yaml)** | Изолированный демон, PVC, ESO и NetworkPolicy |
| **[manifests/runner-values.yaml](manifests/runner-values.yaml)** | Values для unprivileged раннера |

<details>
<summary>📂 <b>Показать дерево файлов</b></summary>

```text
zero-trust-cicd/
├── docker/     # Защищённый multi-stage Dockerfile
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
## ❓ Частые вопросы

<details>
<summary><b>Почему не деплоить напрямую из GitLab CI?</b></summary>

Прямой push-деплой даёт CI права cluster-admin и ведёт к дрифту. Публикация OCI-артефактов позволяет FluxCD обеспечивать минимальные права и самовосстановление.

</details>

<details>
<summary><b>Как ограничивается размер кэша BuildKit?</b></summary>

Встроенный garbage collector автоматически удерживает кэш в заданном лимите на постоянном PVC.

</details>

---

<div align="center">

<p>
  <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#track-c">🏠 <b>Назад к портфолио</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/helm-platform-charts/blob/main/README.ru.md"><b>helm-platform-charts</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/gitops-flux-canary/blob/main/README.ru.md"><b>gitops-flux-canary</b></a> &nbsp;·&nbsp;
  <a href="#deploy">запуск</a> &nbsp;·&nbsp;
  <a href="#security">безопасность</a> &nbsp;·&nbsp;
  <a href="#faq">faq</a>
</p>

<p><b>Часть <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md">DevOps-портфолио</a> — Тег: delivery.</b></p>

<p><sub>#CICD &nbsp;·&nbsp; #GitLabCI &nbsp;·&nbsp; #BuildKit &nbsp;·&nbsp; #Trivy &nbsp;·&nbsp; #ZeroTrust</sub></p>

</div>
