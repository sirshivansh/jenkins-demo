# Jenkins CI/CD Demo

A demonstration repository showcasing automated build, test, and deployment workflows using **Jenkins** and **GitHub Webhooks**.

## Overview
This project serves as a sandbox for configuring and testing Jenkins pipelines. Every push to the `main` branch triggers an automated Jenkins job via a GitHub webhook.

## Pipeline Stages
1. **Checkout:** Pulls the latest source code from the `main` branch.
2. **Build:** Compiles the application and installs required dependencies.
3. **Test:** Executes automated unit/integration tests to verify code integrity.
4. **Deploy:** Packages or deploys the build artifact to the target environment.

## Tech Stack
* **CI/CD:** Jenkins
* **Version Control:** Git & GitHub
* **Environment:** Linux / AWS EC2 *(update as needed)*

## Setup & Usage
1. Clone the repository:
   ```bash
   git clone [https://github.com/sirshivansh/jenkins-demo.git](https://github.com/sirshivansh/jenkins-demo.git)
   cd jenkins-demo
