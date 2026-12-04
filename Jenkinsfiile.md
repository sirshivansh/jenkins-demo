
# Jenkins CI/CD Demo

![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![GitHub](https://img.shields.io/badge/Version_Control-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/Cloud-AWS_EC2-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)

A hands-on DevOps demonstration repository showcasing automated Continuous Integration and Continuous Delivery (CI/CD) workflows using **Jenkins**, **GitHub Webhooks**, and a declarative **`Jenkinsfile`**.

---

## Overview

This repository serves as a practical sandbox for configuring, testing, and automating software delivery pipelines. Whenever new code is pushed to the `main` branch, GitHub notifies the Jenkins server via a webhook, automatically triggering a multi-stage pipeline to build, test, and deploy the application.

## Pipeline Workflow

```text
┌─────────────┐     ┌──────────────────┐     ┌──────────────────┐     ┌───────────┐     ┌────────────┐
│ GitHub Push │ ──▶ │ Webhook Trigger  │ ──▶ │ Jenkins Pipeline │ ──▶ │ Build &   │ ──▶ │ Deploy     │
│   (main)    │     │ (/github-webhook)│     │  (Jenkinsfile)   │     │ Unit Test │     │ Artifact   │
└─────────────┘     └──────────────────┘     └──────────────────┘     └───────────┘     └────────────┘

```

## Pipeline Stages

1. **Checkout:** Clones the repository and pulls the latest commit from the `main` branch.
2. **Build:** Installs project dependencies and compiles the application source code.
3. **Test:** Executes automated tests to validate functionality before packaging.
4. **Package / Dockerize:** Builds a deployable artifact or container image tagged with the Jenkins build number (`${BUILD_NUMBER}`).
5. **Deploy:** Deploys the verified build to the target environment.

## Repository Structure

```text
jenkins-demo/
├── Jenkinsfile          # Declarative CI/CD pipeline definition
├── README.md            # Project documentation
└── src/                 # Application source code and tests

```

## Prerequisites

* **Jenkins Server** (v2.4+) hosted locally or on an **AWS EC2** instance
* Required Jenkins Plugins:
* *Pipeline*
* *Git* & *GitHub Integration*
* *Docker Pipeline* *(optional, if building container images)*


* **Git** installed on the Jenkins agent/node

## Setup & Configuration

### 1. Clone the Repository

```bash
git clone [https://github.com/sirshivansh/jenkins-demo.git](https://github.com/sirshivansh/jenkins-demo.git)
cd jenkins-demo

```

### 2. Configure the Jenkins Job

1. Open your Jenkins Dashboard and click **New Item**.
2. Enter a job name (e.g., `jenkins-demo-pipeline`), select **Pipeline**, and click **OK**.
3. Under **Build Triggers**, check **GitHub hook trigger for GITScm polling**.
4. Under **Pipeline**:
* Set **Definition** to `Pipeline script from SCM`.
* Set **SCM** to `Git` and paste `https://github.com/sirshivansh/jenkins-demo.git`.
* Specify `*/main` as the branch and `Jenkinsfile` as the Script Path.


5. Click **Save**.

### 3. Add the GitHub Webhook

1. Go to your GitHub repository **Settings → Webhooks → Add webhook**.
2. Set **Payload URL** to:
```text
http://<YOUR-JENKINS-PUBLIC-IP>:8080/github-webhook/



3. Set **Content type** to `application/json`.
4. Select **Just the push event** and click **Add webhook**.

---

## Author

**Shivansh Mishra**

GitHub: [@sirshivansh](https://github.com/sirshivansh)



<FollowUp label="Want me to also generate the matching Jenkinsfile for this repo?" query="Generate a complete, ready-to-paste declarative Jenkinsfile to pair with this README.md in my jenkins-demo repository."/>

