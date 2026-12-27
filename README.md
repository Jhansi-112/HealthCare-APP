<div align="center">
<img src="assets/diagrams/hero.svg" alt="HealthCare-APP CI Pipeline" width="100%">

# HealthCare-APP CI Pipeline

**Every push is built, tested, scanned with SonarCloud and packed as a Docker image by GitHub Actions.**

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-build-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![SonarCloud](https://img.shields.io/badge/SonarCloud-Quality_Gate-F3702A?style=for-the-badge&logo=sonarcloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Hub-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS-EC2_runner-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-CP--1-0052CC?style=for-the-badge&logo=jira&logoColor=white)

</div>

## Highlights

| | |
|---|---|
| **Goal** | Build a Continuous Integration (CI) pipeline for a monorepo with 5 Java Spring Boot services. |
| **Result** | 15 green jobs in one run (5 unit tests, 5 Sonar scans, 5 Docker pushes). Run #10 took 2 min 37 s. |
| **Skills shown** | GitHub Actions, matrix builds, path filters, Maven, Docker, SonarCloud, secrets, self-hosted runner, troubleshooting |
| **Cloud and OS** | AWS EC2 (Ubuntu 24.04) for the runner. Ubuntu on WSL2 and VS Code on my machine. |
| **Team workflow** | Jira epic CP-1. The ticket key is in the branch name and the commit message. Pull request, then merge. |
| **Safe by design** | Tokens are GitHub secrets. The workflow token is read-only. No password is stored in the repo. |
| **Proof** | 90 screenshots from my own run. The commands are highlighted in the pictures. |

## Contents

1. [Project overview](#project-overview)
2. [Tools used](#tools-used)
3. [Architecture](#architecture)
4. [Project flow](#project-flow)
5. [CI theory in simple words](#ci-theory-in-simple-words)
6. [Jira: how I managed the work](#jira-how-i-managed-the-work)
7. [Step-by-step guide](#step-by-step-guide)
8. [Results](#results)
9. [All problems and fixes](#all-problems-and-fixes)
10. [Final project structure](#final-project-structure)
11. [Run it yourself](#run-it-yourself)

---

## Project overview

### The problem

A team changes code many times a day. If a person builds, tests and packs every change by hand, it is slow. People forget steps. A bug is found late, after other people already used the code.

### How it works

| Stage | Tool | What it does |
|---|---|---|
| 1. Detect | GitHub Actions + `dorny/paths-filter` | Finds which service folder changed |
| 2. Test | Maven, Java 17 | Builds and runs unit tests for each changed service |
| 3. Scan | SonarCloud | Checks code quality and security |
| 4. Image | Docker + Docker Hub | Builds one image per service and pushes it |
| 5. Own server | Self-hosted runner on AWS EC2 | Runs a job on my own machine |
| 6. Track | Jira epic CP-1 | Keeps the work, branch and commits linked |

### The solution

One push to GitHub starts the pipeline. No one clicks anything. If a stage fails, the next stage does not start.

### What this project builds

- A GitHub Actions workflow that tests 5 services **at the same time** (matrix).
- A SonarCloud scan for each service.
- A Docker image for each service, tagged with the **commit SHA** and `latest`.
- A **path-based** workflow that builds only the service whose folder changed.
- A **self-hosted runner** on AWS EC2.
- A Jira epic that tracks the work.

### Result

All 5 services pass tests and Sonar. All 5 images are on Docker Hub. A change in one service builds only that service.

### What you will learn

- How a CI pipeline is built step by step.
- How to keep secrets out of code.
- How to find the real cause of a failed run from its log.
- How a monorepo builds only what changed.

---

## Tools used

<div align="center"><img src="assets/diagrams/tools.svg" alt="Tools used" width="100%"></div>

| Area | Tools |
|---|---|
| Code and tracking | Git, GitHub, Jira (epic CP-1) |
| Build | Java 17, Maven 3.9, Spring Boot 3.2.8 (the Sonar scanner runs on JDK 21) |
| CI | GitHub Actions: matrix, `dorny/paths-filter`, secrets and variables, self-hosted runner |
| Code quality | SonarCloud, one project per service |
| Images | Docker (multi-stage builds), Docker Hub |
| Server | AWS EC2 t3.micro, Ubuntu 24.04 LTS |
| My machine | Ubuntu on WSL2, VS Code (Remote-WSL) |
| Other | YAML, `jq`, Python (YAML check) |

**The code:** `healthcare-microservices/` has 5 Spring Boot services: `appointment-service`, `doctor-service`, `patient-service`, `report-service`, `user-service`. Each has its own `pom.xml`, tests and multi-stage `Dockerfile`.

**GitHub topics:** `github-actions` · `ci-cd` · `java` · `spring-boot` · `maven` · `docker` · `sonarcloud` · `aws-ec2` · `self-hosted-runner` · `jira` · `microservices`

---

## Architecture

<div align="center"><img src="assets/diagrams/architecture.svg" alt="Architecture" width="100%"></div>

**How to read it:** the developer pushes code to the GitHub repo. GitHub Actions sends each change through detect, test, scan and image push. SonarCloud and Docker Hub are outside services. The EC2 server is my own runner: it runs one job when I start it by hand. Jira keeps the record of the work. Secrets stay hidden inside GitHub.

### The workflows in `.github/workflows/`

| File | Starts when | What it does |
|---|---|---|
| `healthcare-path-ci.yml` | A push or pull request changes a service folder (or manual) | Builds, tests, scans and pushes **only the changed services** |
| `healthcare-ci.yml` | **Manual only** | Full pipeline for all 5 services |
| `healthcare-selfhosted-ci.yml` | **Manual only** | Tests and builds `doctor-service` on my **EC2 runner** |
| `java-services-ci.yml`, `java-services-path-ci.yml` | Disabled | The trainer's original files, kept for reference |

---

## Project flow

<div align="center"><img src="assets/diagrams/workflow.svg" alt="Project flow" width="100%"></div>

1. I push code (or open a pull request) on GitHub.
2. **Detect** (`detect-changes`) finds which service folders changed.
3. **Test** (`unit-test`) runs `mvn test` for each changed service, all at the same time.
4. **Scan** (`sonar`) scans the code with SonarCloud. It starts only after the tests pass.
5. **Image** (`docker-push`) builds one image per service and pushes it to Docker Hub with two tags: the commit SHA and `latest`. It does not run on pull requests.
6. **Own server:** on demand, the EC2 runner tests and builds `doctor-service`.

---

## CI theory in simple words

| Word | Simple meaning | Where it is in this project |
|---|---|---|
| **Continuous Integration** | Merge small changes often. Build and test each one by machine. A broken change shows up in minutes. | The whole pipeline |
| **Automation** | If a person does a task twice, let a workflow do it. | `.github/workflows/` |
| **Quality gate** | Code must pass a check before it moves on. | Unit tests, then SonarCloud |
| **Secrets** | Passwords and tokens live in the platform, never in code or logs. | GitHub secrets, read-only token |
| **Traceability** | From an image you can find the code and the ticket. | Image tag = commit SHA. Branch name has CP-1. |
| **Speed and cost** | Do only the work that is needed. | Path filter, Maven cache, parallel matrix, timeouts, stop the idle server |
| **Troubleshooting** | Read the log. Find the real cause. Fix it safely. | [All problems and fixes](#all-problems-and-fixes) |

**CI is not CD.** CI builds and tests every change. CD delivers what CI made. This project is CI plus the image push. Deploying to Kubernetes is a next step.

---

## Jira: how I managed the work

<div align="center"><img src="assets/diagrams/jira-board.svg" alt="Jira board" width="100%"></div>

I made a Jira project **CP** and one epic: **CP-1 "CI Pipeline – HealthCare-APP"**. Each stage of this guide has its own ticket under the epic.

<div align="center"><img src="assets/diagrams/jira-flow.svg" alt="Jira and Git flow" width="100%"></div>

**Rules I followed**

- The ticket key is in the branch name: `CP-1-ci-pipeline-health-care-app`
- The ticket key is first in the commit message: `CP-1 Link Jira epic in README`
- Pull request title also starts with `CP-1`. PR #3 was merged.
- Run `git status` before every commit. Short messages. One idea per commit.

*The board picture is a diagram of my workflow, not a screenshot of the live board.*

---

## Step-by-step guide

| # | Step |
|---|---|

| 1 | [Accounts and repository](#step-1-accounts-and-repository) |
| 2 | [Local toolchain and manual build](#step-2-local-toolchain-and-manual-build) |
| 3 | [Secrets and variables](#step-3-secrets-and-variables) |
| 4 | [First CI workflow: build, test, Sonar](#step-4-first-ci-workflow-build-test-sonar) |
| 5 | [Docker push to Docker Hub](#step-5-docker-push-to-docker-hub) |
| 6 | [Path-based CI and the duplicate-run fix](#step-6-path-based-ci-and-the-duplicate-run-fix) |
| 7 | [Self-hosted runner on AWS EC2](#step-7-self-hosted-runner-on-aws-ec2) |
| 8 | [README, Jira link and wrap-up](#step-8-readme-jira-link-and-wrap-up) |

---

### Step 1: Accounts and repository

<div align="center"><img src="assets/diagrams/step-1.svg" alt="Step 1" width="100%"></div>

**Jira:** epic CP-1

**Goal:** Get every account and the code ready before writing any pipeline.

**Where I worked:** In the browser: GitHub, SonarCloud, Docker Hub and Jira. No commands in this step.

**What I did**

1. Forked the trainer's repo and renamed my copy to HealthCare-APP (the original name had a spelling mistake).
2. Created the tools the pipeline talks to: SonarCloud (organization jhansi-112, 5 projects), Docker Hub (user jhansi977, access token), Jira (project CP "CI Pipeline", epic CP-1).
3. Created one Jira ticket per stage so the work is tracked.

**Why:** A CI pipeline needs three outside services: a code scanner, an image registry and a tracker. Setting them up first means the pipeline can be built in one go.

*I have no screenshots for this step, so none are shown.*

**Errors and fixes**

| Problem | Fix |
|---|---|
| Typo in the repo name (`Heath`) | Renamed the repo to `HealthCare-APP` in GitHub settings. |

---

### Step 2: Local toolchain and manual build

<div align="center"><img src="assets/diagrams/step-2.svg" alt="Step 2" width="100%"></div>

**Jira:** epic CP-1

**Goal:** Prove that one service builds, tests and runs on my own machine before automating it.

**Where I worked:** In my Ubuntu terminal on WSL2 and in VS Code.

**What I did**

1. Installed Git, curl, unzip, OpenJDK 17, Maven and Docker on Ubuntu (WSL2).
2. Set my Git name, email and a credential helper. Cloned the repo into ~/projects.
3. Opened the project in VS Code (Remote-WSL) and added the YAML, GitHub Actions and Docker extensions.
4. Built doctor-service with Maven: BUILD SUCCESS in 14.804 s. Ran the jar: Spring Boot started Tomcat on port 8080.
5. Built the Docker image doctor-service:test (416 MB on disk).
6. Added a .gitignore so the target/ build folder is not committed.

**Commands**

Run these in this order.

**1. Install tools**

Updates the package list and installs Git, curl, unzip, Java 17 and Maven.

```bash
sudo apt update
sudo apt install -y git curl unzip
sudo apt install -y openjdk-17-jdk maven
```

**2. Check versions**

Shows each tool version. Every command must print a version, not an error.

```bash
git --version
java -version
mvn -v
docker --version
```

**3. Start Docker and test**

Starts the Docker service. `hello-world` proves Docker can run a container.

```bash
sudo service docker start
docker run hello-world
```

**4. Git settings**

Tells Git my name and email, and keeps my login for 8 hours so I do not type it again.

```bash
git config --global user.name "<your name>"
git config --global user.email "<your email>"
git config --global credential.helper 'cache --timeout=28800'
git config --global --list
```

**5. Open the project**

Goes into the project folder, checks Git, shows the GitHub link, opens VS Code here.

```bash
cd ~/projects/HealthCare-APP
git status
git remote -v
code .
```

**6. Build and run one service**

`mvn -B clean install` builds and tests doctor-service. `java -jar` runs it. Spring Boot starts on port 8080.

```bash
cd ~/projects/HealthCare-APP/healthcare-microservices/doctor-service
mvn -B clean install
ls target/*.jar
java -jar target/doctor-service-0.0.1-SNAPSHOT.jar
```

**7. Build the Docker image**

Builds the image from the Dockerfile and lists it. This is what the pipeline will do later.

```bash
docker build -t doctor-service:test .
docker images | grep doctor-service
```

**Why:** If a service does not build by hand, a pipeline cannot fix it. Doing it once manually shows what the pipeline must repeat: build, test, package, image.

**Screenshots, in the order I did the work** (11; commands are highlighted)

<div align="center"><img src="assets/screenshots/s02-git-push-blocked-then-fixed.webp" alt="Git push blocked, then fixed" width="92%"><br><sub>Git push blocked, then fixed. The first push failed: GitHub does not accept an account password. I cleared the cached login with git credential-cache exit and pushed again. It worked.</sub></div>

<div align="center"><img src="assets/screenshots/s02-push-works-tool-versions.webp" alt="Push works + tool versions" width="92%"><br><sub>Push works + tool versions. Push finished (master -> master). Then I checked Ubuntu, Git, Java and Maven versions.</sub></div>

<div align="center"><img src="assets/screenshots/s02-start-docker-and-test-it.webp" alt="Start Docker and test it" width="92%"><br><sub>Start Docker and test it. sudo failed a few times (wrong password typed), then service docker start and docker run hello-world printed 'Hello from Docker!'.</sub></div>

<div align="center"><img src="assets/screenshots/s02-git-settings-and-open-vs-code.webp" alt="Git settings and open VS Code" width="92%"><br><sub>Git settings and open VS Code. git config --global --list shows my name, email and credential helper. Then I went to the project folder, checked git status and ran code . to open VS Code.</sub></div>

<div align="center"><img src="assets/screenshots/s02-vs-code-opened-in-wsl.webp" alt="VS Code opened in WSL" width="92%"><br><sub>VS Code opened in WSL. VS Code Remote-WSL opened the HealthCare-APP folder. In its terminal I started the Maven build for doctor-service.</sub></div>

<div align="center"><img src="assets/screenshots/s02-maven-build-build-success.webp" alt="Maven build: BUILD SUCCESS" width="92%"><br><sub>Maven build: BUILD SUCCESS. mvn -B clean install built doctor-service in 14.804 s. BUILD SUCCESS.</sub></div>

<div align="center"><img src="assets/screenshots/s02-unit-tests-running.webp" alt="Unit tests running" width="92%"><br><sub>Unit tests running. Maven ran the Spring Boot test during the build.</sub></div>

<div align="center"><img src="assets/screenshots/s02-run-the-jar.webp" alt="Run the jar" width="92%"><br><sub>Run the jar. I ran the jar. Spring Boot started Tomcat on port 8080.</sub></div>

<div align="center"><img src="assets/screenshots/s02-check-the-jar-file.webp" alt="Check the jar file" width="92%"><br><sub>Check the jar file. ls target/*.jar shows doctor-service-0.0.1-SNAPSHOT.jar.</sub></div>

<div align="center"><img src="assets/screenshots/s02-docker-build-starts.webp" alt="Docker build starts" width="92%"><br><sub>Docker build starts. docker build -t doctor-service:test . started (multi-stage build, 15 steps).</sub></div>

<div align="center"><img src="assets/screenshots/s02-docker-image-ready.webp" alt="Docker image ready" width="92%"><br><sub>Docker image ready. The image doctor-service:test is listed. Size 416 MB (content 113 MB).</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| `NO_PUBKEY` when installing Docker | Several commands were pasted together and the key file was not saved. Download the key again, check the file, add the source again. |
| `git push`: Password authentication is not supported | GitHub needs a personal access token, not the account password. Run `git credential-cache exit`, then push with the token. |
| Build folders (`target/`) showed up in Git | Added a `.gitignore` file. |

---

### Step 3: Secrets and variables

<div align="center"><img src="assets/diagrams/step-3.svg" alt="Step 3" width="100%"></div>

**Jira:** epic CP-1

**Goal:** Give the pipeline its credentials safely, never inside the code.

**Where I worked:** Terminal for the tests. GitHub website for the secrets: Settings, Secrets and variables, Actions.

**What I did**

1. Tested the Docker Hub login on my machine, then logged out (docker login -u, docker logout).
2. Tested the SonarCloud token with read -s so the token is not shown on screen. The check returned {"valid":true} and showed my organization key.
3. Removed the test token from the shell with unset.
4. Saved three repository secrets in GitHub: DOCKER_USERNAME, DOCKER_PASSWORD (a Docker Hub access token) and SONAR_TOKEN.
5. Saved one repository variable: SONAR_ORGANIZATION = jhansi-112.

**Commands**

Run these in this order.

**1. Test the Docker Hub login**

Checks that my Docker Hub login works, then logs out.

```bash
docker login -u <docker-hub-user>
docker logout
```

**2. Test the Sonar token without showing it**

`read -s` hides the token while I paste it. The two `curl` lines check the token and my organization. `unset` removes the token from the shell.

```bash
read -s -p "Paste Sonar token: " SONAR_TOKEN_TEST; echo
curl -s -u "$SONAR_TOKEN_TEST:" https://sonarcloud.io/api/authentication/validate; echo
curl -s -u "$SONAR_TOKEN_TEST:" "https://sonarcloud.io/api/organizations/search?organizations=jhansi-112"; echo
unset SONAR_TOKEN_TEST
```

**Why:** A secret in the code can be copied by anyone who reads the repo. GitHub secrets are hidden in logs and only the workflow can read them. Variables hold values that are not secret.

**Screenshots, in the order I did the work** (4; commands are highlighted)

<div align="center"><img src="assets/screenshots/s03-docker-login-and-sonar-token-check.webp" alt="Docker login and Sonar token check" width="92%"><br><sub>Docker login and Sonar token check. docker login -u worked (Login Succeeded), then docker logout. The Sonar token was typed with read -s so it is hidden.</sub></div>

<div align="center"><img src="assets/screenshots/s03-token-is-valid.webp" alt="Token is valid" width="92%"><br><sub>Token is valid. The Sonar check returned {"valid":true} and the organisation key jhansi-112. Then unset removed the test token from the shell.</sub></div>

<div align="center"><img src="assets/screenshots/s03-repository-secrets.webp" alt="Repository secrets" width="92%"><br><sub>Repository secrets. Three repository secrets exist: DOCKER_PASSWORD, DOCKER_USERNAME, SONAR_TOKEN. Only names are shown, values stay hidden.</sub></div>

<div align="center"><img src="assets/screenshots/s03-repository-variable.webp" alt="Repository variable" width="92%"><br><sub>Repository variable. One repository variable: SONAR_ORGANIZATION = jhansi-112.</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| Sonar failed later with `invalid header value` | The pasted `SONAR_TOKEN` had a hidden line break. See step 4. |

---

### Step 4: First CI workflow: build, test, Sonar

<div align="center"><img src="assets/diagrams/step-4.svg" alt="Step 4" width="100%"></div>

**Jira:** epic CP-1

**Goal:** Build the pipeline: unit tests for 5 services in parallel, then a SonarCloud scan.

**Where I worked:** VS Code and the Ubuntu terminal. Then the GitHub Actions tab and SonarCloud.

**What I did**

1. Created .github/workflows/healthcare-ci.yml with three ideas: a matrix of 5 services, fail-fast: false and timeouts on every job and step.
2. unit-test job: checkout, Java 17 with Maven cache, mvn -B -ntp test.
3. sonar job (needs unit-test): JDK 21, runs the Sonar scanner with project key jhansi-112_<service>. It skips itself if the token is empty.
4. Committed and pushed (commit cce6464). Run #9 started. Unit tests passed but Sonar jobs failed.
5. Read the log: "Failed to query JRE metadata: invalid header value". The SONAR_TOKEN secret had a hidden line break.
6. Saved the secret again as one clean line and re-ran all jobs. Run #9 finished with Success in 55 s.
7. SonarCloud then showed the first analysis of all 5 projects. Quality Gate said "Not computed" on the first analysis.

**Commands**

Run these in this order.

**1. Create and check the file**

Creates the workflow file, then checks the YAML for mistakes.

```bash
cd ~/projects/HealthCare-APP
git pull
ls .github/workflows
touch .github/workflows/healthcare-ci.yml
code .github/workflows/healthcare-ci.yml
grep -nE '^(jobs:|  unit-test:|  sonar:|  docker-build:)' .github/workflows/healthcare-ci.yml
```

**2. Commit and push**

Saves the file in Git and sends it to GitHub. The push starts the workflow.

```bash
git add .github/workflows/healthcare-ci.yml
git commit -m "Add HealthCare CI workflow (build, test, sonar, docker build)"
git push
```

**Workflow used**

Workflow `healthcare-ci.yml` (first version: matrix, `fail-fast: false`, timeouts, `needs`).

```yaml
on:
  workflow_dispatch:     # (later made manual-only, see Stage 4C)
jobs:
  unit-test:
    strategy:
      fail-fast: false
      matrix:
        service: [appointment-service, doctor-service, patient-service, report-service, user-service]
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: "17", cache: maven }
      - run: mvn -B -ntp test
  sonar:
    needs: unit-test          # scan only after tests pass
    # JDK 21 for the Sonar scanner, project key jhansi-112_<service>
```
Shortened to the key lines. The full file is in `.github/workflows/healthcare-ci.yml`.


**Why:** A matrix runs the same job for every service at the same time. fail-fast: false lets every service show its own result. needs makes Sonar wait for green tests, so bad code is not scanned or shipped.

**Screenshots, in the order I did the work** (12; commands are highlighted)

<div align="center"><img src="assets/screenshots/s04-create-healthcare-ci-yml.webp" alt="Create healthcare-ci.yml" width="92%"><br><sub>Create healthcare-ci.yml. I made the file .github/workflows/healthcare-ci.yml and checked the job names with grep.</sub></div>

<div align="center"><img src="assets/screenshots/s04-commit-and-push-the-workflow.webp" alt="Commit and push the workflow" width="92%"><br><sub>Commit and push the workflow. Commit cce6464 'Add HealthCare CI workflow (build, test, sonar, docker build)' pushed to master.</sub></div>

<div align="center"><img src="assets/screenshots/s04-first-workflow-run-9-starts.webp" alt="First workflow run (#9) starts" width="92%"><br><sub>First workflow run (#9) starts. HealthCare CI run #9 started after my push. Unit tests are running for all 5 services.</sub></div>

<div align="center"><img src="assets/screenshots/s04-sonar-jobs-fail.webp" alt="Sonar jobs fail" width="92%"><br><sub>Sonar jobs fail. Unit tests passed. Some Sonar analysis jobs show a red cross.</sub></div>

<div align="center"><img src="assets/screenshots/s04-run-9-failure.webp" alt="Run #9 = Failure" width="92%"><br><sub>Run #9 = Failure. Final status Failure after 1m 24s. The Sonar matrix failed.</sub></div>

<div align="center"><img src="assets/screenshots/s04-error-in-the-sonar-log.webp" alt="Error in the Sonar log" width="92%"><br><sub>Error in the Sonar log. The log shows the scanner stopped with exit code 1.</sub></div>

<div align="center"><img src="assets/screenshots/s04-the-real-cause-invalid-header-value.webp" alt="The real cause: invalid header value" width="92%"><br><sub>The real cause: invalid header value. Failed to query JRE metadata: invalid header value. The SONAR_TOKEN secret had a hidden line break at the end.</sub></div>

<div align="center"><img src="assets/screenshots/s04-re-run-after-fixing-the-secret.webp" alt="Re-run after fixing the secret" width="92%"><br><sub>Re-run after fixing the secret. I saved the SONAR_TOKEN secret again without the extra line. Re-run all jobs: Success in 55 s.</sub></div>

<div align="center"><img src="assets/screenshots/s04-pipeline-graph-all-green.webp" alt="Pipeline graph: all green" width="92%"><br><sub>Pipeline graph: all green. unit-test (5 jobs) -> sonar (5 jobs) -> docker-build (5 jobs). Everything completed.</sub></div>

<div align="center"><img src="assets/screenshots/s04-actions-page.webp" alt="Actions page" width="92%"><br><sub>Actions page. All workflows list. The trainer's workflows are Disabled so only mine runs.</sub></div>

<div align="center"><img src="assets/screenshots/s04-sonarcloud-first-analysis.webp" alt="SonarCloud: first analysis" width="92%"><br><sub>SonarCloud: first analysis. SonarCloud received the first analysis of all 5 projects. Quality Gate shows Not computed on the first run.</sub></div>

<div align="center"><img src="assets/screenshots/s04-sonarcloud-user-service.webp" alt="SonarCloud: user-service" width="92%"><br><sub>SonarCloud: user-service. user-service shows Security rating D with 1 issue. Quality Gate is not computed yet.</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| Sonar failed: `invalid header value` | Save `SONAR_TOKEN` again as one clean line, then re-run. |
| Sonar needs a newer Java | The scanner needs JDK 21 and the app builds on 17. Only the Sonar job uses JDK 21. |
| Quality Gate says "Not computed" | Normal for the first scan. It shows Passed after the next run. |

---

### Step 5: Docker push to Docker Hub

<div align="center"><img src="assets/diagrams/step-5.svg" alt="Step 5" width="100%"></div>

**Jira:** epic CP-1

**Goal:** After tests and Sonar pass, build one Docker image per service and push it to Docker Hub.

**Where I worked:** VS Code and the Ubuntu terminal. Then the GitHub Actions tab and Docker Hub.

**What I did**

1. Replaced the old docker-build job with a docker-push job (needs: unit-test and sonar).
2. It logs in to Docker Hub with the secrets, builds the image from each service folder and pushes two tags: the commit SHA and latest.
3. The job does not push on pull requests.
4. Checked the YAML with Python (YAML OK), committed and pushed (40d32ab). Run #10 finished with Success in 2m 37s.
5. Docker Hub now had 5 repositories. Each had the tags latest and the commit tag 40d32abf...
6. SonarCloud: all 5 projects Passed. user-service shows Security rating D with 1 issue: Sonar flags http.csrf().disable() in SecurityConfig.java for review. I left the code as it is and noted it.

**Commands**

Run these in this order.

**1. Replace docker-build with docker-push**

Finds the old job, deletes it, and adds the new docker-push job at the end of the file.

```bash
cd ~/projects/HealthCare-APP
git pull
grep -n '^  docker-build:' .github/workflows/healthcare-ci.yml
sed -i '/^  docker-build:/,$d' .github/workflows/healthcare-ci.yml
cat >> .github/workflows/healthcare-ci.yml <<'EOF'
  docker-push:
    ...(the job shown in the workflow file below)...
EOF
```

**2. Check YAML, commit, push**

Checks the YAML, shows changed files, commits and pushes.

```bash
python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1])); print('YAML OK')" .github/workflows/healthcare-ci.yml
git status --short
git add .github/workflows/healthcare-ci.yml
git commit -m "Push service images to Docker Hub"
git push
```

**Workflow used**

Workflow `healthcare-ci.yml`, job `docker-push`:

```yaml
  docker-push:
    name: Docker push - ${{ matrix.service }}
    needs: [unit-test, sonar]
    if: ${{ github.event_name != 'pull_request' }}
    steps:
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      - uses: docker/build-push-action@v6
        with:
          context: ./healthcare-microservices/${{ matrix.service }}
          push: true
          tags: |
            ${{ secrets.DOCKER_USERNAME }}/healthcare-${{ matrix.service }}:${{ github.sha }}
            ${{ secrets.DOCKER_USERNAME }}/healthcare-${{ matrix.service }}:latest
```
Shortened to the key lines. The full file is in `.github/workflows/healthcare-ci.yml`.


**Why:** Tagging with the commit SHA means every image can be traced to the exact code. latest points to the newest build. Pushing only after tests and the scan means broken code never reaches the registry.

**Screenshots, in the order I did the work** (14; commands are highlighted)

<div align="center"><img src="assets/screenshots/s05-add-docker-push-job.webp" alt="Add docker-push job" width="92%"><br><sub>Add docker-push job. I used grep, sed and cat >> to put the docker-push job in healthcare-ci.yml.</sub></div>

<div align="center"><img src="assets/screenshots/s05-check-yaml-commit.webp" alt="Check YAML, commit" width="92%"><br><sub>Check YAML, commit. grep lists the jobs (unit-test, sonar, docker-push). Python checks the YAML: YAML OK. Then git commit.</sub></div>

<div align="center"><img src="assets/screenshots/s05-push-40d32ab.webp" alt="Push 40d32ab" width="92%"><br><sub>Push 40d32ab. Pushed to master (cce6464..40d32ab).</sub></div>

<div align="center"><img src="assets/screenshots/s05-run-10-push-service-images-to-docker-hub.webp" alt="Run #10: Push service images to Docker Hub" width="92%"><br><sub>Run #10: Push service images to Docker Hub. After I added the docker-push job and pushed, run #10 started.</sub></div>

<div align="center"><img src="assets/screenshots/s05-run-10-in-progress.webp" alt="Run #10 in progress" width="92%"><br><sub>Run #10 in progress. unit-test done, sonar running, docker-push waiting for sonar (needs).</sub></div>

<div align="center"><img src="assets/screenshots/s05-run-10-success-2m-37s.webp" alt="Run #10 = Success (2m 37s)" width="92%"><br><sub>Run #10 = Success (2m 37s). All three stages finished. Commit 40d32ab. 5 artifacts.</sub></div>

<div align="center"><img src="assets/screenshots/s05-two-runs-both-green.webp" alt="Two runs, both green" width="92%"><br><sub>Two runs, both green. Run #10 (2m 37s) and run #9 (55 s). Trainer workflows are Disabled.</sub></div>

<div align="center"><img src="assets/screenshots/s05-docker-hub-5-new-repositories.webp" alt="Docker Hub: 5 new repositories" width="92%"><br><sub>Docker Hub: 5 new repositories. Docker Hub shows healthcare-patient, report, doctor, user and appointment services, pushed 2 minutes ago.</sub></div>

<div align="center"><img src="assets/screenshots/s05-docker-hub-doctor-service.webp" alt="Docker Hub: doctor-service" width="92%"><br><sub>Docker Hub: doctor-service. Repository healthcare-doctor-service, size 107.7 MB, tag latest pushed 3 minutes ago.</sub></div>

<div align="center"><img src="assets/screenshots/s05-docker-hub-two-tags.webp" alt="Docker Hub: two tags" width="92%"><br><sub>Docker Hub: two tags. Two tags: latest and the commit-ID tag 40d32abf...</sub></div>

<div align="center"><img src="assets/screenshots/s05-sonarcloud-passed-1.webp" alt="SonarCloud: Passed (1)" width="92%"><br><sub>SonarCloud: Passed (1). patient-service and report-service: Quality Gate Passed.</sub></div>

<div align="center"><img src="assets/screenshots/s05-sonarcloud-passed-2.webp" alt="SonarCloud: Passed (2)" width="92%"><br><sub>SonarCloud: Passed (2). appointment-service and doctor-service: Passed.</sub></div>

<div align="center"><img src="assets/screenshots/s05-sonarcloud-all-5-passed.webp" alt="SonarCloud: all 5 Passed" width="92%"><br><sub>SonarCloud: all 5 Passed. All 5 projects Passed. user-service still shows Security D with 1 issue.</sub></div>

<div align="center"><img src="assets/screenshots/s05-the-1-sonar-issue.webp" alt="The 1 Sonar issue" width="92%"><br><sub>The 1 Sonar issue. Sonar flags http.csrf().disable() in SecurityConfig.java for review. It is marked for review, not fixed. The Quality Gate still passes.</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| Images were pushed on pull requests | Added `if: github.event_name != 'pull_request'` to the docker-push job. |

---

### Step 6: Path-based CI and the duplicate-run fix

<div align="center"><img src="assets/diagrams/step-6.svg" alt="Step 6" width="100%"></div>

**Jira:** epic CP-1

**Goal:** Build only the service whose folder changed, and stop duplicate runs.

**Where I worked:** VS Code and the Ubuntu terminal. Then the GitHub Actions tab.

**What I did**

1. Wrote healthcare-path-ci.yml. A detect-changes job (dorny/paths-filter) finds which service folders changed. Its list feeds the matrix of the other jobs.
2. First problem: the trainer's version skipped every job because it read steps.filter.outputs.count, which does not exist. I count the list with jq length instead.
3. Run #4 (commit eeb880c) built all 5 services, because the workflow file lists itself as a trigger path. Success in 2m 23s.
4. Test: I changed only doctor-service (commit b1dc86d). Run #5 built, tested, scanned and pushed doctor-service only. Success in 2m 48s.
5. Second problem: two workflows ran for the same commit (HealthCare CI #12 and Path CI #5). Fix: disabled the trainer's two workflows and made healthcare-ci.yml manual only (commit 180837b).
6. Test again (commit 4a057b7): run #6 ran only the Path CI. Success in 2m 33s. Docker Hub got the new tag 4a057b76...

**Commands**

Run these in this order.

**1. Create the path workflow**

Creates the second workflow that builds only the changed services.

```bash
cd ~/projects/HealthCare-APP
git pull
ls .github/workflows
cat > .github/workflows/healthcare-path-ci.yml <<'EOF'
...(the file shown below)...
EOF
```

**2. Check YAML, commit, push**

Checks the YAML, shows changed files, commits and pushes.

```bash
python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1])); print('YAML OK')" .github/workflows/healthcare-path-ci.yml
git add .github/workflows/healthcare-path-ci.yml
git commit -m "Add HealthCare path-based CI workflow"
git push
```

**3. Test the path trigger**



```bash
echo "# path test" >> healthcare-microservices/doctor-service/README.md
git add healthcare-microservices/doctor-service/README.md
git commit -m "Test path trigger on doctor-service"
git push
```

**4. Make the full CI manual-only**

Changes the trigger so the full pipeline runs only when I click Run workflow. This stops duplicate runs.

```bash
git diff --stat
git add .github/workflows/healthcare-path-ci.yml
git commit -m "Make full CI manual-only; path CI handles pushes"
git push
```

**Workflow used**

Workflow `healthcare-path-ci.yml`: the trigger and the `detect-changes` job.

```yaml
on:
  push:
    branches: [main, master]
    paths:
      - "healthcare-microservices/appointment-service/**"
      - "healthcare-microservices/doctor-service/**"
      - "healthcare-microservices/patient-service/**"
      - "healthcare-microservices/report-service/**"
      - "healthcare-microservices/user-service/**"
      - ".github/workflows/healthcare-path-ci.yml"
  pull_request:            # same paths
  workflow_dispatch:

jobs:
  detect-changes:
    steps:
      - uses: dorny/paths-filter@v3        # one filter per service
      - name: Build service matrix
        run: |
          echo "services=${CHANGED_SERVICES:-[]}" >> "$GITHUB_OUTPUT"
          echo "service_count=$(echo "${CHANGED_SERVICES:-[]}" | jq length)" >> "$GITHUB_OUTPUT"
  unit-test:
    needs: detect-changes
    if: ${{ needs.detect-changes.outputs.service_count != '0' }}
    strategy:
      fail-fast: false
      matrix:
        service: ${{ fromJSON(needs.detect-changes.outputs.services) }}
```
The fix for the "skipped every job" problem is the `jq length` line. The full file is in `.github/workflows/healthcare-path-ci.yml`.


**Why:** In a monorepo, building everything on every change wastes time and money. The detect-changes job turns changed folders into a JSON list, and the matrix builds just those. Two workflows on the same trigger caused duplicate runs and duplicate image pushes, so only one workflow now starts on push.

**Screenshots, in the order I did the work** (25; commands are highlighted)

<div align="center"><img src="assets/screenshots/s06-write-healthcare-path-ci-yml.webp" alt="Write healthcare-path-ci.yml" width="92%"><br><sub>Write healthcare-path-ci.yml. cat > .github/workflows/healthcare-path-ci.yml with push paths for the 5 service folders.</sub></div>

<div align="center"><img src="assets/screenshots/s06-check-and-commit-the-path-workflow.webp" alt="Check and commit the path workflow" width="92%"><br><sub>Check and commit the path workflow. grep jobs, YAML OK, commit eeb880c with 198 insertions.</sub></div>

<div align="center"><img src="assets/screenshots/s06-path-test-commit.webp" alt="Path test commit" width="92%"><br><sub>Path test commit. git add / commit / push: 'Test path trigger on doctor-service' (b1dc86d).</sub></div>

<div align="center"><img src="assets/screenshots/s06-push-then-the-python-edit.webp" alt="Push, then the Python edit" width="92%"><br><sub>Push, then the Python edit. Push eeb880c..b1dc86d. Next a small Python script changes the trigger lines in the file.</sub></div>

<div align="center"><img src="assets/screenshots/s06-path-ci-run-4-queued.webp" alt="Path CI run #4 queued" width="92%"><br><sub>Path CI run #4 queued. Commit eeb880c queued. detect-changes decides which services to build.</sub></div>

<div align="center"><img src="assets/screenshots/s06-path-ci-run-4-starts.webp" alt="Path CI run #4 starts" width="92%"><br><sub>Path CI run #4 starts. 'HealthCare Path CI' started with detect-changes first, then unit tests per service.</sub></div>

<div align="center"><img src="assets/screenshots/s06-path-ci-run-4-success-2m-23s.webp" alt="Path CI run #4 = Success (2m 23s)" width="92%"><br><sub>Path CI run #4 = Success (2m 23s). All services were built this time because the path workflow lists its own file as a trigger.</sub></div>

<div align="center"><img src="assets/screenshots/s06-docker-hub-appointment-service.webp" alt="Docker Hub: appointment-service" width="92%"><br><sub>Docker Hub: appointment-service. Tags: latest. Pushed 2 minutes ago.</sub></div>

<div align="center"><img src="assets/screenshots/s06-docker-hub-3-tags.webp" alt="Docker Hub: 3 tags" width="92%"><br><sub>Docker Hub: 3 tags. latest, eeb880c... and 40d32abf... (SHA tags).</sub></div>

<div align="center"><img src="assets/screenshots/s06-duplicate-runs-problem.webp" alt="Duplicate runs problem" width="92%"><br><sub>Duplicate runs problem. Two runs for the same commit (HealthCare CI #12 and Path CI #5). Both workflows were running on every push.</sub></div>

<div align="center"><img src="assets/screenshots/s06-path-trigger-only-doctor-service.webp" alt="Path trigger: only doctor-service" width="92%"><br><sub>Path trigger: only doctor-service. I changed only doctor-service. The jobs list shows doctor-service only.</sub></div>

<div align="center"><img src="assets/screenshots/s06-path-run-5-success-2m-48s.webp" alt="Path run #5 = Success (2m 48s)" width="92%"><br><sub>Path run #5 = Success (2m 48s). Only doctor-service was built, tested, scanned and pushed.</sub></div>

<div align="center"><img src="assets/screenshots/s06-docker-hub-doctor-service-4-tags.webp" alt="Docker Hub: doctor-service, 4 tags" width="92%"><br><sub>Docker Hub: doctor-service, 4 tags. Repository size 182 MB. 4 tags.</sub></div>

<div align="center"><img src="assets/screenshots/s06-docker-hub-tag-list.webp" alt="Docker Hub tag list" width="92%"><br><sub>Docker Hub tag list. latest, b1dc86d..., eeb880c..., 40d32abf...</sub></div>

<div align="center"><img src="assets/screenshots/s06-actions-list-both-success.webp" alt="Actions list: both success" width="92%"><br><sub>Actions list: both success. 6 workflow runs, the latest two are green.</sub></div>

<div align="center"><img src="assets/screenshots/s06-python-script-changed.webp" alt="Python script: CHANGED" width="92%"><br><sub>Python script: CHANGED. The script replaces the 'on:' block in healthcare-path-ci.yml. It printed CHANGED.</sub></div>

<div align="center"><img src="assets/screenshots/s06-make-the-full-ci-manual-only.webp" alt="Make the full CI manual-only" width="92%"><br><sub>Make the full CI manual-only. git diff --stat, then commit 180837b 'Make full CI manual-only; path CI handles pushes'.</sub></div>

<div align="center"><img src="assets/screenshots/s06-push-180837b.webp" alt="Push 180837b" width="92%"><br><sub>Push 180837b. Pushed 180837b..4a057b7. This ended the duplicate runs.</sub></div>

<div align="center"><img src="assets/screenshots/s06-run-6-queued.webp" alt="Run #6 queued" width="92%"><br><sub>Run #6 queued. Run #6 'Test path trigger on doctor-service' for commit 4a057b7. Only the Path CI ran this time.</sub></div>

<div align="center"><img src="assets/screenshots/s06-run-6-in-progress.webp" alt="Run #6 in progress" width="92%"><br><sub>Run #6 in progress. detect-changes done, unit test and sonar for doctor-service.</sub></div>

<div align="center"><img src="assets/screenshots/s06-run-6-docker-push-running.webp" alt="Run #6: Docker push running" width="92%"><br><sub>Run #6: Docker push running. docker push for doctor-service is the last job.</sub></div>

<div align="center"><img src="assets/screenshots/s06-run-6-success-2m-33s.webp" alt="Run #6 = Success (2m 33s)" width="92%"><br><sub>Run #6 = Success (2m 33s). The duplicate runs are gone. One workflow, one run.</sub></div>

<div align="center"><img src="assets/screenshots/s06-docker-hub-5-tags-200-6-mb.webp" alt="Docker Hub: 5 tags, 200.6 MB" width="92%"><br><sub>Docker Hub: 5 tags, 200.6 MB. doctor-service now has 5 tags. Size 200.6 MB.</sub></div>

<div align="center"><img src="assets/screenshots/s06-docker-hub-tag-with-4a057b76.webp" alt="Docker Hub: tag with 4a057b76" width="92%"><br><sub>Docker Hub: tag with 4a057b76. New tag 4a057b76... on top of latest.</sub></div>

<div align="center"><img src="assets/screenshots/s06-sonarcloud-doctor-service-re-scanned.webp" alt="SonarCloud: doctor-service re-scanned" width="92%"><br><sub>SonarCloud: doctor-service re-scanned. doctor-service was analysed again (15:32 run). Passed.</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| Path workflow skipped every job | `outputs.count` does not exist in paths-filter. Count the `changes` list with `jq length`. |
| Two workflows ran on every push (duplicate runs and pushes) | Disabled the trainer's two workflows and made the full pipeline manual only (commit `180837b`). |

---

### Step 7: Self-hosted runner on AWS EC2

<div align="center"><img src="assets/diagrams/step-7.svg" alt="Step 7" width="100%"></div>

**Jira:** epic CP-1

**Goal:** Run a job on my own server instead of a GitHub-hosted machine.

**Where I worked:** AWS console, then SSH into the EC2 server. Then the GitHub Actions tab.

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

**Commands**

Run these in this order.

**1. Install tools on EC2**

Installs Git, Java 17, Maven and Docker on the server (over SSH).

```bash
java -version
mvn -v
sudo apt install -y git curl unzip openjdk-17-jdk maven
sudo apt install -y docker.io docker-buildx
sudo systemctl enable --now docker
```

**2. Let the ubuntu user run Docker**

Adds the user to the docker group. Log out and in again to use it.

```bash
docker run hello-world      # permission denied
sudo usermod -aG docker ubuntu
exit                          # log out, log in again
docker run hello-world      # works
```

**3. Download the runner**

Downloads and unpacks the GitHub runner program on the server.

```bash
mkdir -p ~/actions-runner && cd ~/actions-runner
VER=$(curl -s https://api.github.com/repos/actions/runner/releases/latest | grep '"tag_name"' | cut -d '"' -f4 | tr -d v)
echo $VER
curl -o runner.tar.gz -L https://github.com/actions/runner/releases/download/v$VER/actions-runner-linux-x64-$VER.tar.gz
tar xzf runner.tar.gz
ls
```

**4. Register and start as a service**



```bash
./config.sh --url https://github.com/Jhansi-112/HealthCare-APP --token <registration-token-from-GitHub>
# runner name: ec2-java-build    label: java-build
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
```

**5. Workflow file: commit and push**

Saves the self-hosted workflow and sends it to GitHub.

```bash
python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1])); print('YAML OK')" .github/workflows/healthcare-selfhosted-ci.yml
git add .github/workflows/healthcare-selfhosted-ci.yml
git commit -m "Add manual workflow that runs on the self-hosted EC2 runner"
git push
```

**Workflow used**

Workflow `healthcare-selfhosted-ci.yml`:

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
      - uses: actions/checkout@v4
      - name: Show runner details
        run: |
          echo "Running on host: $(hostname)"
          whoami
          java -version
          mvn -v
          docker --version
      - name: Run unit tests
        run: mvn -B -ntp test
      - name: Build Docker image
        run: docker build -t doctor-service:selfhosted .
```


**Why:** A self-hosted runner gives control of the machine, tools and cost. The label java-build routes the job to my server. On a public repo it must be locked down: manual start only, approval for outside contributors, read-only token, and the server stopped when idle.

**Screenshots, in the order I did the work** (20; commands are highlighted)

<div align="center"><img src="assets/screenshots/s07-ec2-instance-running.webp" alt="EC2 instance running" width="92%"><br><sub>EC2 instance running. t3.micro instance 'github-runner-java' is Running. Account number and public IP are hidden.</sub></div>

<div align="center"><img src="assets/screenshots/s07-java-and-mvn-not-found.webp" alt="java and mvn not found" width="92%"><br><sub>java and mvn not found. java and mvn were missing, so I installed git, curl, unzip, OpenJDK 17 and Maven with apt.</sub></div>

<div align="center"><img src="assets/screenshots/s07-java-maven-docker-install.webp" alt="Java, Maven, Docker install" width="92%"><br><sub>Java, Maven, Docker install. Java 17.0.20.1 and Maven 3.8.7 found. Then sudo apt install -y docker.io docker-buildx.</sub></div>

<div align="center"><img src="assets/screenshots/s07-docker-permission-denied.webp" alt="Docker permission denied" width="92%"><br><sub>Docker permission denied. docker run hello-world gave 'permission denied'. I added the user to the docker group with usermod, logged out and in again.</sub></div>

<div align="center"><img src="assets/screenshots/s07-docker-works-for-ubuntu-user.webp" alt="Docker works for ubuntu user" width="92%"><br><sub>Docker works for ubuntu user. docker run hello-world pulled the image and printed Hello from Docker!.</sub></div>

<div align="center"><img src="assets/screenshots/s07-fork-pull-request-approval.webp" alt="Fork pull request approval" width="92%"><br><sub>Fork pull request approval. Settings > Actions: 'Require approval for all external contributors' is selected. This protects the self-hosted runner.</sub></div>

<div align="center"><img src="assets/screenshots/s07-new-self-hosted-runner-page.webp" alt="New self-hosted runner page" width="92%"><br><sub>New self-hosted runner page. GitHub warns that self-hosted runners on public repos are not recommended. I chose Linux / x64.</sub></div>

<div align="center"><img src="assets/screenshots/s07-download-the-runner.webp" alt="Download the runner" width="92%"><br><sub>Download the runner. mkdir actions-runner, curl the runner package (version 2.338.2), tar xzf, ls shows config.sh and run.sh.</sub></div>

<div align="center"><img src="assets/screenshots/s07-register-the-runner.webp" alt="Register the runner" width="92%"><br><sub>Register the runner. config.sh asked for the runner name (ec2-java-build) and label (java-build). Runner added, settings saved.</sub></div>

<div align="center"><img src="assets/screenshots/s07-runner-service-is-running.webp" alt="Runner service is running" width="92%"><br><sub>Runner service is running. svc.sh status: active (running). The runner connected to GitHub and listens for jobs (version 2.338.2).</sub></div>

<div align="center"><img src="assets/screenshots/s07-runner-is-idle.webp" alt="Runner is Idle" width="92%"><br><sub>Runner is Idle. Runners page: ec2-java-build, labels self-hosted Linux X64 java-build, status Idle.</sub></div>

<div align="center"><img src="assets/screenshots/s07-write-the-self-hosted-workflow.webp" alt="Write the self-hosted workflow" width="92%"><br><sub>Write the self-hosted workflow. cat > .github/workflows/healthcare-selfhosted-ci.yml with runs-on: [self-hosted, linux, java-build].</sub></div>

<div align="center"><img src="assets/screenshots/s07-commit-ac65b24-and-push.webp" alt="Commit ac65b24 and push" width="92%"><br><sub>Commit ac65b24 and push. YAML OK, commit ac65b24 'Add manual workflow that runs on the self-hosted EC2 runner' (37 insertions). Pushed 4a057b7..ac65b24.</sub></div>

<div align="center"><img src="assets/screenshots/s07-run-1-queued-on-ec2.webp" alt="Run #1 queued on EC2" width="92%"><br><sub>Run #1 queued on EC2. HealthCare Self-Hosted CI run #1 started manually. Job: Build and test on EC2 runner.</sub></div>

<div align="center"><img src="assets/screenshots/s07-runner-busy.webp" alt="Runner busy" width="92%"><br><sub>Runner busy. On the runner page the Active Job shows the workflow running on ec2-java-build.</sub></div>

<div align="center"><img src="assets/screenshots/s07-runner-job-done-29-s.webp" alt="Runner job done (29 s)" width="92%"><br><sub>Runner job done (29 s). The job on the runner finished in 29 s.</sub></div>

<div align="center"><img src="assets/screenshots/s07-run-1-success-1m-33s.webp" alt="Run #1 = Success (1m 33s)" width="92%"><br><sub>Run #1 = Success (1m 33s). Latest attempt #2 passed. The first attempt had failed with 'No space left on device', so I made the disk bigger (8 to 20 GiB).</sub></div>

<div align="center"><img src="assets/screenshots/s07-workflow-page.webp" alt="Workflow page" width="92%"><br><sub>Workflow page. One run of 'HealthCare Self-Hosted CI - Jhansi', 1m 33s. The Run workflow button is for starting it by hand.</sub></div>

<div align="center"><img src="assets/screenshots/s07-run-2-success-35-s.webp" alt="Run #2 = Success (35 s)" width="92%"><br><sub>Run #2 = Success (35 s). The second run took 35 s.</sub></div>

<div align="center"><img src="assets/screenshots/s07-runner-offline.webp" alt="Runner Offline" width="92%"><br><sub>Runner Offline. At the end the runner shows Offline, because the EC2 machine is not running.</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| `java` and `mvn` not found on EC2 | They were not installed. `sudo apt install -y git curl unzip openjdk-17-jdk maven`. |
| `docker` permission denied on EC2 | The user was not in the docker group. `sudo usermod -aG docker ubuntu`, then log in again. |
| `No space left on device` on the runner | The 8 GiB disk was full. Grow the volume to 20 GiB, then `growpart` and `resize2fs`. |

---

### Step 8: README, Jira link and wrap-up

<div align="center"><img src="assets/diagrams/step-8.svg" alt="Step 8" width="100%"></div>

**Jira:** epic CP-1

**Goal:** Document the work and connect the code to the tracker.

**Where I worked:** VS Code, the terminal, GitHub and Jira.

**What I did**

1. Wrote the project README and pushed it (commit af7a914, 180 insertions).
2. Created branch CP-1-ci-pipeline-health-care-app, committed "CP-1 Link Jira epic in README" and pushed with git push -u origin.
3. Opened pull request #3 and merged it. Jira (CP-1, Development panel) shows the pull request as MERGED.
4. The repo page shows 24 commits and the latest merge commit. The fork compare page shows 20 commits and 45 files changed against the trainer's repo.

**Commands**

Run these in this order.

**1. Commit the README**

Saves the README and sends it to GitHub.

```bash
git status --short
git add README.md
git commit -m "Add project README: pipeline, setup, results, problems and fixes"
git push
```

**2. Branch named after the Jira ticket**

Makes a branch with the Jira key in its name so Jira links it to the ticket.

```bash
git diff --stat
git add README.md
git commit -m "CP-1 Link Jira epic in README"
git push -u origin CP-1-ci-pipeline-health-care-app
```

**Why:** Putting the Jira key (CP-1) in the branch name and commit message lets Jira show the branch, commit and pull request on the ticket. That is traceability from idea to code.

**Screenshots, in the order I did the work** (4; commands are highlighted)

<div align="center"><img src="assets/screenshots/s08-readme-commit-af7a914.webp" alt="README commit af7a914" width="92%"><br><sub>README commit af7a914. Commit af7a914 'Add project README: pipeline, setup, results, problems and fixes' (180 insertions). Pushed ac65b24..af7a914.</sub></div>

<div align="center"><img src="assets/screenshots/s08-repo-page.webp" alt="Repo page" width="92%"><br><sub>Repo page. HealthCare-APP is Public, forked from the trainer's repo. 22 commits. Latest commit: Add project README.</sub></div>

<div align="center"><img src="assets/screenshots/s08-jira-branch-and-push.webp" alt="Jira branch and push" width="92%"><br><sub>Jira branch and push. git commit 'CP-1 Link Jira epic in README' on branch CP-1-ci-pipeline-health-care-app, then git push -u origin.</sub></div>

<div align="center"><img src="assets/screenshots/s08-jira-sees-the-pull-request.webp" alt="Jira sees the pull request" width="92%"><br><sub>Jira sees the pull request. Jira CP-1 > Development shows pull request #3 'CP-1 Link Jira epic in README' as MERGED.</sub></div>

---

## Results

- Full pipeline: 15 green jobs (5 unit tests, 5 Sonar scans, 5 Docker jobs). Run #10 took 2 min 37 s.
- 5 SonarCloud projects, all Quality Gate **Passed**.
- 5 Docker Hub repositories, each with a commit SHA tag and `latest`.
- A change in `doctor-service` only: the path pipeline built **only doctor-service** (run #5: 2 min 48 s, run #6: 2 min 33 s).
- EC2 runner job: Success (run #1 in 1 min 33 s, run #2 in 35 s).

**Known limits:** coverage shows 0% (one small test per service, no coverage report yet). The Sonar Quality Gate does not block the pipeline yet. Sonar flags `http.csrf().disable()` in `user-service` for review. I did not change it.

## All problems and fixes

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | `NO_PUBKEY` when installing Docker | Commands pasted together, key file not saved | Download the key again, check it, add the source again |
| 2 | `git push`: password authentication is not supported | Account password used, not a token | `git credential-cache exit`, push with a token |
| 3 | Path workflow skipped every job | `outputs.count` does not exist in paths-filter | Count the `changes` list with `jq length` |
| 4 | Sonar failed: `invalid header value` | Hidden line break in the `SONAR_TOKEN` secret | Save the secret again as one clean line, re-run |
| 5 | Sonar needs a newer Java | Scanner needs JDK 21, app builds on 17 | Only the Sonar job uses JDK 21 |
| 6 | Duplicate runs and image pushes | Two workflows started on every push | Disabled the trainer's two, made the full pipeline manual only (commit `180837b`) |
| 7 | Images pushed on pull requests | No event check | `if: github.event_name != 'pull_request'` |
| 8 | Build folders in Git | No `.gitignore` | Added `.gitignore` |
| 9 | Quality Gate "Not computed" | First analysis has nothing to compare | Expected. It passed later. |
| 10 | `java` and `mvn` not found on EC2 | Not installed yet | `sudo apt install -y git curl unzip openjdk-17-jdk maven` |
| 11 | `docker` permission denied on EC2 | User not in the docker group | `sudo usermod -aG docker ubuntu`, log in again |
| 12 | `No space left on device` on the runner | 8 GiB disk full | Grew the volume to 20 GiB (`growpart`, `resize2fs`) |
| 13 | Typo in the repo name | Original fork name misspelled | Renamed to `HealthCare-APP` |

**What I learned**

- Check every command's output before the next one.
- A matrix with `fail-fast: false` shows the full picture in one run.
- Path filters save time in a monorepo, but check which outputs an action really has.
- Never print or commit credentials. Paste secrets without line breaks.
- Tag images with the commit SHA so each image traces to a commit.
- Size the build server disk for Docker images.
- On a public repo, keep self-hosted runner jobs manual and require approval for forks.
- Stop cloud servers when they are idle.

**Next steps:** fail the pipeline when the Quality Gate fails, add a coverage report, add dependency scanning, use short-lived runners, add CD to Kubernetes.



## Final project structure

```text
HealthCare-APP/
├── README.md
├── index.html
├── assets/
│   ├── diagrams/        hero, tools, architecture, workflow, jira, step-1 ... step-8 (SVG)
│   └── screenshots/     all screenshots (WebP)
├── .github/workflows/
│   ├── healthcare-path-ci.yml
│   ├── healthcare-ci.yml
│   ├── healthcare-selfhosted-ci.yml
│   ├── java-services-ci.yml           (disabled, trainer's file)
│   └── java-services-path-ci.yml      (disabled, trainer's file)
└── healthcare-microservices/
    ├── appointment-service/
    ├── doctor-service/
    ├── patient-service/
    ├── report-service/
    └── user-service/
```

## Run it yourself

1. Fork this repo.
2. Make your own SonarCloud organization and five projects. Make a Docker Hub access token.
3. In your fork: Settings, Secrets and variables, Actions. Add the secrets `DOCKER_USERNAME`, `DOCKER_PASSWORD`, `SONAR_TOKEN` and the variable `SONAR_ORGANIZATION`.
4. Open the Actions tab, pick **HealthCare Path CI** (or the full pipeline), click **Run workflow**.
5. Change one file inside `doctor-service/` and push. Only `doctor-service` builds.

**Result:** tests, scans and Docker images for the changed services, with no manual work.

<div align="center"><sub>Built step by step with GitHub Actions, Maven, SonarCloud, Docker, AWS and Jira.<br>Jhansi Bukke</sub></div>
