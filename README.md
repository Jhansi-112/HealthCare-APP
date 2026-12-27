<div align="center">

<img src="assets/diagrams/architecture-animated.svg" alt="HealthCare-APP CI pipeline architecture" width="100%">

# HealthCare-APP: CI Pipeline for Java Microservices with GitHub Actions

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Java 17](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.8-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-3.9-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![SonarCloud](https://img.shields.io/badge/SonarCloud-Quality_Gate-F3702A?style=for-the-badge&logo=sonarcloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Hub-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS-EC2_runner-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-CP--1-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)

</div>

**This guide shows how I built a complete Continuous Integration pipeline for a monorepo with 5 Spring Boot microservices. One push to GitHub builds each changed service, runs its unit tests, scans it with SonarCloud and pushes a Docker image to Docker Hub. A self-hosted runner on AWS EC2 runs one extra job. Every step, command, error and fix below comes from my own run, with screenshots.**

<img src="assets/diagrams/kpi.svg" width="100%" alt="Key metrics">

<a id="toc"></a>
## 📋 Table of Contents

- [Overview](#overview)
- [Architecture Overview](#architecture)
- [Pipeline Flow](#flow)
- [Prerequisites](#prerequisites)
- [Project Structure](#structure)
- [Design Decisions](#decisions)
- [Git, Jira and Security](#git-security)
- [Implementation Steps](#steps)
  - [Step 1: Accounts and repository](#step-1)
  - [Step 2: Local toolchain and manual build](#step-2)
  - [Step 3: Secrets and variables](#step-3)
  - [Step 4: First CI workflow](#step-4)
  - [Step 5: Docker push to Docker Hub](#step-5)
  - [Step 6: Path-based CI and the duplicate-run fix](#step-6)
  - [Step 7: Self-hosted runner on AWS EC2](#step-7)
  - [Step 8: README, Jira link and wrap-up](#step-8)
- [Troubleshooting](#troubleshooting)
- [Verified Results](#results)
- [Success](#success)
- [Author](#author)

---

<a id="overview"></a>
<img src="assets/diagrams/sec-2.svg" width="100%" alt="Overview">

## 🎯 Overview

This project automates the path from a code change to a tested, scanned and packaged service. It includes:

- **Automation**: GitHub Actions runs the workflow on every push or pull request that changes a service.
- **Parallel testing**: a matrix runs the unit tests of 5 services at the same time with Maven and Java 17.
- **Code quality**: SonarCloud scans each service. The scan starts only after the tests pass.
- **Packaging**: a multi-stage Docker build makes one image per service.
- **Registry**: images go to Docker Hub with two tags, the commit SHA and `latest`.
- **Smart triggers**: a path filter builds only the services whose folders changed.
- **Own runner**: a self-hosted runner on AWS EC2 runs a manual job.
- **Tracking**: Jira epic CP-1 is linked to the branch, the commit and the pull request.
- **Security**: tokens live in GitHub Secrets and the workflow token is read-only.

<a id="architecture"></a>
<img src="assets/diagrams/sec-3.svg" width="100%" alt="Architecture Overview">

## 🏗️ Architecture Overview

```mermaid
flowchart LR
  classDef dev fill:#0e3a5f,stroke:#38bdf8,color:#e2e8f0,stroke-width:2px
  classDef ci fill:#064e3b,stroke:#10b981,color:#e2e8f0,stroke-width:2px
  classDef gate fill:#78350f,stroke:#f59e0b,color:#e2e8f0,stroke-width:2px
  classDef reg fill:#3b1f6e,stroke:#8b5cf6,color:#e2e8f0,stroke-width:2px
  classDef sec fill:#7f1d1d,stroke:#f87171,color:#e2e8f0,stroke-width:2px
  classDef cloud fill:#1e293b,stroke:#94a3b8,color:#e2e8f0,stroke-width:2px

  DEV["Developer<br/>WSL2 Ubuntu + VS Code"]:::dev
  JIRA["Jira epic CP-1<br/>branch + commit carry CP-1"]:::reg
  GH["GitHub repo HealthCare-APP<br/>branch master, 5 services"]:::dev
  SEC[("GitHub Secrets<br/>DOCKER_USERNAME, DOCKER_PASSWORD, SONAR_TOKEN<br/>variable SONAR_ORGANIZATION")]:::sec

  subgraph GHA["GitHub Actions: healthcare-path-ci.yml"]
    TRG{{"Trigger<br/>push or PR on service paths<br/>or manual"}}:::ci
    DET["detect-changes<br/>paths-filter + jq length"]:::ci
    UT["unit-test x5 (matrix)<br/>JDK 17, mvn -B -ntp test"]:::ci
    SN["sonar x5<br/>JDK 21, quality gate"]:::gate
    DP["docker-push x5<br/>not on pull requests"]:::ci
  end

  SC[("SonarCloud<br/>jhansi-112_service")]:::gate
  DH[("Docker Hub<br/>tags: commit SHA + latest")]:::reg

  subgraph EC2["AWS EC2 t3.micro, Ubuntu 24.04"]
    RUN["Self-hosted runner ec2-java-build<br/>label java-build, service svc.sh"]:::cloud
    JOB["mvn test + docker build<br/>doctor-service"]:::cloud
  end

  DEV -->|git push| GH
  JIRA -.->|ticket key in branch, commit, PR| GH
  GH --> TRG --> DET --> UT --> SN --> DP
  SN -->|analysis| SC
  DP -->|push image| DH
  SEC -.->|masked secrets| SN
  SEC -.->|masked secrets| DP
  GH -.->|manual run: healthcare-selfhosted-ci.yml| RUN --> JOB
```

### Components

| Component | Role in the pipeline |
|---|---|
| **GitHub repo** `HealthCare-APP` | Holds the code and the workflows. Default branch `master`. |
| **GitHub Actions** | Runs detect-changes, unit-test, sonar and docker-push. |
| **Maven + Java 17** | Builds and tests each Spring Boot service. |
| **SonarCloud** | One project per service: `jhansi-112_<service>`. |
| **Docker + Docker Hub** | Multi-stage image per service, tags SHA and `latest`. |
| **AWS EC2 `t3.micro`** | Hosts the self-hosted runner `ec2-java-build` (label `java-build`). |
| **Jira** | Epic CP-1 tracks the work. |
| **GitHub Secrets** | `DOCKER_USERNAME`, `DOCKER_PASSWORD`, `SONAR_TOKEN`, variable `SONAR_ORGANIZATION`. |

### Workflow matrix

| File | Trigger | Jobs | Runs on | Status |
|---|---|---|---|---|
| `healthcare-path-ci.yml` | Push or pull request on `master`/`main` that changes a service folder, or manual | `detect-changes` → `unit-test` → `sonar` → `docker-push` | `ubuntu-latest` | **Active** |
| `healthcare-ci.yml` | Manual only | `unit-test` → `sonar` → `docker-push` for all 5 services | `ubuntu-latest` | Active, manual |
| `healthcare-selfhosted-ci.yml` | Manual only | `build-on-ec2` (tests + image build for `doctor-service`) | `[self-hosted, linux, java-build]` | Active, manual |
| `java-services-ci.yml` | Push (inherited baseline) | Baseline build and Sonar | `ubuntu-latest` | **Disabled** legacy baseline configuration |
| `java-services-path-ci.yml` | Push (inherited baseline) | Baseline path-based build | `ubuntu-latest` | **Disabled** legacy baseline configuration |

<a id="flow"></a>
<img src="assets/diagrams/sec-4.svg" width="100%" alt="Pipeline Flow">

## 🔄 Pipeline Flow

<img src="assets/diagrams/pipeline-rail.svg" width="100%" alt="Pipeline rail">

1. **Trigger.** I push a commit that changes a service folder (or the path workflow file). A pull request with the same paths also triggers it. A manual run is possible.
2. **detect-changes.** `dorny/paths-filter@v3` compares the changed files with one filter per service. A short script turns the result into a JSON list and counts it with `jq length`. A manual run uses all 5 services.
3. **unit-test (matrix).** For each changed service: checkout, JDK 17 with Maven cache, `mvn -B -ntp test`. Skipped when the count is `0`.
4. **sonar (matrix, gate).** Starts only after the tests pass. JDK 21, `mvn verify` plus the Sonar plugin, project key `jhansi-112_<service>`.
5. **docker-push (matrix).** Starts only after tests and Sonar pass. Never on pull requests. Buildx, Docker Hub login with secrets, then build and push two tags: commit SHA and `latest`.
6. **Verified artifact.** Docker Hub shows 5 repositories, each with `latest` and a commit-SHA tag. SonarCloud shows 5 projects with Quality Gate **Passed**.
7. **Self-hosted path (manual).** `healthcare-selfhosted-ci.yml` runs on my EC2 runner: runner details, unit tests, Docker build of `doctor-service`.
8. **Traceability.** The commit and pull request carry `CP-1`, so Jira shows them on the epic.

<a id="prerequisites"></a>
<img src="assets/diagrams/sec-5.svg" width="100%" alt="Prerequisites">

## 📚 Prerequisites

### Accounts
- **GitHub** account with the repository `HealthCare-APP` (fork).
- **SonarCloud** organization with 5 projects.
- **Docker Hub** account and an access token.
- **Jira** project `CP` with epic CP-1.
- **AWS** account for one EC2 `t3.micro` server.

### Tools on my machine
- Windows with **WSL2 Ubuntu** and **VS Code** (Remote-WSL).
- **Git**, **Java 17 (OpenJDK)**, **Maven**, **Docker**, `curl`, `unzip`, `jq`.

### Secrets and variables
| Name | Type | Used by |
|---|---|---|
| `DOCKER_USERNAME` | Secret | `docker-push` login |
| `DOCKER_PASSWORD` | Secret (Docker Hub access token) | `docker-push` login |
| `SONAR_TOKEN` | Secret | `sonar` job |
| `SONAR_ORGANIZATION` | Variable | `sonar` job |

<a id="structure"></a>
<img src="assets/diagrams/sec-6.svg" width="100%" alt="Project Structure">

## 📁 Project Structure

```text
HealthCare-APP/
├── README.md
├── assets/
│   ├── diagrams/
│   └── screenshots/                     (90 screenshots, WebP)
├── .github/
│   └── workflows/
│       ├── healthcare-path-ci.yml       active, path-based pipeline
│       ├── healthcare-ci.yml            manual, full pipeline
│       ├── healthcare-selfhosted-ci.yml manual, EC2 runner job
│       ├── java-services-ci.yml         disabled legacy baseline configuration
│       └── java-services-path-ci.yml    disabled legacy baseline configuration
├── .gitignore
└── healthcare-microservices/
    ├── appointment-service/   (pom.xml, src/, Dockerfile)
    ├── doctor-service/
    ├── patient-service/
    ├── report-service/
    └── user-service/
```

<a id="decisions"></a>
<img src="assets/diagrams/sec-7.svg" width="100%" alt="Design Decisions">

## 🧭 Design Decisions

| Decision | Why I chose it |
|---|---|
| **Matrix over 5 services** | Tests run in parallel. Total time is the slowest service, not the sum. |
| **`fail-fast: false`** | A failure in one service does not hide the results of the others. |
| **`timeout-minutes` on jobs and steps** | A hung step cannot burn build minutes. |
| **Maven cache (`cache: maven`)** | Dependencies are restored, not downloaded again. |
| **`needs` gates** | Order is tests → Sonar → image. Broken code never reaches the registry. |
| **Sonar on JDK 21** | The scanner needs a newer Java than the app (Java 17). |
| **Tags: commit SHA + `latest`** | SHA is immutable and traceable. `latest` is a moving pointer for convenience. |
| **`if: github.event_name != 'pull_request'` on image push** | Unreviewed code never pushes an image. |
| **Path filter + `jq length`** | Only changed services build. A count of `0` skips every job. |
| **Full pipeline is manual-only** | Removes duplicate runs once the path workflow handles pushes. |
| **Read-only `GITHUB_TOKEN`** | Least privilege. A compromised step cannot write to the repo. |
| **Self-hosted runner: manual trigger, label `java-build`** | A public repo plus a self-hosted runner is a risk. Only a manual run, from me, can reach the server. |
| **Multi-stage Dockerfile** | The final image has the JRE and the jar only, not Maven or the sources. |

<a id="git-security"></a>
<img src="assets/diagrams/sec-8.svg" width="100%" alt="Git, Jira and Security">

## 🔐 Git, Jira and Security

| Area | Control |
|---|---|
| **Branch naming** | Jira key first: `CP-1-ci-pipeline-health-care-app`. Default branch stays `master`. |
| **Commit naming** | Short, one idea per commit, key first for ticket work: `CP-1 Link Jira epic in README`. |
| **Pull requests** | Ticket key in the title. PR #3 was merged and Jira shows it as MERGED. |
| **Issue tracking** | Jira project `CP`, epic **CP-1 "CI Pipeline – HealthCare-APP"**. |
| **Secret hygiene** | `DOCKER_USERNAME`, `DOCKER_PASSWORD` (a Docker Hub access token) and `SONAR_TOKEN` are GitHub secrets. `SONAR_ORGANIZATION` is a repository variable. Tokens are tested with `read -s` and removed with `unset`. Nothing secret is in the repo. |
| **Least privilege** | `permissions: contents: read` on every workflow. `pull-requests: read` on the path workflow. |
| **Self-hosted runner risk** | Public repo: fork pull requests need approval. The EC2 job is manual-only. |
| **Pre-commit habit** | `git status --short` and `git diff --stat` before every commit. `.gitignore` keeps `target/` out of Git. |

<a id="steps"></a>
<img src="assets/diagrams/sec-9.svg" width="100%" alt="Implementation Steps">

## 🚀 Implementation Steps

<img src="assets/diagrams/stage-1.svg" width="100%" alt="Step 1">

<a id="step-1"></a>

### Step 1: Accounts and repository

> [!NOTE]
> **Objective.** Create the accounts and the repository that the pipeline depends on, before writing any workflow.

> [!TIP]
> **Engineering rationale.** A CI pipeline talks to three outside systems: a code-quality scanner, an image registry and an issue tracker. Creating them first lets every later stage be built and tested end to end. I renamed the fork to remove a typo from the repo name, because the name appears in every URL and badge.

**What I did**

1. Forked the upstream repository and renamed my copy to HealthCare-APP (the original name had a spelling mistake).
2. Created the tools the pipeline talks to: SonarCloud (organization jhansi-112, 5 projects), Docker Hub (user jhansi977, access token), Jira (project CP "CI Pipeline", epic CP-1).
3. Created one Jira ticket per stage so the work is tracked.

> [!WARNING]
> **Errors hit in this stage and how I fixed them** (full table in section 8)
>
> - Typo in the repo name → renamed the repo to `HealthCare-APP`.

---

<img src="assets/diagrams/stage-2.svg" width="100%" alt="Step 2">

<a id="step-2"></a>

### Step 2: Local toolchain and manual build

> [!NOTE]
> **Objective.** Prove that one service builds, tests, runs and containerizes on my own machine.

> [!TIP]
> **Engineering rationale.** A pipeline automates steps that already work by hand. If a service fails locally, the cause is the code or the toolchain, not the workflow. Doing this once also gives me the exact commands the workflow will repeat: `mvn`, `docker build`.

**What I did**

1. Installed Git, curl, unzip, OpenJDK 17, Maven and Docker on Ubuntu (WSL2).
2. Set my Git name, email and a credential helper. Cloned the repo into ~/projects.
3. Opened the project in VS Code (Remote-WSL) and added the YAML, GitHub Actions and Docker extensions.
4. Built doctor-service with Maven: BUILD SUCCESS in 14.804 s. Ran the jar: Spring Boot started Tomcat on port 8080.
5. Built the Docker image doctor-service:test (416 MB on disk).
6. Added a .gitignore so the target/ build folder is not committed.

**Commands: Install tools**

```bash
sudo apt update
sudo apt install -y git curl unzip
sudo apt install -y openjdk-17-jdk maven
```

| Command | What it does |
|---|---|
| `sudo apt update` | Refreshes the package index so `apt` sees current versions. |
| `sudo apt install -y git curl unzip` | Installs Git, curl and unzip. `-y` answers the confirmation prompt with yes. |
| `sudo apt install -y openjdk-17-jdk maven` | Installs the Java 17 JDK and Maven. These build the services. |


**Commands: Check versions**

```bash
git --version
java -version
mvn -v
docker --version
```

| Command | What it does |
|---|---|
| `git --version` | Prints the version. A version line proves the tool is installed and on the PATH. |
| `java -version` | Prints the version. A version line proves the tool is installed and on the PATH. |
| `mvn -v` | Prints the version. A version line proves the tool is installed and on the PATH. |
| `docker --version` | Prints the version. A version line proves the tool is installed and on the PATH. |


**Commands: Start Docker and test**

```bash
sudo service docker start
docker run hello-world
```

| Command | What it does |
|---|---|
| `sudo service docker start` | Starts the Docker daemon. |
| `docker run hello-world` | Runs a tiny test container. It proves the daemon, the image pull and the container start all work. |


**Commands: Git settings**

```bash
git config --global user.name "<your name>"
git config --global user.email "<your email>"
git config --global credential.helper 'cache --timeout=28800'
git config --global --list
```

| Command | What it does |
|---|---|
| `git config --global user.name "<your name>"` | Sets the author name used on every commit. |
| `git config --global user.email "<your email>"` | Sets the author email used on every commit. |
| `git config --global credential.helper 'cache --timeout=28800'` | Keeps my Git login in memory for 28800 s (8 h) so I do not type it for each push. |
| `git config --global --list` | Prints the global Git settings to confirm them. |


**Commands: Open the project**

```bash
cd ~/projects/HealthCare-APP
git status
git remote -v
code .
```

| Command | What it does |
|---|---|
| `cd ~/projects/HealthCare-APP` | Changes into the project folder. |
| `git status` | Shows the branch and changed files. |
| `git remote -v` | Shows the GitHub URL this clone pushes to and fetches from. |
| `code .` | Opens the current folder in VS Code (Remote-WSL). |


**Commands: Build and run one service**

```bash
cd ~/projects/HealthCare-APP/healthcare-microservices/doctor-service
mvn -B clean install
ls target/*.jar
java -jar target/doctor-service-0.0.1-SNAPSHOT.jar
```

| Command | What it does |
|---|---|
| `cd ~/projects/HealthCare-APP/healthcare-microservices/doctor-service` | Changes into the project folder. |
| `mvn -B clean install` | `-B` is batch mode (no prompts, clean logs). `clean` deletes `target/`. `install` compiles, runs the tests, packages the jar and installs it locally. |
| `ls target/*.jar` | Lists the jar that Maven built. |
| `java -jar target/doctor-service-0.0.1-SNAPSHOT.jar` | Runs the Spring Boot jar. Tomcat starts on port 8080. |


**Commands: Build the Docker image**

```bash
docker build -t doctor-service:test .
docker images | grep doctor-service
```

| Command | What it does |
|---|---|
| `docker build -t doctor-service:test .` | `-t` names and tags the image. `.` is the build context (this folder, with the Dockerfile). |
| `docker images \| grep doctor-service` | Lists local images. `grep` keeps only the doctor-service line. |


**Dockerfile built in this step** (`healthcare-microservices/doctor-service/Dockerfile`)

```dockerfile
FROM maven:3.9.8-eclipse-temurin-17 AS build
WORKDIR /workspace
COPY pom.xml .
RUN mvn -B -ntp dependency:go-offline
COPY src ./src
RUN mvn -B -ntp -DskipTests package && \
    find target -maxdepth 1 -type f -name "*.jar" ! -name "*.original" -exec cp {} /tmp/app.jar \;

FROM eclipse-temurin:17-jre-jammy
WORKDIR /app

COPY --from=build /tmp/app.jar /app/app.jar

ENV JAVA_TOOL_OPTIONS=""
EXPOSE 8080
ENTRYPOINT ["sh", "-c", "exec java $JAVA_TOOL_OPTIONS -jar /app/app.jar"]
```

<details open><summary><b>Line-by-line explanation</b></summary>

| Line | What it does |
|---|---|
| `L1: FROM maven:3.9.8-eclipse-temurin-17 AS build` | Stage 1 (build) uses a Maven + JDK 17 image. |
| `L2: WORKDIR /workspace` | Build folder inside the image. |
| `L3: COPY pom.xml .` | Copy only `pom.xml` first, so the dependency layer is cached. |
| `L4: RUN mvn -B -ntp dependency:go-offline` | Downloads all dependencies into a cached layer. |
| `L5: COPY src ./src` | Copy the source after the dependencies. |
| `L6: RUN mvn -B -ntp -DskipTests package && \` | Builds the jar. Tests already ran in the pipeline, so they are skipped here. |
| `L9: FROM eclipse-temurin:17-jre-jammy` | Stage 2 (runtime) uses a small JRE-only image. |
| `L10: WORKDIR /app` | Runtime folder. |
| `L12: COPY --from=build /tmp/app.jar /app/app.jar` | Copies only the jar from stage 1. Build tools stay out of the final image. |
| `L14: ENV JAVA_TOOL_OPTIONS=""` | Lets Java options be set at run time. |
| `L15: EXPOSE 8080` | Documents the port the service listens on. |
| `L16: ENTRYPOINT ["sh", "-c", "exec java $JAVA_TOOL_OPTIONS -jar /app/app.jar"]` | Starts the app with `exec java ... -jar`. |

</details>


> [!WARNING]
> **Errors hit in this stage and how I fixed them** (full table in section 8)
>
> - `NO_PUBKEY` on the Docker apt source → key downloaded again, source added again.
> - `Password authentication is not supported` on push → `git credential-cache exit`, then push with a token.

**Screenshots for step 2: 11, in the order I did the work**

**2.1 Git push blocked, then fixed** · *Ubuntu terminal*

<img src="assets/screenshots/s02-git-push-blocked-then-fixed.webp" width="92%" alt="Git push blocked, then fixed">

<sub>**Proves:** The first push failed: GitHub does not accept an account password. I cleared the cached login with git credential-cache exit and pushed again. It worked. Highlighted in the picture: `Invalid username or token`, `git credential-cache exit`, `git push`.</sub>

**2.2 Push works + tool versions** · *Ubuntu terminal*

<img src="assets/screenshots/s02-push-works-tool-versions.webp" width="92%" alt="Push works + tool versions">

<sub>**Proves:** Push finished (master -> master). Then I checked Ubuntu, Git, Java and Maven versions. Highlighted in the picture: `master -> master`, `git --version`, `java -version`, `mvn -v`.</sub>

**2.3 Start Docker and test it** · *Ubuntu terminal*

<img src="assets/screenshots/s02-start-docker-and-test-it.webp" width="92%" alt="Start Docker and test it">

<sub>**Proves:** sudo failed a few times (wrong password typed), then service docker start and docker run hello-world printed 'Hello from Docker!'. Highlighted in the picture: `sudo service docker start`, `docker --version`, `docker run hello-world`, `Hello from Docker`.</sub>

**2.4 Git settings and open VS Code** · *Ubuntu terminal*

<img src="assets/screenshots/s02-git-settings-and-open-vs-code.webp" width="92%" alt="Git settings and open VS Code">

<sub>**Proves:** git config --global --list shows my name, email and credential helper. Then I went to the project folder, checked git status and ran code . to open VS Code. Highlighted in the picture: `git config --global --list`, `git status`, `git remote -v`, `code .`.</sub>

**2.5 VS Code opened in WSL** · *VS Code*

<img src="assets/screenshots/s02-vs-code-opened-in-wsl.webp" width="92%" alt="VS Code opened in WSL">

<sub>**Proves:** VS Code Remote-WSL opened the HealthCare-APP folder. In its terminal I started the Maven build for doctor-service. Highlighted in the picture: `mvn -B clean install`, `git remote -v`.</sub>

**2.6 Maven build: BUILD SUCCESS** · *VS Code*

<img src="assets/screenshots/s02-maven-build-build-success.webp" width="92%" alt="Maven build: BUILD SUCCESS">

<sub>**Proves:** mvn -B clean install built doctor-service in 14.804 s. BUILD SUCCESS. Highlighted in the picture: `BUILD SUCCESS`, `Total time`, `mvn -B clean install`.</sub>

**2.7 Unit tests running** · *VS Code*

<img src="assets/screenshots/s02-unit-tests-running.webp" width="92%" alt="Unit tests running">

<sub>**Proves:** Maven ran the Spring Boot test during the build. Highlighted in the picture: `mvn -B clean install`.</sub>

**2.8 Run the jar** · *VS Code*

<img src="assets/screenshots/s02-run-the-jar.webp" width="92%" alt="Run the jar">

<sub>**Proves:** I ran the jar. Spring Boot started Tomcat on port 8080. Highlighted in the picture: `java -jar target/doctor-service`, `Tomcat started on port`, `Started DoctorServiceApplication`.</sub>

**2.9 Check the jar file** · *VS Code*

<img src="assets/screenshots/s02-check-the-jar-file.webp" width="92%" alt="Check the jar file">

<sub>**Proves:** ls target/*.jar shows doctor-service-0.0.1-SNAPSHOT.jar. Highlighted in the picture: `ls target/*.jar`, `doctor-service-0.0.1-SNAPSHOT.jar`.</sub>

**2.10 Docker build starts** · *VS Code*

<img src="assets/screenshots/s02-docker-build-starts.webp" width="92%" alt="Docker build starts">

<sub>**Proves:** docker build -t doctor-service:test . started (multi-stage build, 15 steps). Highlighted in the picture: `docker build -t doctor-service:test`, `docker images `, ` grep doctor-service`.</sub>

**2.11 Docker image ready** · *VS Code*

<img src="assets/screenshots/s02-docker-image-ready.webp" width="92%" alt="Docker image ready">

<sub>**Proves:** The image doctor-service:test is listed. Size 416 MB (content 113 MB). Highlighted in the picture: `docker images `, ` grep doctor-service`, `doctor-services+test`.</sub>

---

<img src="assets/diagrams/stage-3.svg" width="100%" alt="Step 3">

<a id="step-3"></a>

### Step 3: Secrets and variables

> [!NOTE]
> **Objective.** Give the pipeline its credentials without putting them in the code.

> [!TIP]
> **Engineering rationale.** A secret inside the repo can be read by anyone with access. GitHub secrets are encrypted and masked in logs. Non-secret values go into a repository variable. I tested each token on my machine first, with `read -s` so the token never shows on screen.

**What I did**

1. Tested the Docker Hub login on my machine, then logged out (docker login -u, docker logout).
2. Tested the SonarCloud token with read -s so the token is not shown on screen. The check returned {"valid":true} and showed my organization key.
3. Removed the test token from the shell with unset.
4. Saved three repository secrets in GitHub: DOCKER_USERNAME, DOCKER_PASSWORD (a Docker Hub access token) and SONAR_TOKEN.
5. Saved one repository variable: SONAR_ORGANIZATION = jhansi-112.

**Commands: Test the Docker Hub login**

```bash
docker login -u <docker-hub-user>
docker logout
```

| Command | What it does |
|---|---|
| `docker login -u <docker-hub-user>` | Logs in to Docker Hub. It asks for the access token, hidden while typing. |
| `docker logout` | Removes the stored Docker credentials. |


**Commands: Test the Sonar token without showing it**

```bash
read -s -p "Paste Sonar token: " SONAR_TOKEN_TEST; echo
curl -s -u "$SONAR_TOKEN_TEST:" https://sonarcloud.io/api/authentication/validate; echo
curl -s -u "$SONAR_TOKEN_TEST:" "https://sonarcloud.io/api/organizations/search?organizations=jhansi-112"; echo
unset SONAR_TOKEN_TEST
```

| Command | What it does |
|---|---|
| `read -s -p "Paste Sonar token: " SONAR_TOKEN_TEST; echo` | `read -s` reads input without showing it. `-p` prints the prompt. The token goes into a shell variable only. |
| `curl -s -u "$SONAR_TOKEN_TEST:" https://sonarcloud.io/api/authentication/validate; echo` | `-s` is silent. `-u "token:"` sends the token as basic-auth user with an empty password. The reply `{"valid":true}` proves the token works. |
| `curl -s -u "$SONAR_TOKEN_TEST:" "https://sonarcloud.io/api/organizations/search?organizations=jhansi-112"; echo` | Asks SonarCloud for my organization, which proves the token can see it. |
| `unset SONAR_TOKEN_TEST` | Deletes the token variable from the shell. |


**Screenshots for step 3: 4, in the order I did the work**

**3.1 Docker login and Sonar token check** · *VS Code*

<img src="assets/screenshots/s03-docker-login-and-sonar-token-check.webp" width="92%" alt="Docker login and Sonar token check">

<sub>**Proves:** docker login -u worked (Login Succeeded), then docker logout. The Sonar token was typed with read -s so it is hidden. Highlighted in the picture: `docker login -u`, `Login Succeeded`, `docker logout`, `read -s -p`.</sub>

**3.2 Token is valid** · *VS Code*

<img src="assets/screenshots/s03-token-is-valid.webp" width="92%" alt="Token is valid">

<sub>**Proves:** The Sonar check returned {"valid":true} and the organisation key jhansi-112. Then unset removed the test token from the shell. Highlighted in the picture: `valid`, `jhansi-112`, `unset SONAR_TOKEN_TEST`.</sub>

**3.3 Repository secrets** · *Browser*

<img src="assets/screenshots/s03-repository-secrets.webp" width="92%" alt="Repository secrets">

<sub>**Proves:** Three repository secrets exist: DOCKER_PASSWORD, DOCKER_USERNAME, SONAR_TOKEN. Only names are shown, values stay hidden. Highlighted in the picture: `DOCKER_PASSWORD`, `DOCKER_USERNAME`, `SONAR_TOKEN`.</sub>

**3.4 Repository variable** · *Browser*

<img src="assets/screenshots/s03-repository-variable.webp" width="92%" alt="Repository variable">

<sub>**Proves:** One repository variable: SONAR_ORGANIZATION = jhansi-112. Highlighted in the picture: `SONAR_ORGANIZATION`, `jhansi-112`.</sub>

---

<img src="assets/diagrams/stage-4.svg" width="100%" alt="Step 4">

<a id="step-4"></a>

### Step 4: First CI workflow: unit tests and Sonar

> [!NOTE]
> **Objective.** Build the first pipeline: parallel unit tests for 5 services, then a SonarCloud scan.

> [!TIP]
> **Engineering rationale.** A matrix runs the 5 services side by side. `fail-fast: false` shows every result in one run. `needs` makes Sonar start only after the tests pass. Timeouts stop a hung job. The Maven cache cuts repeat download time. Sonar runs on JDK 21 because the scanner needs it, while the app builds on Java 17.

**What I did**

1. Created .github/workflows/healthcare-ci.yml with three ideas: a matrix of 5 services, fail-fast: false and timeouts on every job and step.
2. unit-test job: checkout, Java 17 with Maven cache, mvn -B -ntp test.
3. sonar job (needs unit-test): JDK 21, runs the Sonar scanner with project key jhansi-112_<service>. It skips itself if the token is empty.
4. Committed and pushed (commit cce6464). Run #9 started. Unit tests passed but Sonar jobs failed.
5. Read the log: "Failed to query JRE metadata: invalid header value". The SONAR_TOKEN secret had a hidden line break.
6. Saved the secret again as one clean line and re-ran all jobs. Run #9 finished with Success in 55 s.
7. SonarCloud then showed the first analysis of all 5 projects. Quality Gate said "Not computed" on the first analysis.

**Commands: Create and check the file**

```bash
cd ~/projects/HealthCare-APP
git pull
ls .github/workflows
touch .github/workflows/healthcare-ci.yml
code .github/workflows/healthcare-ci.yml
grep -nE '^(jobs:|  unit-test:|  sonar:|  docker-build:)' .github/workflows/healthcare-ci.yml
```

| Command | What it does |
|---|---|
| `cd ~/projects/HealthCare-APP` | Changes into the project folder. |
| `git pull` | Brings the local branch up to date with GitHub. |
| `ls .github/workflows` | Lists the workflow files that already exist. |
| `touch .github/workflows/healthcare-ci.yml` | Creates the empty file. |
| `code .github/workflows/healthcare-ci.yml` | Opens the workflow file in VS Code. |
| `grep -nE '^(jobs:\|  unit-test:\|  sonar:\|  docker-build:)' .github/workflows/healthcare-ci.yml` | `-n` prints line numbers, `-E` allows a regex. It confirms the job names exist at the right indent. |


**Commands: Commit and push**

```bash
git add .github/workflows/healthcare-ci.yml
git commit -m "Add HealthCare CI workflow (build, test, sonar, docker build)"
git push
```

| Command | What it does |
|---|---|
| `git add .github/workflows/healthcare-ci.yml` | Stages the file for the commit. |
| `git commit -m "Add HealthCare CI workflow (build, test, sonar, docker build)"` | Creates a commit with the given message. |
| `git push` | Sends the commit to GitHub. For a workflow file, the push starts the run. |


**Workflow `.github/workflows/healthcare-ci.yml`: `unit-test` and `sonar` jobs (as in the repo)**

```yaml
name: HealthCare CI - Jhansi

on:
  workflow_dispatch:

permissions:
  contents: read

env:
  JAVA_VERSION: "17"
  SONAR_ORGANIZATION: ${{ vars.SONAR_ORGANIZATION || github.repository_owner }}

jobs:
  unit-test:
    name: Unit tests - ${{ matrix.service }}
    runs-on: ubuntu-latest
    timeout-minutes: 20
    strategy:
      fail-fast: false
      matrix:
        service:
          - appointment-service
          - doctor-service
          - patient-service
          - report-service
          - user-service
    defaults:
      run:
        working-directory: healthcare-microservices/${{ matrix.service }}
    steps:
      - name: Checkout source
        uses: actions/checkout@v4
        timeout-minutes: 5

      - name: Set up JDK
        uses: actions/setup-java@v4
        timeout-minutes: 5
        with:
          distribution: temurin
          java-version: ${{ env.JAVA_VERSION }}
          cache: maven

      - name: Run unit tests
        timeout-minutes: 10
        run: mvn -B -ntp test

  sonar:
    name: Sonar analysis - ${{ matrix.service }}
    runs-on: ubuntu-latest
    timeout-minutes: 25
    needs: unit-test
    env:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
    strategy:
      fail-fast: false
      matrix:
        service:
          - appointment-service
          - doctor-service
          - patient-service
          - report-service
          - user-service
    defaults:
      run:
        working-directory: healthcare-microservices/${{ matrix.service }}
    steps:
      - name: Checkout source
        uses: actions/checkout@v4
        timeout-minutes: 5
        with:
          fetch-depth: 0

      - name: Set up JDK 21 for Sonar
        uses: actions/setup-java@v4
        timeout-minutes: 5
        with:
          distribution: temurin
          java-version: "21"
          cache: maven

      - name: Run tests and Sonar analysis
        if: ${{ env.SONAR_TOKEN != '' }}
        timeout-minutes: 15
        run: >
          mvn -B -ntp verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar
          -Dsonar.host.url=https://sonarcloud.io
          -Dsonar.organization=${{ env.SONAR_ORGANIZATION }}
          -Dsonar.projectKey=${{ env.SONAR_ORGANIZATION }}_${{ matrix.service }}
          -Dsonar.projectName=${{ matrix.service }}

      - name: Skip Sonar analysis
        if: ${{ env.SONAR_TOKEN == '' }}
        timeout-minutes: 1
        run: echo "SONAR_TOKEN is not configured; skipping Sonar analysis."
```

<details open><summary><b>Line-by-line explanation</b></summary>

| Line | What it does |
|---|---|
| `L1: name: HealthCare CI - Jhansi` | Name shown in the Actions tab. |
| `L6: permissions:` | Sets the token permissions for the whole workflow. |
| `L7: contents: read` | Least privilege: the `GITHUB_TOKEN` can only read the repo. |
| `L10: JAVA_VERSION: "17"` | One place to set the Java version for the build. |
| `L11: SONAR_ORGANIZATION: ${{ vars.SONAR_ORGANIZATION \|\| github.repository_owner }}` | Reads the Sonar organization from the repo variable, and falls back to the repo owner. |
| `L13: jobs:` | Start of the job list. |
| `L14: unit-test:` | Test job, one copy per service (matrix). |
| `L15: name: Unit tests - ${{ matrix.service }}` | Name shown for the job in the run graph. (also lines 48) |
| `L16: runs-on: ubuntu-latest` | Runs on a GitHub-hosted Ubuntu machine. (also lines 49) |
| `L17: timeout-minutes: 20` | Stops the job if it hangs, so no build minutes are wasted. (also lines 50) |
| `L18: strategy:` | Matrix settings. (also lines 54) |
| `L19: fail-fast: false` | One failing service does not cancel the others. I see every result in one run. (also lines 55) |
| `L20: matrix:` | One job copy per value. (also lines 56) |
| `L21: service:` | The service list. Each name becomes `matrix.service`. (also lines 57) |
| `L27: defaults:` | Default settings for every `run` step in the job. (also lines 63) |
| `L28: run:` | Applies to `run:` steps. (also lines 64) |
| `L29: working-directory: healthcare-microservices/${{ matrix.service }}` | Every shell step starts inside the service folder. (also lines 65) |
| `L30: steps:` | Start of the steps. (also lines 66) |
| `L32: uses: actions/checkout@v4` | Downloads the repo into the runner. (also lines 68) |
| `L33: timeout-minutes: 5` | Same protection for a single step. (also lines 37, 44, 69, 75, 83, 93) |
| `L36: uses: actions/setup-java@v4` | Installs the JDK. (also lines 74) |
| `L39: distribution: temurin` | Eclipse Temurin JDK build. (also lines 77) |
| `L40: java-version: ${{ env.JAVA_VERSION }}` | Java 17 for the application build. |
| `L41: cache: maven` | Caches `~/.m2`, so later runs download fewer dependencies. (also lines 79) |
| `L45: run: mvn -B -ntp test` | `-B` batch mode. `-ntp` hides download progress. `test` runs the unit tests. |
| `L47: sonar:` | Quality job. It starts only after the tests pass. |
| `L51: needs: unit-test` | Gate: this job waits for the listed jobs and is skipped if one fails. |
| `L52: env:` | Job-level environment variables. |
| `L53: SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}` | Reads the token from the GitHub secret. It is masked in logs. |
| `L71: fetch-depth: 0` | Fetches the full Git history. Sonar needs it for blame and new-code detection. |
| `L78: java-version: "21"` | JDK 21, because the Sonar scanner needs a newer Java. |
| `L82: if: ${{ env.SONAR_TOKEN != '' }}` | Run the scan only when the token exists. |
| `L84: run: >` | Folded multi-line command: the lines below form one `mvn` command. |
| `L85: mvn -B -ntp verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar` | `verify` runs the tests and checks, then the Sonar Maven plugin uploads the analysis. |
| `L86: -Dsonar.host.url=https://sonarcloud.io` | Sends the analysis to SonarCloud. |
| `L87: -Dsonar.organization=${{ env.SONAR_ORGANIZATION }}` | Sonar organization. |
| `L88: -Dsonar.projectKey=${{ env.SONAR_ORGANIZATION }}_${{ matrix.service }}` | One Sonar project per service: `<org>_<service>`. |
| `L89: -Dsonar.projectName=${{ matrix.service }}` | Display name in SonarCloud. |
| `L92: if: ${{ env.SONAR_TOKEN == '' }}` | Otherwise print a skip message instead of failing. |
| `L94: run: echo "SONAR_TOKEN is not configured; skipping Sonar analysis."` | Message printed when no token is set. |

</details>


> [!WARNING]
> **Errors hit in this stage and how I fixed them** (full table in section 8)
>
> - `invalid header value` in Sonar (run #9) → hidden line break in `SONAR_TOKEN`; saved the secret again as one clean line; run #9 then passed in 55 s.
> - Quality Gate `Not computed` on the first analysis → run #10 showed all 5 Passed.

**Screenshots for step 4: 12, in the order I did the work**

**4.1 Create healthcare-ci.yml** · *VS Code*

<img src="assets/screenshots/s04-create-healthcare-ci-yml.webp" width="92%" alt="Create healthcare-ci.yml">

<sub>**Proves:** I made the file .github/workflows/healthcare-ci.yml and checked the job names with grep. Highlighted in the picture: `touch .github/workflows/healthcare-ci.yml`, `git add .github/workflows/healthcare-ci.yml`, `git commit -m`.</sub>

**4.2 Commit and push the workflow** · *VS Code*

<img src="assets/screenshots/s04-commit-and-push-the-workflow.webp" width="92%" alt="Commit and push the workflow">

<sub>**Proves:** Commit cce6464 'Add HealthCare CI workflow (build, test, sonar, docker build)' pushed to master. Highlighted in the picture: `cce6464`, `git push`, `138 insertions`.</sub>

**4.3 First workflow run (#9) starts** · *Browser*

<img src="assets/screenshots/s04-first-workflow-run-9-starts.webp" width="92%" alt="First workflow run (#9) starts">

<sub>**Proves:** HealthCare CI run #9 started after my push. Unit tests are running for all 5 services. Highlighted in the picture: `HealthCare CI - Jhansi`, `In progress`, `#9`.</sub>

**4.4 Sonar jobs fail** · *Browser*

<img src="assets/screenshots/s04-sonar-jobs-fail.webp" width="92%" alt="Sonar jobs fail">

<sub>**Proves:** Unit tests passed. Some Sonar analysis jobs show a red cross. Highlighted in the picture: `Sonar analysis`, `4/5 jobs completed`.</sub>

**4.5 Run #9 = Failure** · *Browser*

<img src="assets/screenshots/s04-run-9-failure.webp" width="92%" alt="Run #9 = Failure">

<sub>**Proves:** Final status Failure after 1m 24s. The Sonar matrix failed. Highlighted in the picture: `Failure`, `1m 24s`.</sub>

**4.6 Error in the Sonar log** · *Browser*

<img src="assets/screenshots/s04-error-in-the-sonar-log.webp" width="92%" alt="Error in the Sonar log">

<sub>**Proves:** The log shows the scanner stopped with exit code 1. Highlighted in the picture: `Process completed with exit code 1`, `Failed to execute goal`.</sub>

**4.7 The real cause: invalid header value** · *Browser*

<img src="assets/screenshots/s04-the-real-cause-invalid-header-value.webp" width="92%" alt="The real cause: invalid header value">

<sub>**Proves:** Failed to query JRE metadata: invalid header value. The SONAR_TOKEN secret had a hidden line break at the end. Highlighted in the picture: `invalid header value`, `Failed to query JRE metadata`.</sub>

**4.8 Re-run after fixing the secret** · *Browser*

<img src="assets/screenshots/s04-re-run-after-fixing-the-secret.webp" width="92%" alt="Re-run after fixing the secret">

<sub>**Proves:** I saved the SONAR_TOKEN secret again without the extra line. Re-run all jobs: Success in 55 s. Highlighted in the picture: `Success`, `55s`, `Re-run all jobs`.</sub>

**4.9 Pipeline graph: all green** · *Browser*

<img src="assets/screenshots/s04-pipeline-graph-all-green.webp" width="92%" alt="Pipeline graph: all green">

<sub>**Proves:** unit-test (5 jobs) -> sonar (5 jobs) -> docker-build (5 jobs). Everything completed. Highlighted in the picture: `5 jobs completed`.</sub>

**4.10 Actions page** · *Browser*

<img src="assets/screenshots/s04-actions-page.webp" width="92%" alt="Actions page">

<sub>**Proves:** All workflows list. The upstream's workflows are Disabled so only mine runs. Highlighted in the picture: `Disabled`, `HealthCare CI`, `Add HealthCare CI workflow`.</sub>

**4.11 SonarCloud: first analysis** · *Browser*

<img src="assets/screenshots/s04-sonarcloud-first-analysis.webp" width="92%" alt="SonarCloud: first analysis">

<sub>**Proves:** SonarCloud received the first analysis of all 5 projects. Quality Gate shows Not computed on the first run. Highlighted in the picture: `Not computed`.</sub>

**4.12 SonarCloud: user-service** · *Browser*

<img src="assets/screenshots/s04-sonarcloud-user-service.webp" width="92%" alt="SonarCloud: user-service">

<sub>**Proves:** SonarCloud shows the issue list for user-service. Quality Gate is not computed yet. Highlighted in the picture: `user-service`, `Not computed`.</sub>

---

<img src="assets/diagrams/stage-5.svg" width="100%" alt="Step 5">

<a id="step-5"></a>

### Step 5: Docker push to Docker Hub

> [!NOTE]
> **Objective.** Build one Docker image per service after the quality gates pass, and push it to Docker Hub.

> [!TIP]
> **Engineering rationale.** Each image gets two tags. The commit SHA is immutable, so any image traces back to exact code. `latest` is a convenience pointer. The job runs only after `unit-test` and `sonar` pass and never on pull requests, so broken or unreviewed code never reaches the registry.

**What I did**

1. Replaced the old docker-build job with a docker-push job (needs: unit-test and sonar).
2. It logs in to Docker Hub with the secrets, builds the image from each service folder and pushes two tags: the commit SHA and latest.
3. The job does not push on pull requests.
4. Checked the YAML with Python (YAML OK), committed and pushed (40d32ab). Run #10 finished with Success in 2m 37s.
5. Docker Hub now had 5 repositories. Each had the tags latest and the commit tag 40d32abf...
6. SonarCloud: all 5 projects Passed.

**Commands: Replace docker-build with docker-push**

```bash
cd ~/projects/HealthCare-APP
git pull
grep -n '^  docker-build:' .github/workflows/healthcare-ci.yml
sed -i '/^  docker-build:/,$d' .github/workflows/healthcare-ci.yml
cat >> .github/workflows/healthcare-ci.yml <<'EOF'
  docker-push:
    name: Docker push - ${{ matrix.service }}
    runs-on: ubuntu-latest
    timeout-minutes: 25
    needs:
      - unit-test
      - sonar
    if: ${{ github.event_name != 'pull_request' }}
    strategy:
      fail-fast: false
      matrix:
        service:
          - appointment-service
          - doctor-service
          - patient-service
          - report-service
          - user-service
    steps:
      - name: Checkout source
        uses: actions/checkout@v4
        timeout-minutes: 5

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
        timeout-minutes: 5

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        timeout-minutes: 5
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push image
        uses: docker/build-push-action@v6
        timeout-minutes: 15
        with:
          context: ./healthcare-microservices/${{ matrix.service }}
          push: true
          tags: |
            ${{ secrets.DOCKER_USERNAME }}/healthcare-${{ matrix.service }}:${{ github.sha }}
            ${{ secrets.DOCKER_USERNAME }}/healthcare-${{ matrix.service }}:latest
EOF
```

| Command | What it does |
|---|---|
| `cd ~/projects/HealthCare-APP` | Changes into the project folder. |
| `git pull` | Brings the local branch up to date with GitHub. |
| `grep -n '^  docker-build:' .github/workflows/healthcare-ci.yml` | Finds the line number of the old `docker-build` job. |
| `sed -i '/^  docker-build:/,$d' .github/workflows/healthcare-ci.yml` | `-i` edits in place. It deletes from the `docker-build` line to the end of the file. |
| `cat >> .github/workflows/healthcare-ci.yml <<'EOF'` | Appends the lines below (up to `EOF`) to the file. The quoted `EOF` stops the shell from expanding `$` and `${{ }}`. |


**Commands: Check YAML, commit, push**

```bash
python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1])); print('YAML OK')" .github/workflows/healthcare-ci.yml
git status --short
git add .github/workflows/healthcare-ci.yml
git commit -m "Push service images to Docker Hub"
git push
```

| Command | What it does |
|---|---|
| `python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1])); print('YAML OK')" .github/workflows/healthcare-ci.yml` | Parses the YAML. It prints `YAML OK` only if the syntax is valid. |
| `git status --short` | Shows changed files in short form. I check this before every commit. |
| `git add .github/workflows/healthcare-ci.yml` | Stages the file for the commit. |
| `git commit -m "Push service images to Docker Hub"` | Creates a commit with the given message. |
| `git push` | Sends the commit to GitHub. For a workflow file, the push starts the run. |


**Workflow `.github/workflows/healthcare-ci.yml`: `docker-push` job (as in the repo)**

```yaml
  docker-push:
    name: Docker push - ${{ matrix.service }}
    runs-on: ubuntu-latest
    timeout-minutes: 25
    needs:
      - unit-test
      - sonar
    if: ${{ github.event_name != 'pull_request' }}
    strategy:
      fail-fast: false
      matrix:
        service:
          - appointment-service
          - doctor-service
          - patient-service
          - report-service
          - user-service
    steps:
      - name: Checkout source
        uses: actions/checkout@v4
        timeout-minutes: 5

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
        timeout-minutes: 5

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        timeout-minutes: 5
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push image
        uses: docker/build-push-action@v6
        timeout-minutes: 15
        with:
          context: ./healthcare-microservices/${{ matrix.service }}
          push: true
          tags: |
            ${{ secrets.DOCKER_USERNAME }}/healthcare-${{ matrix.service }}:${{ github.sha }}
            ${{ secrets.DOCKER_USERNAME }}/healthcare-${{ matrix.service }}:latest
```

<details open><summary><b>Line-by-line explanation</b></summary>

| Line | What it does |
|---|---|
| `L1: docker-push:` | Image job. It starts only after tests and Sonar pass. |
| `L2: name: Docker push - ${{ matrix.service }}` | Name shown for the job in the run graph. |
| `L3: runs-on: ubuntu-latest` | Runs on a GitHub-hosted Ubuntu machine. |
| `L4: timeout-minutes: 25` | Stops the job if it hangs, so no build minutes are wasted. |
| `L5: needs:` | Gate: this job waits for the listed jobs and is skipped if one fails. |
| `L8: if: ${{ github.event_name != 'pull_request' }}` | Never push images from a pull request. |
| `L9: strategy:` | Matrix settings. |
| `L10: fail-fast: false` | One failing service does not cancel the others. I see every result in one run. |
| `L11: matrix:` | One job copy per value. |
| `L12: service:` | The service list. Each name becomes `matrix.service`. |
| `L18: steps:` | Start of the steps. |
| `L20: uses: actions/checkout@v4` | Downloads the repo into the runner. |
| `L21: timeout-minutes: 5` | Same protection for a single step. (also lines 25, 29, 36) |
| `L24: uses: docker/setup-buildx-action@v3` | Sets up Docker Buildx. |
| `L28: uses: docker/login-action@v3` | Logs in to Docker Hub. |
| `L31: username: ${{ secrets.DOCKER_USERNAME }}` | Username from a GitHub secret. |
| `L32: password: ${{ secrets.DOCKER_PASSWORD }}` | Docker Hub access token from a GitHub secret (never a plain password in code). |
| `L35: uses: docker/build-push-action@v6` | Builds the image and pushes it. |
| `L38: context: ./healthcare-microservices/${{ matrix.service }}` | Build context: the service folder with its Dockerfile. |
| `L39: push: true` | Push after the build. |
| `L40: tags: \|` | Two tags are applied: |
| `L42: ${{ secrets.DOCKER_USERNAME }}/healthcare-${{ matrix.service }}:latest` | Moving tag that always points to the newest build. |

</details>


> [!WARNING]
> **Errors hit in this stage and how I fixed them** (full table in section 8)
>
> - Images must never be pushed from a pull request → `if: github.event_name != 'pull_request'` on the job.

**Screenshots for step 5: 14, in the order I did the work**

**5.1 Add docker-push job** · *VS Code*

<img src="assets/screenshots/s05-add-docker-push-job.webp" width="92%" alt="Add docker-push job">

<sub>**Proves:** I used grep, sed and cat >> to put the docker-push job in healthcare-ci.yml. Highlighted in the picture: `grep -n`, `sed -i`, `cat >> .github/workflows/healthcare-ci.yml`, `docker-push`.</sub>

**5.2 Check YAML, commit** · *VS Code*

<img src="assets/screenshots/s05-check-yaml-commit.webp" width="92%" alt="Check YAML, commit">

<sub>**Proves:** grep lists the jobs (unit-test, sonar, docker-push). Python checks the YAML: YAML OK. Then git commit. Highlighted in the picture: `YAML OK`, `git commit -m`, `yaml.safe_load`, `git add`.</sub>

**5.3 Push 40d32ab** · *VS Code*

<img src="assets/screenshots/s05-push-40d32ab.webp" width="92%" alt="Push 40d32ab">

<sub>**Proves:** Pushed to master (cce6464..40d32ab). Highlighted in the picture: `40d32ab`, `git push`, `master -> master`.</sub>

**5.4 Run #10: Push service images to Docker Hub** · *Browser*

<img src="assets/screenshots/s05-run-10-push-service-images-to-docker-hub.webp" width="92%" alt="Run #10: Push service images to Docker Hub">

<sub>**Proves:** After I added the docker-push job and pushed, run #10 started. Highlighted in the picture: `Push service images to Docker Hub`, `In progress`, `#10`.</sub>

**5.5 Run #10 in progress** · *Browser*

<img src="assets/screenshots/s05-run-10-in-progress.webp" width="92%" alt="Run #10 in progress">

<sub>**Proves:** unit-test done, sonar running, docker-push waiting for sonar (needs). Highlighted in the picture: `Waiting for pending jobs`, `4/5 jobs completed`.</sub>

**5.6 Run #10 = Success (2m 37s)** · *Browser*

<img src="assets/screenshots/s05-run-10-success-2m-37s.webp" width="92%" alt="Run #10 = Success (2m 37s)">

<sub>**Proves:** All three stages finished. Commit 40d32ab. 5 artifacts. Highlighted in the picture: `Success`, `2m 37s`, `40d32ab`.</sub>

**5.7 Two runs, both green** · *Browser*

<img src="assets/screenshots/s05-two-runs-both-green.webp" width="92%" alt="Two runs, both green">

<sub>**Proves:** Run #10 (2m 37s) and run #9 (55 s). Legacy baseline workflows are Disabled. Highlighted in the picture: `2m 37s`, `55s`, `Disabled`.</sub>

**5.8 Docker Hub: 5 new repositories** · *Browser*

<img src="assets/screenshots/s05-docker-hub-5-new-repositories.webp" width="92%" alt="Docker Hub: 5 new repositories">

<sub>**Proves:** Docker Hub shows healthcare-patient, report, doctor, user and appointment services, pushed 2 minutes ago. Highlighted in the picture: `healthcare-w+-service`.</sub>

**5.9 Docker Hub: doctor-service** · *Browser*

<img src="assets/screenshots/s05-docker-hub-doctor-service.webp" width="92%" alt="Docker Hub: doctor-service">

<sub>**Proves:** Repository healthcare-doctor-service, size 107.7 MB, tag latest pushed 3 minutes ago. Highlighted in the picture: `healthcare-doctor-service`, `107.7 MB`, `latest`.</sub>

**5.10 Docker Hub: two tags** · *Browser*

<img src="assets/screenshots/s05-docker-hub-two-tags.webp" width="92%" alt="Docker Hub: two tags">

<sub>**Proves:** Two tags: latest and the commit-ID tag 40d32abf... Highlighted in the picture: `latest`, `40d32abfb2b816603`.</sub>

**5.11 SonarCloud: Passed (1)** · *Browser*

<img src="assets/screenshots/s05-sonarcloud-passed-1.webp" width="92%" alt="SonarCloud: Passed (1)">

<sub>**Proves:** patient-service and report-service: Quality Gate Passed. Highlighted in the picture: `Passed`.</sub>

**5.12 SonarCloud: Passed (2)** · *Browser*

<img src="assets/screenshots/s05-sonarcloud-passed-2.webp" width="92%" alt="SonarCloud: Passed (2)">

<sub>**Proves:** appointment-service and doctor-service: Passed. Highlighted in the picture: `Passed`.</sub>

**5.13 SonarCloud: all 5 Passed** · *Browser*

<img src="assets/screenshots/s05-sonarcloud-all-5-passed.webp" width="92%" alt="SonarCloud: all 5 Passed">

<sub>**Proves:** All 5 projects Passed. user-service still shows Security D with 1 issue. Highlighted in the picture: `Passed`, `user-service`.</sub>

**5.14 The 1 Sonar issue** · *Browser*

<img src="assets/screenshots/s05-the-1-sonar-issue.webp" width="92%" alt="The 1 Sonar issue">

<sub>**Proves:** SonarCloud lists a review item in SecurityConfig.java. The Quality Gate still passes. Highlighted in the picture: `csrf().disable`, `csrf`, `Make sure disabling Spring Security`.</sub>

---

<img src="assets/diagrams/stage-6.svg" width="100%" alt="Step 6">

<a id="step-6"></a>

### Step 6: Path-based CI and the duplicate-run fix

> [!NOTE]
> **Objective.** Build only the services whose folders changed, and stop duplicate runs.

> [!TIP]
> **Engineering rationale.** In a monorepo, a change in one service should not rebuild all five. `dorny/paths-filter` finds the changed folders and feeds a dynamic matrix. A count of `0` skips the other jobs. Disabling the two legacy baseline workflows and making the full pipeline manual-only removed duplicate runs and duplicate image pushes.

**What I did**

1. Wrote healthcare-path-ci.yml. A detect-changes job (dorny/paths-filter) finds which service folders changed. Its list feeds the matrix of the other jobs.
2. First problem: the the legacy baseline version skipped every job because it read steps.filter.outputs.count, which does not exist. I count the list with jq length instead.
3. Run #4 (commit eeb880c) built all 5 services, because the workflow file lists itself as a trigger path. Success in 2m 23s.
4. Test: I changed only doctor-service (commit b1dc86d). Run #5 built, tested, scanned and pushed doctor-service only. Success in 2m 48s.
5. Second problem: two workflows ran for the same commit (HealthCare CI #12 and Path CI #5). Fix: disabled the two legacy baseline workflows and made healthcare-ci.yml manual only (commit 180837b).
6. Test again (commit 4a057b7): run #6 ran only the Path CI. Success in 2m 33s. Docker Hub got the new tag 4a057b76...

**Commands: Create the path workflow**

```bash
cd ~/projects/HealthCare-APP
git pull
ls .github/workflows
cat > .github/workflows/healthcare-path-ci.yml <<'EOF'
name: HealthCare Path CI - Jhansi

on:
  push:
    branches:
      - main
      - master
    paths:
      - "healthcare-microservices/appointment-service/**"
      - "healthcare-microservices/doctor-service/**"
      - "healthcare-microservices/patient-service/**"
      - "healthcare-microservices/report-service/**"
      - "healthcare-microservices/user-service/**"
      - ".github/workflows/healthcare-path-ci.yml"
  pull_request:
    paths:
      - "healthcare-microservices/appointment-service/**"
      - "healthcare-microservices/doctor-service/**"
      - "healthcare-microservices/patient-service/**"
      - "healthcare-microservices/report-service/**"
      - "healthcare-microservices/user-service/**"
      - ".github/workflows/healthcare-path-ci.yml"
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: read

env:
  JAVA_VERSION: "17"
  SONAR_ORGANIZATION: ${{ vars.SONAR_ORGANIZATION || github.repository_owner }}

jobs:
  detect-changes:
    name: Detect changed services
    runs-on: ubuntu-latest
    timeout-minutes: 10
    outputs:
      services: ${{ steps.service-matrix.outputs.services }}
      service_count: ${{ steps.service-matrix.outputs.service_count }}
    steps:
      - name: Checkout source
        uses: actions/checkout@v4
        timeout-minutes: 5

      - name: Detect changed service paths
        id: filter
        if: ${{ github.event_name != 'workflow_dispatch' }}
        uses: dorny/paths-filter@v3
        timeout-minutes: 3
        with:
          filters: |
            appointment-service:
              - "healthcare-microservices/appointment-service/**"
              - ".github/workflows/healthcare-path-ci.yml"
            doctor-service:
              - "healthcare-microservices/doctor-service/**"
              - ".github/workflows/healthcare-path-ci.yml"
            patient-service:
              - "healthcare-microservices/patient-service/**"
              - ".github/workflows/healthcare-path-ci.yml"
            report-service:
              - "healthcare-microservices/report-service/**"
              - ".github/workflows/healthcare-path-ci.yml"
            user-service:
              - "healthcare-microservices/user-service/**"
              - ".github/workflows/healthcare-path-ci.yml"

      - name: Build service matrix
        id: service-matrix
        timeout-minutes: 1
        env:
          CHANGED_SERVICES: ${{ steps.filter.outputs.changes }}
        run: |
          if [ "${{ github.event_name }}" = "workflow_dispatch" ]; then
            echo 'services=["appointment-service","doctor-service","patient-service","report-service","user-service"]' >> "$GITHUB_OUTPUT"
            echo 'service_count=5' >> "$GITHUB_OUTPUT"
          else
            echo "services=${CHANGED_SERVICES:-[]}" >> "$GITHUB_OUTPUT"
            echo "service_count=$(echo "${CHANGED_SERVICES:-[]}" | jq length)" >> "$GITHUB_OUTPUT"
          fi

  unit-test:
    name: Unit tests - ${{ matrix.service }}
    runs-on: ubuntu-latest
    timeout-minutes: 20
    needs: detect-changes
    if: ${{ needs.detect-changes.outputs.service_count != '0' }}
    strategy:
      fail-fast: false
      matrix:
        service: ${{ fromJSON(needs.detect-changes.outputs.services) }}
    defaults:
      run:
        working-directory: healthcare-microservices/${{ matrix.service }}
    steps:
      - name: Checkout source
        uses: actions/checkout@v4
        timeout-minutes: 5

      - name: Set up JDK
        uses: actions/setup-java@v4
        timeout-minutes: 5
        with:
          distribution: temurin
          java-version: ${{ env.JAVA_VERSION }}
          cache: maven

      - name: Run unit tests
        timeout-minutes: 10
        run: mvn -B -ntp test

  sonar:
    name: Sonar analysis - ${{ matrix.service }}
    runs-on: ubuntu-latest
    timeout-minutes: 25
    needs:
      - detect-changes
      - unit-test
    if: ${{ needs.detect-changes.outputs.service_count != '0' }}
    env:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
    strategy:
      fail-fast: false
      matrix:
        service: ${{ fromJSON(needs.detect-changes.outputs.services) }}
    defaults:
      run:
        working-directory: healthcare-microservices/${{ matrix.service }}
    steps:
      - name: Checkout source
        uses: actions/checkout@v4
        timeout-minutes: 5
        with:
          fetch-depth: 0

      - name: Set up JDK 21 for Sonar
        uses: actions/setup-java@v4
        timeout-minutes: 5
        with:
          distribution: temurin
          java-version: "21"
          cache: maven

      - name: Run tests and Sonar analysis
        if: ${{ env.SONAR_TOKEN != '' }}
        timeout-minutes: 15
        run: >
          mvn -B -ntp verify
          org.sonarsource.scanner.maven:sonar-maven-plugin:sonar
          -Dsonar.host.url=https://sonarcloud.io
          -Dsonar.organization=${{ env.SONAR_ORGANIZATION }}
          -Dsonar.projectKey=${{ env.SONAR_ORGANIZATION }}_${{ matrix.service }}
          -Dsonar.projectName=${{ matrix.service }}

      - name: Skip Sonar analysis
        if: ${{ env.SONAR_TOKEN == '' }}
        timeout-minutes: 1
        run: echo "SONAR_TOKEN is not configured; skipping Sonar analysis."

  docker-push:
    name: Docker push - ${{ matrix.service }}
    runs-on: ubuntu-latest
    timeout-minutes: 25
    needs:
      - detect-changes
      - unit-test
      - sonar
    if: ${{ needs.detect-changes.outputs.service_count != '0' && github.event_name != 'pull_request' }}
    strategy:
      fail-fast: false
      matrix:
        service: ${{ fromJSON(needs.detect-changes.outputs.services) }}
    steps:
      - name: Checkout source
        uses: actions/checkout@v4
        timeout-minutes: 5

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
        timeout-minutes: 5

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        timeout-minutes: 5
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push image
        uses: docker/build-push-action@v6
        timeout-minutes: 15
        with:
          context: ./healthcare-microservices/${{ matrix.service }}
          push: true
          tags: |
            ${{ secrets.DOCKER_USERNAME }}/healthcare-${{ matrix.service }}:${{ github.sha }}
            ${{ secrets.DOCKER_USERNAME }}/healthcare-${{ matrix.service }}:latest
EOF
```

| Command | What it does |
|---|---|
| `cd ~/projects/HealthCare-APP` | Changes into the project folder. |
| `git pull` | Brings the local branch up to date with GitHub. |
| `ls .github/workflows` | Lists the workflow files that already exist. |
| `cat > .github/workflows/healthcare-path-ci.yml <<'EOF'` | Writes the lines below (up to `EOF`) into a new file. The quoted `EOF` stops shell expansion. |


**Commands: Check YAML, commit, push**

```bash
python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1])); print('YAML OK')" .github/workflows/healthcare-path-ci.yml
git add .github/workflows/healthcare-path-ci.yml
git commit -m "Add HealthCare path-based CI workflow"
git push
```

| Command | What it does |
|---|---|
| `python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1])); print('YAML OK')" .github/workflows/healthcare-path-ci.yml` | Parses the YAML. It prints `YAML OK` only if the syntax is valid. |
| `git add .github/workflows/healthcare-path-ci.yml` | Stages the file for the commit. |
| `git commit -m "Add HealthCare path-based CI workflow"` | Creates a commit with the given message. |
| `git push` | Sends the commit to GitHub. For a workflow file, the push starts the run. |


**Commands: Test the path trigger**

```bash
echo "# path test" >> healthcare-microservices/doctor-service/README.md
git add healthcare-microservices/doctor-service/README.md
git commit -m "Test path trigger on doctor-service"
git push
```

| Command | What it does |
|---|---|
| `echo "# path test" >> healthcare-microservices/doctor-service/README.md` | Appends one line to a file inside `doctor-service` only. Only that service folder changes. |
| `git add healthcare-microservices/doctor-service/README.md` | Stages the file for the commit. |
| `git commit -m "Test path trigger on doctor-service"` | Creates a commit with the given message. |
| `git push` | Sends the commit to GitHub. For a workflow file, the push starts the run. |


**Commands: Make the full CI manual-only**

```bash
git diff --stat
git add .github/workflows/healthcare-path-ci.yml
git commit -m "Make full CI manual-only; path CI handles pushes"
git push
```

| Command | What it does |
|---|---|
| `git diff --stat` | Shows which files changed and how many lines, before I commit. |
| `git add .github/workflows/healthcare-path-ci.yml` | Stages the file for the commit. |
| `git commit -m "Make full CI manual-only; path CI handles pushes"` | Creates a commit with the given message. |
| `git push` | Sends the commit to GitHub. For a workflow file, the push starts the run. |


**Workflow `.github/workflows/healthcare-path-ci.yml`: full file** (the file was written by the `cat > ... <<'EOF'` command above)

<details open><summary><b>Line-by-line explanation</b></summary>

| Line | What it does |
|---|---|
| `L1: name: HealthCare Path CI - Jhansi` | Name shown in the Actions tab. |
| `L4: push:` | Starts the workflow on a push. |
| `L5: branches:` | Only pushes to `main` or `master` count. |
| `L8: paths:` | Only changes inside these paths start the run (the service folders and this workflow file). (also lines 16) |
| `L15: pull_request:` | Also runs for pull requests with the same path rule. No image is pushed on pull requests. |
| `L25: permissions:` | Sets the token permissions for the whole workflow. |
| `L26: contents: read` | Least privilege: the `GITHUB_TOKEN` can only read the repo. |
| `L27: pull-requests: read` | Read-only access to pull request data. |
| `L30: JAVA_VERSION: "17"` | One place to set the Java version for the build. |
| `L31: SONAR_ORGANIZATION: ${{ vars.SONAR_ORGANIZATION \|\| github.repository_owner }}` | Reads the Sonar organization from the repo variable, and falls back to the repo owner. |
| `L33: jobs:` | Start of the job list. |
| `L34: detect-changes:` | Job 1: decide which services changed. |
| `L35: name: Detect changed services` | Name shown for the job in the run graph. (also lines 84, 114, 162) |
| `L36: runs-on: ubuntu-latest` | Runs on a GitHub-hosted Ubuntu machine. (also lines 85, 115, 163) |
| `L37: timeout-minutes: 10` | Stops the job if it hangs, so no build minutes are wasted. (also lines 86, 116, 164) |
| `L38: outputs:` | Values this job hands to the next jobs. |
| `L39: services: ${{ steps.service-matrix.outputs.services }}` | JSON list of changed services. It feeds the matrix. |
| `L40: service_count: ${{ steps.service-matrix.outputs.service_count }}` | How many services changed. `0` skips the other jobs. |
| `L41: steps:` | Start of the steps. (also lines 96, 130, 174) |
| `L43: uses: actions/checkout@v4` | Downloads the repo into the runner. (also lines 98, 132, 176) |
| `L44: timeout-minutes: 5` | Same protection for a single step. (also lines 50, 71, 99, 103, 110, 133, 139, 147, 158, 177, 181, 185, 192) |
| `L47: id: filter` | Id used to read this step's outputs later. |
| `L48: if: ${{ github.event_name != 'workflow_dispatch' }}` | Skip the filter on a manual run. A manual run builds all 5. |
| `L49: uses: dorny/paths-filter@v3` | Action that compares the changed files with the filters below. |
| `L52: filters: \|` | One filter per service. A service counts as changed if its folder or this workflow file changed. |
| `L73: CHANGED_SERVICES: ${{ steps.filter.outputs.changes }}` | Passes the filter result (a JSON list) into the script. |
| `L74: run: \|` | Multi-line shell script follows. |
| `L75: if [ "${{ github.event_name }}" = "workflow_dispatch" ]; then` | Manual run: build all 5 services. |
| `L76: echo 'services=["appointment-service","doctor-service","patient-service","report-service","user-service"]' >> "$GITHUB_OUTPUT"` | Writes the full service list to the job output. |
| `L77: echo 'service_count=5' >> "$GITHUB_OUTPUT"` | Sets the count to 5. |
| `L79: echo "services=${CHANGED_SERVICES:-[]}" >> "$GITHUB_OUTPUT"` | Writes the changed services (or an empty list) to the job output. |
| `L80: echo "service_count=$(echo "${CHANGED_SERVICES:-[]}" \| jq length)" >> "$GITHUB_OUTPUT"` | Counts the list with `jq length`. This replaced the broken `outputs.count`, which does not exist. |
| `L83: unit-test:` | Test job, one copy per service (matrix). |
| `L87: needs: detect-changes` | Gate: this job waits for the listed jobs and is skipped if one fails. (also lines 117, 165) |
| `L88: if: ${{ needs.detect-changes.outputs.service_count != '0' }}` | Skip the job when no service changed. (also lines 120, 169) |
| `L89: strategy:` | Matrix settings. (also lines 123, 170) |
| `L90: fail-fast: false` | One failing service does not cancel the others. I see every result in one run. (also lines 124, 171) |
| `L91: matrix:` | One job copy per value. (also lines 125, 172) |
| `L92: service: ${{ fromJSON(needs.detect-changes.outputs.services) }}` | Builds the matrix from the JSON list made by `detect-changes`. (also lines 126, 173) |
| `L93: defaults:` | Default settings for every `run` step in the job. (also lines 127) |
| `L94: run:` | Applies to `run:` steps. (also lines 128) |
| `L95: working-directory: healthcare-microservices/${{ matrix.service }}` | Every shell step starts inside the service folder. (also lines 129) |
| `L102: uses: actions/setup-java@v4` | Installs the JDK. (also lines 138) |
| `L105: distribution: temurin` | Eclipse Temurin JDK build. (also lines 141) |
| `L106: java-version: ${{ env.JAVA_VERSION }}` | Java 17 for the application build. |
| `L107: cache: maven` | Caches `~/.m2`, so later runs download fewer dependencies. (also lines 143) |
| `L111: run: mvn -B -ntp test` | `-B` batch mode. `-ntp` hides download progress. `test` runs the unit tests. |
| `L113: sonar:` | Quality job. It starts only after the tests pass. |
| `L121: env:` | Job-level environment variables. |
| `L122: SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}` | Reads the token from the GitHub secret. It is masked in logs. |
| `L135: fetch-depth: 0` | Fetches the full Git history. Sonar needs it for blame and new-code detection. |
| `L142: java-version: "21"` | JDK 21, because the Sonar scanner needs a newer Java. |
| `L146: if: ${{ env.SONAR_TOKEN != '' }}` | Run the scan only when the token exists. |
| `L148: run: >` | Folded multi-line command: the lines below form one `mvn` command. |
| `L149: mvn -B -ntp verify` | `verify` runs the tests and checks, then the Sonar Maven plugin uploads the analysis. |
| `L151: -Dsonar.host.url=https://sonarcloud.io` | Sends the analysis to SonarCloud. |
| `L152: -Dsonar.organization=${{ env.SONAR_ORGANIZATION }}` | Sonar organization. |
| `L153: -Dsonar.projectKey=${{ env.SONAR_ORGANIZATION }}_${{ matrix.service }}` | One Sonar project per service: `<org>_<service>`. |
| `L154: -Dsonar.projectName=${{ matrix.service }}` | Display name in SonarCloud. |
| `L157: if: ${{ env.SONAR_TOKEN == '' }}` | Otherwise print a skip message instead of failing. |
| `L159: run: echo "SONAR_TOKEN is not configured; skipping Sonar analysis."` | Message printed when no token is set. |
| `L161: docker-push:` | Image job. It starts only after tests and Sonar pass. |
| `L180: uses: docker/setup-buildx-action@v3` | Sets up Docker Buildx. |
| `L184: uses: docker/login-action@v3` | Logs in to Docker Hub. |
| `L187: username: ${{ secrets.DOCKER_USERNAME }}` | Username from a GitHub secret. |
| `L188: password: ${{ secrets.DOCKER_PASSWORD }}` | Docker Hub access token from a GitHub secret (never a plain password in code). |
| `L191: uses: docker/build-push-action@v6` | Builds the image and pushes it. |
| `L194: context: ./healthcare-microservices/${{ matrix.service }}` | Build context: the service folder with its Dockerfile. |
| `L195: push: true` | Push after the build. |
| `L196: tags: \|` | Two tags are applied: |
| `L198: ${{ secrets.DOCKER_USERNAME }}/healthcare-${{ matrix.service }}:latest` | Moving tag that always points to the newest build. |

</details>


> [!WARNING]
> **Errors hit in this stage and how I fixed them** (full table in section 8)
>
> - Every job skipped → `outputs.count` does not exist; counted the list with `jq length`.
> - Two workflows on one push → disabled the two legacy baseline workflows and made `healthcare-ci.yml` manual-only (commit `180837b`).

**Screenshots for step 6: 25, in the order I did the work**

**6.1 Write healthcare-path-ci.yml** · *VS Code*

<img src="assets/screenshots/s06-write-healthcare-path-ci-yml.webp" width="92%" alt="Write healthcare-path-ci.yml">

<sub>**Proves:** cat > .github/workflows/healthcare-path-ci.yml with push paths for the 5 service folders. Highlighted in the picture: `cat > .github/workflows/healthcare-path-ci.yml`, `healthcare-microservices/w+-service/**`.</sub>

**6.2 Check and commit the path workflow** · *VS Code*

<img src="assets/screenshots/s06-check-and-commit-the-path-workflow.webp" width="92%" alt="Check and commit the path workflow">

<sub>**Proves:** grep jobs, YAML OK, commit eeb880c with 198 insertions. Highlighted in the picture: `YAML OK`, `eeb880c`, `198 insertions`, `git push`.</sub>

**6.3 Path test commit** · *VS Code*

<img src="assets/screenshots/s06-path-test-commit.webp" width="92%" alt="Path test commit">

<sub>**Proves:** git add / commit / push: 'Test path trigger on doctor-service' (b1dc86d). Highlighted in the picture: `git commit -m`, `b1dc86d`, `git push`.</sub>

**6.4 Push, then the Python edit** · *VS Code*

<img src="assets/screenshots/s06-push-then-the-python-edit.webp" width="92%" alt="Push, then the Python edit">

<sub>**Proves:** Push eeb880c..b1dc86d. Next a small Python script changes the trigger lines in the file. Highlighted in the picture: `b1dc86d`, `python3 - <<`.</sub>

**6.5 Path CI run #4 queued** · *Browser*

<img src="assets/screenshots/s06-path-ci-run-4-queued.webp" width="92%" alt="Path CI run #4 queued">

<sub>**Proves:** Commit eeb880c queued. detect-changes decides which services to build. Highlighted in the picture: `Queued`, `eeb880c`, `Detect changed services`.</sub>

**6.6 Path CI run #4 starts** · *Browser*

<img src="assets/screenshots/s06-path-ci-run-4-starts.webp" width="92%" alt="Path CI run #4 starts">

<sub>**Proves:** 'HealthCare Path CI' started with detect-changes first, then unit tests per service. Highlighted in the picture: `Detect changed services`, `In progress`, `path-based CI workflow`.</sub>

**6.7 Path CI run #4 = Success (2m 23s)** · *Browser*

<img src="assets/screenshots/s06-path-ci-run-4-success-2m-23s.webp" width="92%" alt="Path CI run #4 = Success (2m 23s)">

<sub>**Proves:** All services were built this time because the path workflow lists its own file as a trigger. Highlighted in the picture: `Success`, `2m 23s`, `Detect changed services`.</sub>

**6.8 Docker Hub: appointment-service** · *Browser*

<img src="assets/screenshots/s06-docker-hub-appointment-service.webp" width="92%" alt="Docker Hub: appointment-service">

<sub>**Proves:** Tags: latest. Pushed 2 minutes ago. Highlighted in the picture: `healthcare-appointment-service`, `latest`.</sub>

**6.9 Docker Hub: 3 tags** · *Browser*

<img src="assets/screenshots/s06-docker-hub-3-tags.webp" width="92%" alt="Docker Hub: 3 tags">

<sub>**Proves:** latest, eeb880c... and 40d32abf... (SHA tags). Highlighted in the picture: `latest`, `eeb880c`, `40d32abf`.</sub>

**6.10 Duplicate runs problem** · *Browser*

<img src="assets/screenshots/s06-duplicate-runs-problem.webp" width="92%" alt="Duplicate runs problem">

<sub>**Proves:** Two runs for the same commit (HealthCare CI #12 and Path CI #5). Both workflows were running on every push. Highlighted in the picture: `Test path trigger on doctor-service`, `#12`, `#5`.</sub>

**6.11 Path trigger: only doctor-service** · *Browser*

<img src="assets/screenshots/s06-path-trigger-only-doctor-service.webp" width="92%" alt="Path trigger: only doctor-service">

<sub>**Proves:** I changed only doctor-service. The jobs list shows doctor-service only. Highlighted in the picture: `doctor-service`, `Detect changed services`.</sub>

**6.12 Path run #5 = Success (2m 48s)** · *Browser*

<img src="assets/screenshots/s06-path-run-5-success-2m-48s.webp" width="92%" alt="Path run #5 = Success (2m 48s)">

<sub>**Proves:** Only doctor-service was built, tested, scanned and pushed. Highlighted in the picture: `Success`, `2m 48s`, `doctor-service`.</sub>

**6.13 Docker Hub: doctor-service, 4 tags** · *Browser*

<img src="assets/screenshots/s06-docker-hub-doctor-service-4-tags.webp" width="92%" alt="Docker Hub: doctor-service, 4 tags">

<sub>**Proves:** Repository size 182 MB. 4 tags. Highlighted in the picture: `4 tag`, `182 MB`.</sub>

**6.14 Docker Hub tag list** · *Browser*

<img src="assets/screenshots/s06-docker-hub-tag-list.webp" width="92%" alt="Docker Hub tag list">

<sub>**Proves:** latest, b1dc86d..., eeb880c..., 40d32abf... Highlighted in the picture: `latest`, `b1dc86d`, `eeb880c`, `40d32abf`.</sub>

**6.15 Actions list: both success** · *Browser*

<img src="assets/screenshots/s06-actions-list-both-success.webp" width="92%" alt="Actions list: both success">

<sub>**Proves:** 6 workflow runs, the latest two are green. Highlighted in the picture: `2m 48s`, `Test path trigger on doctor-service`.</sub>

**6.16 Python script: CHANGED** · *VS Code*

<img src="assets/screenshots/s06-python-script-changed.webp" width="92%" alt="Python script: CHANGED">

<sub>**Proves:** The script replaces the 'on:' block in healthcare-path-ci.yml. It printed CHANGED. Highlighted in the picture: `CHANGED`, `python3`.</sub>

**6.17 Make the full CI manual-only** · *VS Code*

<img src="assets/screenshots/s06-make-the-full-ci-manual-only.webp" width="92%" alt="Make the full CI manual-only">

<sub>**Proves:** git diff --stat, then commit 180837b 'Make full CI manual-only; path CI handles pushes'. Highlighted in the picture: `git diff --stat`, `180837b`, `git commit -m`.</sub>

**6.18 Push 180837b** · *VS Code*

<img src="assets/screenshots/s06-push-180837b.webp" width="92%" alt="Push 180837b">

<sub>**Proves:** Pushed 180837b..4a057b7. This ended the duplicate runs. Highlighted in the picture: `180837b`, `4a057b7`, `git push`.</sub>

**6.19 Run #6 queued** · *Browser*

<img src="assets/screenshots/s06-run-6-queued.webp" width="92%" alt="Run #6 queued">

<sub>**Proves:** Run #6 'Test path trigger on doctor-service' for commit 4a057b7. Only the Path CI ran this time. Highlighted in the picture: `Queued`, `4a057b7`, `#6`.</sub>

**6.20 Run #6 in progress** · *Browser*

<img src="assets/screenshots/s06-run-6-in-progress.webp" width="92%" alt="Run #6 in progress">

<sub>**Proves:** detect-changes done, unit test and sonar for doctor-service. Highlighted in the picture: `In progress`, `Detect changed services`.</sub>

**6.21 Run #6: Docker push running** · *Browser*

<img src="assets/screenshots/s06-run-6-docker-push-running.webp" width="92%" alt="Run #6: Docker push running">

<sub>**Proves:** docker push for doctor-service is the last job. Highlighted in the picture: `Docker push - doctor-service`, `In progress`.</sub>

**6.22 Run #6 = Success (2m 33s)** · *Browser*

<img src="assets/screenshots/s06-run-6-success-2m-33s.webp" width="92%" alt="Run #6 = Success (2m 33s)">

<sub>**Proves:** The duplicate runs are gone. One workflow, one run. Highlighted in the picture: `Success`, `2m 33s`, `4a057b7`.</sub>

**6.23 Docker Hub: 5 tags, 200.6 MB** · *Browser*

<img src="assets/screenshots/s06-docker-hub-5-tags-200-6-mb.webp" width="92%" alt="Docker Hub: 5 tags, 200.6 MB">

<sub>**Proves:** doctor-service now has 5 tags. Size 200.6 MB. Highlighted in the picture: `200.6 MB`, `5 tag`.</sub>

**6.24 Docker Hub: tag with 4a057b76** · *Browser*

<img src="assets/screenshots/s06-docker-hub-tag-with-4a057b76.webp" width="92%" alt="Docker Hub: tag with 4a057b76">

<sub>**Proves:** New tag 4a057b76... on top of latest. Highlighted in the picture: `4a057b76`, `4a057b7`, `latest`.</sub>

**6.25 SonarCloud: doctor-service re-scanned** · *Browser*

<img src="assets/screenshots/s06-sonarcloud-doctor-service-re-scanned.webp" width="92%" alt="SonarCloud: doctor-service re-scanned">

<sub>**Proves:** doctor-service was analysed again (15:32 run). Passed. Highlighted in the picture: `doctor-service`, `Passed`.</sub>

---

<img src="assets/diagrams/stage-7.svg" width="100%" alt="Step 7">

<a id="step-7"></a>

### Step 7: Self-hosted runner on AWS EC2

> [!NOTE]
> **Objective.** Run a job on my own server, a self-hosted runner on AWS EC2.

> [!TIP]
> **Engineering rationale.** A self-hosted runner gives control over the machine, the tools and the cost. A `java-build` label routes only my job to it. On a public repo this is a risk, so the workflow is manual-only, fork pull requests need approval, and the token is read-only. The server is stopped when idle.

**What I did**

1. Started an EC2 instance github-runner-java (t3.micro, Ubuntu 24.04 LTS).
2. Logged in over SSH and installed Git, curl, unzip, OpenJDK 17, Maven and Docker.
3. Fixed "docker permission denied" by adding the ubuntu user to the docker group and logging in again.
4. Checked the repo settings for safety: a public repo with a self-hosted runner is risky, so fork pull requests need approval ("Require approval for all external contributors") and the workflow token is read-only.
5. Downloaded the GitHub runner (version 2.338.2), registered it with name ec2-java-build and label java-build, and installed it as a service (svc.sh). The Runners page showed it as Idle.
6. Wrote healthcare-selfhosted-ci.yml with runs-on: [self-hosted, linux, java-build]. Manual start only. Committed ac65b24.
7. First attempt failed with "No space left on device". I freed space and grew the disk from 8 to 20 GiB (growpart, resize2fs), then re-ran.
8. Run #1 (attempt 2): Success in 1m 33s. The runner page showed the active job and then 29 s. Run #2: Success in 35 s.
9. At the end the runner shows Offline because the EC2 machine is switched off to save cost.

**Commands: Install tools on EC2**

```bash
java -version
mvn -v
sudo apt install -y git curl unzip openjdk-17-jdk maven
sudo apt install -y docker.io docker-buildx
sudo systemctl enable --now docker
```

| Command | What it does |
|---|---|
| `java -version` | Prints the version. A version line proves the tool is installed and on the PATH. |
| `mvn -v` | Prints the version. A version line proves the tool is installed and on the PATH. |
| `sudo apt install -y git curl unzip openjdk-17-jdk maven` | Installs the Java 17 JDK and Maven. These build the services. |
| `sudo apt install -y docker.io docker-buildx` | Installs the Docker engine and the Buildx plugin. |
| `sudo systemctl enable --now docker` | `enable` starts Docker at every boot. `--now` also starts it right away. |


**Commands: Let the ubuntu user run Docker**

```bash
docker run hello-world      # permission denied
sudo usermod -aG docker ubuntu
exit                          # log out, log in again
docker run hello-world      # works
```

| Command | What it does |
|---|---|
| `docker run hello-world      # permission denied` | Runs a tiny test container. It proves the daemon, the image pull and the container start all work. |
| `sudo usermod -aG docker ubuntu` | `-G docker` sets the group, `-a` appends so other groups stay. Lets the `ubuntu` user run Docker without sudo. |
| `exit                          # log out, log in again` | Logs out so the new group membership is loaded at the next login. |
| `docker run hello-world      # works` | Runs a tiny test container. It proves the daemon, the image pull and the container start all work. |


**Commands: Download the runner**

```bash
mkdir -p ~/actions-runner && cd ~/actions-runner
VER=$(curl -s https://api.github.com/repos/actions/runner/releases/latest | grep '"tag_name"' | cut -d '"' -f4 | tr -d v)
echo $VER
curl -o runner.tar.gz -L https://github.com/actions/runner/releases/download/v$VER/actions-runner-linux-x64-$VER.tar.gz
tar xzf runner.tar.gz
ls
```

| Command | What it does |
|---|---|
| `mkdir -p ~/actions-runner && cd ~/actions-runner` | Creates the runner folder (`-p` ignores it if it exists) and enters it. |
| `VER=$(curl -s https://api.github.com/repos/actions/runner/releases/latest \| grep '"tag_name"' \| cut -d '"' -f4 \| tr -d v)` | Reads the latest runner version from the GitHub API. `grep` finds the tag line, `cut -d '"' -f4` takes the 4th quoted field, `tr -d v` removes the leading `v`. |
| `echo $VER` | Prints the version number to check it. |
| `curl -o runner.tar.gz -L https://github.com/actions/runner/releases/download/v$VER/actions-runner-linux-x64-$VER.tar.gz` | `-o` saves to a file. `-L` follows redirects. Downloads the runner package. |
| `tar xzf runner.tar.gz` | `x` extract, `z` gzip, `f` file. Unpacks the runner. |
| `ls` | Lists the unpacked runner files. |


**Commands: Register and start as a service**

```bash
./config.sh --url https://github.com/Jhansi-112/HealthCare-APP --token <registration-token-from-GitHub>
# runner name: ec2-java-build    label: java-build
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
```

| Command | What it does |
|---|---|
| `./config.sh --url https://github.com/Jhansi-112/HealthCare-APP --token <registration-token-from-GitHub>` | Registers this server as a runner for the repo. The one-time token comes from the GitHub "Add new self-hosted runner" page and is never saved or shared. |
| `# runner name: ec2-java-build    label: java-build` | Answers given at the prompts: runner name `ec2-java-build`, label `java-build`. |
| `sudo ./svc.sh install` | Installs the runner as a systemd service. |
| `sudo ./svc.sh start` | Starts the runner service. |
| `sudo ./svc.sh status` | Shows that the service is active. |


**Commands: Workflow file: commit and push**

```bash
python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1])); print('YAML OK')" .github/workflows/healthcare-selfhosted-ci.yml
git add .github/workflows/healthcare-selfhosted-ci.yml
git commit -m "Add manual workflow that runs on the self-hosted EC2 runner"
git push
```

| Command | What it does |
|---|---|
| `python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1])); print('YAML OK')" .github/workflows/healthcare-selfhosted-ci.yml` | Parses the YAML. It prints `YAML OK` only if the syntax is valid. |
| `git add .github/workflows/healthcare-selfhosted-ci.yml` | Stages the file for the commit. |
| `git commit -m "Add manual workflow that runs on the self-hosted EC2 runner"` | Creates a commit with the given message. |
| `git push` | Sends the commit to GitHub. For a workflow file, the push starts the run. |


**Workflow `.github/workflows/healthcare-selfhosted-ci.yml`: full file**

```yaml
name: HealthCare Self-Hosted CI - Jhansi

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build-on-ec2:
    name: Build and test on EC2 runner
    runs-on: [self-hosted, linux, java-build]
    timeout-minutes: 20
    defaults:
      run:
        working-directory: healthcare-microservices/doctor-service
    steps:
      - name: Checkout source
        uses: actions/checkout@v4
        timeout-minutes: 5

      - name: Show runner details
        timeout-minutes: 2
        run: |
          echo "Running on host: $(hostname)"
          whoami
          java -version
          mvn -v
          docker --version

      - name: Run unit tests
        timeout-minutes: 10
        run: mvn -B -ntp test

      - name: Build Docker image
        timeout-minutes: 10
        run: docker build -t doctor-service:selfhosted .
```

<details open><summary><b>Line-by-line explanation</b></summary>

| Line | What it does |
|---|---|
| `L1: name: HealthCare Self-Hosted CI - Jhansi` | Name shown in the Actions tab. |
| `L6: permissions:` | Sets the token permissions for the whole workflow. |
| `L7: contents: read` | Least privilege: the `GITHUB_TOKEN` can only read the repo. |
| `L9: jobs:` | Start of the job list. |
| `L10: build-on-ec2:` | Single job that runs on my own server. |
| `L11: name: Build and test on EC2 runner` | Name shown for the job in the run graph. |
| `L12: runs-on: [self-hosted, linux, java-build]` | Runs only on a runner that has all three labels. `java-build` is my EC2 server. |
| `L13: timeout-minutes: 20` | Stops the job if it hangs, so no build minutes are wasted. |
| `L14: defaults:` | Default settings for every `run` step in the job. |
| `L15: run:` | Applies to `run:` steps. |
| `L16: working-directory: healthcare-microservices/doctor-service` | Every shell step starts inside the service folder. |
| `L17: steps:` | Start of the steps. |
| `L19: uses: actions/checkout@v4` | Downloads the repo into the runner. |
| `L20: timeout-minutes: 5` | Same protection for a single step. (also lines 23, 32, 36) |
| `L22: - name: Show runner details` | Prints which machine and tools ran the job. |
| `L24: run: \|` | Multi-line shell script follows. |
| `L25: echo "Running on host: $(hostname)"` | Prints the runner host name. |
| `L26: whoami` | Prints the user the job runs as. |
| `L27: java -version` | Prints the tool version on the runner. (also lines 28, 29) |
| `L33: run: mvn -B -ntp test` | `-B` batch mode. `-ntp` hides download progress. `test` runs the unit tests. |
| `L37: run: docker build -t doctor-service:selfhosted .` | Builds the image on the EC2 runner (no push). |

</details>


> [!WARNING]
> **Errors hit in this stage and how I fixed them** (full table in section 8)
>
> - `java` / `mvn` not found → installed as their own command.
> - `docker` permission denied → `usermod -aG docker ubuntu`, log in again.
> - `No space left on device` → grew the disk from 8 to 20 GiB with `growpart` and `resize2fs`.

**Screenshots for step 7: 20, in the order I did the work**

**7.1 EC2 instance running** · *Browser*

<img src="assets/screenshots/s07-ec2-instance-running.webp" width="92%" alt="EC2 instance running">

<sub>**Proves:** t3.micro instance 'github-runner-java' is Running. Account number and public IP are hidden. Highlighted in the picture: `github-runner-java`, `t3.micro`.</sub>

**7.2 java and mvn not found** · *Ubuntu terminal*

<img src="assets/screenshots/s07-java-and-mvn-not-found.webp" width="92%" alt="java and mvn not found">

<sub>**Proves:** java and mvn were missing, so I installed git, curl, unzip, OpenJDK 17 and Maven with apt. Highlighted in the picture: `java -version`, `mvn -v`, `sudo apt install -y git curl unzip openjdk-17-jdk maven`, `not found`.</sub>

**7.3 Java, Maven, Docker install** · *Ubuntu terminal*

<img src="assets/screenshots/s07-java-maven-docker-install.webp" width="92%" alt="Java, Maven, Docker install">

<sub>**Proves:** Java 17.0.20.1 and Maven 3.8.7 found. Then sudo apt install -y docker.io docker-buildx. Highlighted in the picture: `java -version`, `mvn -v`, `sudo apt install -y docker.io docker-buildx`, `17.0.20.1`, `3.8.7`.</sub>

**7.4 Docker permission denied** · *Ubuntu terminal*

<img src="assets/screenshots/s07-docker-permission-denied.webp" width="92%" alt="Docker permission denied">

<sub>**Proves:** docker run hello-world gave 'permission denied'. I added the user to the docker group with usermod, logged out and in again. Highlighted in the picture: `permission denied`, `sudo usermod -aG docker ubuntu`, `docker run hello-world`, `sudo systemctl enable --now docker`.</sub>

**7.5 Docker works for ubuntu user** · *Ubuntu terminal*

<img src="assets/screenshots/s07-docker-works-for-ubuntu-user.webp" width="92%" alt="Docker works for ubuntu user">

<sub>**Proves:** docker run hello-world pulled the image and printed Hello from Docker!. Highlighted in the picture: `docker run hello-world`, `Hello from Docker`.</sub>

**7.6 Fork pull request approval** · *Browser*

<img src="assets/screenshots/s07-fork-pull-request-approval.webp" width="92%" alt="Fork pull request approval">

<sub>**Proves:** Settings > Actions: 'Require approval for all external contributors' is selected. This protects the self-hosted runner. Highlighted in the picture: `Require approval for all external contributors`.</sub>

**7.7 New self-hosted runner page** · *Browser*

<img src="assets/screenshots/s07-new-self-hosted-runner-page.webp" width="92%" alt="New self-hosted runner page">

<sub>**Proves:** GitHub warns that self-hosted runners on public repos are not recommended. I chose Linux / x64. Highlighted in the picture: `Using self-hosted runners in public repositories is not recommended`, `Linux`.</sub>

**7.8 Download the runner** · *Ubuntu terminal*

<img src="assets/screenshots/s07-download-the-runner.webp" width="92%" alt="Download the runner">

<sub>**Proves:** mkdir actions-runner, curl the runner package (version 2.338.2), tar xzf, ls shows config.sh and run.sh. Highlighted in the picture: `mkdir -p ~/actions-runner`, `curl -o runner.tar.gz`, `tar xzf runner.tar.gz`, `2.338.2`.</sub>

**7.9 Register the runner** · *Ubuntu terminal*

<img src="assets/screenshots/s07-register-the-runner.webp" width="92%" alt="Register the runner">

<sub>**Proves:** config.sh asked for the runner name (ec2-java-build) and label (java-build). Runner added, settings saved. Highlighted in the picture: `ec2-java-build`, `java-build`, `Runner successfully added`, `Settings Saved`.</sub>

**7.10 Runner service is running** · *Ubuntu terminal*

<img src="assets/screenshots/s07-runner-service-is-running.webp" width="92%" alt="Runner service is running">

<sub>**Proves:** svc.sh status: active (running). The runner connected to GitHub and listens for jobs (version 2.338.2). Highlighted in the picture: `active (running)`, `svc.sh status`, `Listening for Jobs`, `Connected to GitHub`.</sub>

**7.11 Runner is Idle** · *Browser*

<img src="assets/screenshots/s07-runner-is-idle.webp" width="92%" alt="Runner is Idle">

<sub>**Proves:** Runners page: ec2-java-build, labels self-hosted Linux X64 java-build, status Idle. Highlighted in the picture: `ec2-java-build`, `Idle`, `java-build`.</sub>

**7.12 Write the self-hosted workflow** · *VS Code*

<img src="assets/screenshots/s07-write-the-self-hosted-workflow.webp" width="92%" alt="Write the self-hosted workflow">

<sub>**Proves:** cat > .github/workflows/healthcare-selfhosted-ci.yml with runs-on: [self-hosted, linux, java-build]. Highlighted in the picture: `cat > .github/workflows/healthcare-selfhosted-ci.yml`, `runs-on`, `java-build`.</sub>

**7.13 Commit ac65b24 and push** · *VS Code*

<img src="assets/screenshots/s07-commit-ac65b24-and-push.webp" width="92%" alt="Commit ac65b24 and push">

<sub>**Proves:** YAML OK, commit ac65b24 'Add manual workflow that runs on the self-hosted EC2 runner' (37 insertions). Pushed 4a057b7..ac65b24. Highlighted in the picture: `YAML OK`, `ac65b24`, `37 insertions`, `git push`.</sub>

**7.14 Run #1 queued on EC2** · *Browser*

<img src="assets/screenshots/s07-run-1-queued-on-ec2.webp" width="92%" alt="Run #1 queued on EC2">

<sub>**Proves:** HealthCare Self-Hosted CI run #1 started manually. Job: Build and test on EC2 runner. Highlighted in the picture: `Queued`, `ac65b24`, `Build and test on EC2 runner`.</sub>

**7.15 Runner busy** · *Browser*

<img src="assets/screenshots/s07-runner-busy.webp" width="92%" alt="Runner busy">

<sub>**Proves:** On the runner page the Active Job shows the workflow running on ec2-java-build. Highlighted in the picture: `In progress`, `Build and test on EC2 runner`, `Active Job`.</sub>

**7.16 Runner job done (29 s)** · *Browser*

<img src="assets/screenshots/s07-runner-job-done-29-s.webp" width="92%" alt="Runner job done (29 s)">

<sub>**Proves:** The job on the runner finished in 29 s. Highlighted in the picture: `29s`, `Build and test on EC2 runner`.</sub>

**7.17 Run #1 = Success (1m 33s)** · *Browser*

<img src="assets/screenshots/s07-run-1-success-1m-33s.webp" width="92%" alt="Run #1 = Success (1m 33s)">

<sub>**Proves:** Latest attempt #2 passed. The first attempt had failed with 'No space left on device', so I made the disk bigger (8 to 20 GiB). Highlighted in the picture: `Success`, `1m 33s`, `Latest #2`.</sub>

**7.18 Workflow page** · *Browser*

<img src="assets/screenshots/s07-workflow-page.webp" width="92%" alt="Workflow page">

<sub>**Proves:** One run of 'HealthCare Self-Hosted CI - Jhansi', 1m 33s. The Run workflow button is for starting it by hand. Highlighted in the picture: `Run workflow`, `1m 33s`.</sub>

**7.19 Run #2 = Success (35 s)** · *Browser*

<img src="assets/screenshots/s07-run-2-success-35-s.webp" width="92%" alt="Run #2 = Success (35 s)">

<sub>**Proves:** The second run took 35 s. Highlighted in the picture: `Success`, `35s`.</sub>

**7.20 Runner Offline** · *Browser*

<img src="assets/screenshots/s07-runner-offline.webp" width="92%" alt="Runner Offline">

<sub>**Proves:** At the end the runner shows Offline, because the EC2 machine is not running. Highlighted in the picture: `Offline`.</sub>

---

<img src="assets/diagrams/stage-8.svg" width="100%" alt="Step 8">

<a id="step-8"></a>

### Step 8: README, Jira link and wrap-up

> [!NOTE]
> **Objective.** Document the pipeline and connect the code to the Jira ticket.

> [!TIP]
> **Engineering rationale.** Traceability means one ticket key links the plan, the branch, the commit and the pull request. The branch name and commit message carry `CP-1`, so Jira shows the pull request on the ticket by itself.

**What I did**

1. Wrote the project README and pushed it (commit af7a914, 180 insertions).
2. Created branch CP-1-ci-pipeline-health-care-app, committed "CP-1 Link Jira epic in README" and pushed with git push -u origin.
3. Opened pull request #3 and merged it. Jira (CP-1, Development panel) shows the pull request as MERGED.
4. The repo page shows 24 commits and the latest merge commit. The fork compare page shows 20 commits and 45 files changed against the upstream repository.

**Commands: Commit the README**

```bash
git status --short
git add README.md
git commit -m "Add project README: pipeline, setup, results, problems and fixes"
git push
```

| Command | What it does |
|---|---|
| `git status --short` | Shows changed files in short form. I check this before every commit. |
| `git add README.md` | Stages the file for the commit. |
| `git commit -m "Add project README: pipeline, setup, results, problems and fixes"` | Creates a commit with the given message. |
| `git push` | Sends the commit to GitHub. For a workflow file, the push starts the run. |


**Commands: Branch named after the Jira ticket**

```bash
git diff --stat
git add README.md
git commit -m "CP-1 Link Jira epic in README"
git push -u origin CP-1-ci-pipeline-health-care-app
```

| Command | What it does |
|---|---|
| `git diff --stat` | Shows which files changed and how many lines, before I commit. |
| `git add README.md` | Stages the file for the commit. |
| `git commit -m "CP-1 Link Jira epic in README"` | Creates a commit with the given message. |
| `git push -u origin CP-1-ci-pipeline-health-care-app` | Pushes the branch and sets it as upstream, so later `git push` needs no arguments. |


**Screenshots for step 8: 4, in the order I did the work**

**8.1 README commit af7a914** · *VS Code*

<img src="assets/screenshots/s08-readme-commit-af7a914.webp" width="92%" alt="README commit af7a914">

<sub>**Proves:** Commit af7a914 'Add project README: pipeline, setup, results, problems and fixes' (180 insertions). Pushed ac65b24..af7a914. Highlighted in the picture: `af7a914`, `180 insertions`, `git push`.</sub>

**8.2 Repo page** · *Browser*

<img src="assets/screenshots/s08-repo-page.webp" width="92%" alt="Repo page">

<sub>**Proves:** HealthCare-APP is Public, forked from the upstream repository. 22 commits. Latest commit: Add project README. Highlighted in the picture: `Public`, `22 Commits`, `Add project README`.</sub>

**8.3 Jira branch and push** · *VS Code*

<img src="assets/screenshots/s08-jira-branch-and-push.webp" width="92%" alt="Jira branch and push">

<sub>**Proves:** git commit 'CP-1 Link Jira epic in README' on branch CP-1-ci-pipeline-health-care-app, then git push -u origin. Highlighted in the picture: `git commit -m`, `CP-1`, `git push -u origin`.</sub>

**8.4 Jira sees the pull request** · *Browser*

<img src="assets/screenshots/s08-jira-sees-the-pull-request.webp" width="92%" alt="Jira sees the pull request">

<sub>**Proves:** Jira CP-1 > Development shows pull request #3 'CP-1 Link Jira epic in README' as MERGED. Highlighted in the picture: `MERGED`, `CP-1 Link Jira epic in README`.</sub>

---

<a id="troubleshooting"></a>
<img src="assets/diagrams/sec-10.svg" width="100%" alt="Troubleshooting">

## 🛠️ Troubleshooting

| # | Symptom | Root cause (from the logs) | Exact fix applied | Verification result |
|---|---|---|---|---|
| 1 | Repo name had a typo (`Heath`) | The fork was named with a spelling mistake | Renamed the repo to `HealthCare-APP` | URLs, badges and workflow links use the clean name |
| 2 | `NO_PUBKEY` while adding the Docker apt source | Several commands were pasted together, so the key file was never saved | Removed the source, downloaded the key again, checked the file, added the source again | `docker run hello-world` printed `Hello from Docker!` |
| 3 | `sudo` said Authentication failed | Wrong password typed | Typed it again | `sudo service docker start` ran |
| 4 | `git push`: `Invalid username or token. Password authentication is not supported` | GitHub no longer accepts the account password | `git credential-cache exit`, then push with a personal access token | Push finished: `master -> master` |
| 5 | Sonar jobs failed: `Failed to query JRE metadata: invalid header value` (run #9) | The `SONAR_TOKEN` secret contained a hidden line break | Saved the secret again as one clean line, then re-ran all jobs | Run #9 finished **Success in 55 s**. SonarCloud showed the first analysis of all 5 projects |
| 6 | SonarCloud Quality Gate showed **Not computed** | First analysis has nothing to compare with | Expected on a first analysis. Ran the pipeline again | Run #10: all 5 projects **Passed** |
| 7 | Every job was **skipped** in the path workflow | The filter step has no `outputs.count`, so the count was empty | Count the `changes` list with `jq length` | Run #4 built all 5 (**2 m 23 s**). Run #5 built **only `doctor-service`** (**2 m 48 s**) |
| 8 | Two workflows ran for the same commit (HealthCare CI #12 and Path CI #5), so images were pushed twice | Legacy baseline workflows and `healthcare-ci.yml` also triggered on push | Disabled the two legacy baseline workflows. Made `healthcare-ci.yml` manual-only (commit `180837b`) | Run #6 (commit `4a057b7`) ran **only Path CI**, Success in **2 m 33 s**. Docker Hub got the new tag `4a057b76...` |
| 9 | Risk: images could be pushed from pull requests | No event check on the image job | `if: ${{ github.event_name != 'pull_request' }}` on `docker-push` | Condition is in the `docker-push` job (step 5 YAML) |
| 10 | Build folders could be committed | No `.gitignore` | Added `.gitignore` (`target/` and editor files) | File is in the repo root (see the tree) |
| 11 | `java` and `mvn` not found on the new EC2 server | Not installed. The install was pasted with other commands | Ran the install as its own command: `sudo apt install -y git curl unzip openjdk-17-jdk maven` | Version output shown in the step 7 screenshots |
| 12 | `docker`: permission denied on EC2 | `ubuntu` user not in the `docker` group | `sudo usermod -aG docker ubuntu`, then log out and in | `docker run hello-world` worked |
| 13 | `No space left on device` on the runner job | 8 GiB disk was full after installs | Freed space. Grew the volume to **20 GiB** (`growpart`, `resize2fs`) | Run #1 attempt 2: **Success in 1 m 33 s**. Run #2: **Success in 35 s** |

<a id="results"></a>
<img src="assets/diagrams/sec-11.svg" width="100%" alt="Verified Results">

## 📊 Verified Results

- Full pipeline, run #10: **15 green jobs** (5 unit tests, 5 Sonar scans, 5 image pushes) in **2 m 37 s**.
- 5 SonarCloud projects, Quality Gate **Passed**.
- 5 Docker Hub repositories, each with `latest` and a commit-SHA tag.
- Path pipeline builds only the changed service: run #5 (**2 m 48 s**) and run #6 (**2 m 33 s**).
- Self-hosted EC2 runner: run #1 **1 m 33 s**, run #2 **35 s**. At the end the runner shows Offline because the EC2 server is stopped to save cost.
- Pull request #3 merged. Jira CP-1 shows it as MERGED. The repo shows 24 commits. The compare page against the upstream repository shows 20 commits and 45 files changed.

### Verification checklist

- [x] 5 services build and pass unit tests
- [x] 5 SonarCloud projects analysed, Quality Gate Passed
- [x] 5 Docker images pushed with commit SHA and `latest`
- [x] Only the changed service builds (path filter)
- [x] Duplicate workflow runs removed
- [x] Self-hosted runner job succeeded on AWS EC2
- [x] Jira epic CP-1 linked to branch, commit and pull request
- [x] No secret stored in the repository

<a id="success"></a>
<img src="assets/diagrams/sec-12.svg" width="100%" alt="Success">

## 🎉 Success

**The pipeline works end to end. A push to one service folder now builds, tests, scans and packages only that service, and every image traces back to its commit.**

### Reproduce it

1. Fork the repository and keep the default branch `master`.
2. Create a SonarCloud organization and 5 projects named `<org>_<service>`. Create a Docker Hub access token.
3. In the fork open **Settings → Secrets and variables → Actions**. Add secrets `DOCKER_USERNAME`, `DOCKER_PASSWORD`, `SONAR_TOKEN` and variable `SONAR_ORGANIZATION`.
4. Open **Settings → Actions → General**: set workflow permissions to read-only and require approval for fork pull requests.
5. In the **Actions** tab disable the two legacy baseline workflows (`java-services-ci.yml`, `java-services-path-ci.yml`).
6. Run **HealthCare Path CI** with **Run workflow**. All 5 services build.
7. Change one file in one service folder and push. Only that service builds.
8. For the runner job: start an Ubuntu 24.04 server, install Java 17, Maven and Docker, register a runner with label `java-build` from the **Add new self-hosted runner** page, then run **HealthCare Self-Hosted CI**.

<a id="author"></a>
## 🛠️ Author

Designed, implemented and documented by **Jhansi Bukke** 💡

- **GitHub**: [@Jhansi-112](https://github.com/Jhansi-112)
- **Repository**: [HealthCare-APP](https://github.com/Jhansi-112/HealthCare-APP)

---

## ⭐ Support

If this guide helped you, please star ⭐ the repository.

<div align="center"><sub>GitHub Actions · Maven · SonarCloud · Docker · AWS EC2 · Jira</sub></div>
