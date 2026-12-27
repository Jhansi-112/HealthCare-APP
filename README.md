# HealthCare-APP: CI Pipeline for Java Microservices

![Path CI](https://github.com/Jhansi-112/HealthCare-APP/actions/workflows/healthcare-path-ci.yml/badge.svg)

**Live portfolio (with all screenshots, steps and animations):** https://jhansi-112.github.io/HealthCare-APP/

A GitHub Actions CI pipeline for a monorepo with **5 Spring Boot microservices**.
Every push is built, tested, scanned for code quality, packaged as a Docker image and
pushed to Docker Hub. A second pipeline builds **only the service that changed**.
A third workflow runs on **my own AWS EC2 server** (self-hosted runner).

> Hands-on DevOps project. I forked my trainer's classroom repo, then built, broke, fixed
> and extended the pipeline step by step. Every error in this README really happened.

## Goal, purpose, why

| | |
|---|---|
| **Goal** | Automate build, test, scan and image push for 5 Java services. |
| **Purpose** | Practise daily DevOps work: automation, quality gates, secrets, traceability, troubleshooting. |
| **Why** | To show I can build and debug a real CI pipeline, not only follow a tutorial. |

## Tools

Git · GitHub · GitHub Actions · Java 17 (Sonar scan on JDK 21) · Maven · Spring Boot 3.2.8 · Docker · Docker Hub · SonarCloud · Jira · AWS EC2 · Ubuntu on WSL2 · VS Code · YAML · jq

## Flow

```mermaid
flowchart LR
  Dev[Developer<br/>VS Code on WSL2] -->|git push| GH[GitHub repo<br/>master]
  Jira[Jira CP-1] -.branch, commit, PR.-> GH
  GH --> DC[detect-changes<br/>paths-filter]
  DC --> UT[unit-test<br/>matrix x services]
  UT --> SN[sonar<br/>SonarCloud]
  SN --> DP[docker-push]
  SN --> SC[(SonarCloud<br/>Quality Gate)]
  DP --> DH[(Docker Hub<br/>commit SHA + latest)]
  GH -. manual run .-> EC2[EC2 self-hosted runner<br/>label java-build]
```

## What the pipeline does

| Need | How the pipeline solves it |
|---|---|
| Manual builds are slow and easy to forget | Every push to `master` starts the pipeline |
| Bugs are found late | Unit tests and a SonarCloud scan run before any image is pushed |
| 5 services build one by one | A **matrix** builds all 5 in parallel |
| One failing service hides the others | `fail-fast: false` |
| A one-service change rebuilds everything | **Path-based pipeline** builds only the changed service |
| A hung job wastes build minutes | `timeout-minutes` on every job and step |
| Images cannot be traced to code | Each image is tagged with the **commit SHA** |
| Credentials in code | Docker and Sonar credentials are **GitHub secrets** |

## Workflows in `.github/workflows/`

| File | Starts when | What it does |
|---|---|---|
| `healthcare-path-ci.yml` | Push or pull request that changes a service folder (or manual) | Builds, tests, scans and pushes **only the changed services** |
| `healthcare-ci.yml` | **Manual only** | Full pipeline for all 5 services |
| `healthcare-selfhosted-ci.yml` | **Manual only** | Tests and builds `doctor-service` on my **EC2 runner** |
| `java-services-ci.yml`, `java-services-path-ci.yml` | Disabled | Trainer's original files, kept for reference |

## Screenshots

| Full pipeline: Success in 2m 37s | Docker Hub: 5 repositories |
|---|---|
| ![run 10](docs/img/30-527aca95.webp) | ![docker hub](docs/img/31-7284f857.webp) |

| SonarCloud: all 5 Passed | Path CI: only the changed service |
|---|---|
| ![sonar](docs/img/36-1bb55258.webp) | ![path run](docs/img/49-2fdcda76.webp) |

| The Sonar error I fixed | Self-hosted runner: Idle |
|---|---|
| ![sonar error](docs/img/20-661c1781.webp) | ![runner](docs/img/78-7ab478aa.webp) |

All 102 screenshots and photos, with the exact commands highlighted, are on the portfolio site.

## Setup

### Secrets and variable (Settings, Secrets and variables, Actions)

| Name | Type | Value |
|---|---|---|
| `DOCKER_USERNAME` | Secret | Docker Hub user name |
| `DOCKER_PASSWORD` | Secret | Docker Hub **access token** (not the account password) |
| `SONAR_TOKEN` | Secret | SonarCloud token |
| `SONAR_ORGANIZATION` | Variable | SonarCloud organization key (lowercase) |

Paste secret values as **one clean line**, with no line break at the end.

### Build one service by hand

```bash
cd healthcare-microservices/doctor-service
mvn -B clean install
java -jar target/doctor-service-0.0.1-SNAPSHOT.jar
docker build -t doctor-service:test .
```

## Self-hosted runner on AWS EC2

- Instance `github-runner-java`, t3.micro, region ap-south-1, Ubuntu 24.04 LTS, disk grown from 8 to 20 GiB.
- Tools: Git, OpenJDK 17, Maven, Docker. Runner version 2.338.2, name `ec2-java-build`, label `java-build`, installed as a service.
- Workflow uses `runs-on: [self-hosted, linux, java-build]`.
- **Safety on a public repo:** manual start only, fork pull requests need approval, read-only token.
- **Cost:** the server is stopped when not in use.

## Results

- Full pipeline: 15 green jobs (5 unit tests, 5 Sonar scans, 5 Docker jobs). Run #10: 2m 37s.
- 5 SonarCloud projects, all Quality Gate **Passed**.
- 5 Docker Hub repositories, each with a commit SHA tag and `latest`.
- Change in `doctor-service` only: the path pipeline builds **only doctor-service** (run #5: 2m 48s, run #6: 2m 33s).
- EC2 runner job: Success (run #1 in 1m 33s, run #2 in 35 s).

Known limits: coverage is 0% (one small test per service, no coverage report yet), the Sonar
Quality Gate does not block the pipeline yet, and Sonar flags `http.csrf().disable()` in
`user-service` for review (not changed).

## Problems I hit and how I fixed them

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | `NO_PUBKEY` when installing Docker | Several commands pasted together, key file not saved | Re-downloaded the key, checked the file, added the source again |
| 2 | `git push`: password authentication is not supported | Account password used, not a token | `git credential-cache exit`, push with a token |
| 3 | Path workflow skipped every job | `outputs.count` does not exist in paths-filter | Count the `changes` list with `jq length` |
| 4 | Sonar failed: `invalid header value` | Hidden line break in the `SONAR_TOKEN` secret | Saved the secret again as one clean line, re-ran |
| 5 | Sonar needs a newer Java | Scanner needs JDK 21, app builds on 17 | Sonar job uses JDK 21 only |
| 6 | Duplicate runs and image pushes | Two workflows started on every push | Disabled the trainer's two, full pipeline manual only |
| 7 | Images pushed on pull requests | No event check | `if: github.event_name != 'pull_request'` |
| 8 | Build folders in Git | No `.gitignore` | Added `.gitignore` |
| 9 | Quality Gate "Not computed" | First analysis has nothing to compare | Expected; Passed later |
| 10 | `java` and `mvn` not found on EC2 | Not installed yet | `sudo apt install -y git curl unzip openjdk-17-jdk maven` |
| 11 | `docker` permission denied on EC2 | User not in docker group | `sudo usermod -aG docker ubuntu`, log in again |
| 12 | `No space left on device` on the runner | 8 GiB disk full | Grew the volume to 20 GiB (`growpart`, `resize2fs`) |
| 13 | Typo in repo name | Original fork name misspelled | Renamed to `HealthCare-APP` |

## Project stages (tracked in Jira, epic CP-1)

| Stage | Work |
|---|---|
| 1 | Accounts: GitHub, Jira, Docker Hub, SonarCloud |
| 2 | Local toolchain on WSL2, manual build of one service, `.gitignore` |
| 3 | GitHub secrets and variable |
| 4 | CI pipeline: build, test, Sonar, Docker push, path-based pipeline, duplicate-run fix |
| 5 | Self-hosted runner on AWS EC2 |
| 6 | README, Jira link (PR #3 merged), wrap-up |

## What I learned

- Check every command's output before the next one.
- A matrix with `fail-fast: false` gives the full picture in one run.
- Path filters save time in a monorepo, but check which outputs an action really has.
- Never print or commit credentials. Paste secrets without line breaks.
- Tag images with the commit SHA so each image traces to a commit.
- Size the build server disk for Docker images.
- On a public repo, keep self-hosted runner jobs manual and require approval for forks.
- Stop cloud servers when they are idle.

## Next steps

Fail on a bad Quality Gate · add a coverage report · add dependency scanning (Snyk) ·
ephemeral runners and image cleanup · add CD (deploy to Kubernetes).

---
Built by **Jhansi Bukke** · DevOps / SRE · Hyderabad, India
