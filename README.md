# Jenkins CI/CD Pipeline – Python Flask Application

## Project Overview

This project demonstrates an end-to-end CI/CD pipeline using **Jenkins, GitHub, Python Flask, Docker, and Ubuntu servers**.

The pipeline automatically checks out application code, installs dependencies, runs automated tests, builds a Docker image, pushes the image to Docker Hub, and deploys the application to a separate deployment server.

The project follows an industry-style Jenkins architecture with a dedicated Jenkins Controller, Jenkins Agent, and Application Deployment Server.

## Architecture

The project uses three Ubuntu servers:

| Server | Responsibility |
|---|---|
| Jenkins Controller | Manages Jenkins jobs and pipeline orchestration |
| Jenkins Agent | Executes checkout, testing, Docker build, image push, and deployment |
| Application Deployment Server | Runs the Flask application inside a Docker container |

### CI/CD Workflow

```text
Developer
   |
   | Push application code
   v
GitHub Private Repository
   |
   v
Jenkins Controller
   |
   | Pipeline orchestration
   v
Jenkins Agent
   |
   |-- Checkout application code
   |-- Create Python virtual environment
   |-- Install dependencies
   |-- Run pytest tests
   |-- Build Docker image
   |-- Push image to Docker Hub
   |
   v
Docker Hub
   |
   | Pull Docker image
   v
Application Deployment Server
   |
   | Run Docker container
   v
Python Flask Application
   |
   |-- http://SERVER_PUBLIC_IP/
   |-- http://SERVER_PUBLIC_IP/health
```

## Technologies Used

- Jenkins
- Jenkins Pipeline
- Ubuntu Linux
- Git and GitHub
- Python
- Flask
- Pytest
- Docker
- Docker Hub
- SSH
- Linux Shell Scripting

## GitHub Repositories

This project uses two GitHub repositories:

| Repository | Purpose |
|---|---|
| `cicd-jenkins-pipeline` | Contains the Jenkinsfile and pipeline configuration |
| `cicd-python-app` | Contains the Python Flask application |

The application repository is private and is accessed using Jenkins credentials.

## Docker Hub

Docker image repository:

```text
pradeepydv90/cicd-python-app
```

Images are tagged using the Jenkins build number.

Example:

```text
pradeepydv90/cicd-python-app:1
pradeepydv90/cicd-python-app:2
pradeepydv90/cicd-python-app:3
```

This provides versioned Docker images for deployments.

## Jenkins Configuration

### Jenkins Plugins

The following plugins are used:

- Git
- Pipeline
- SSH Build Agents
- SSH Agent
- Credentials Binding
- Generic Webhook Trigger

### Jenkins Agent

| Configuration | Value |
|---|---|
| Node Name | `python-docker-agent` |
| Agent Label | `docker-python` |
| Remote Root Directory | `/home/jenkins-agent/agent` |
| Agent User | `jenkins-agent` |
| Execution | SSH |

The Jenkins Agent performs the actual pipeline tasks. The Controller is responsible for orchestration.

### Jenkins Credentials

The following credentials are configured in Jenkins:

| Credential ID | Purpose |
|---|---|
| `jenkins-agent-ssh` | SSH connection from Controller to Agent |
| `github-app-repo` | Access to private GitHub application repository |
| `dockerhub-creds` | Docker Hub authentication |
| `deploy-server-ssh` | SSH connection from Agent to Deployment Server |

**Security:** Credentials are stored in Jenkins Credentials Manager instead of hardcoding passwords or private keys in the Jenkinsfile.

## Application Details

The application is built using Python Flask.

### Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Displays the application home page |
| `/health` | Returns application health status |

Example health response:

```json
{
  "status": "UP"
}
```

## CI/CD Pipeline Stages

The Jenkins pipeline contains the following stages:

### 1. Checkout Pipeline Repository

Jenkins checks out the repository containing the Jenkinsfile.

### 2. Checkout Application Repository

Jenkins checks out the private Python Flask application repository using the configured GitHub credential.

### 3. Setup Python Environment

Creates a Python virtual environment and installs the required dependencies.

### 4. Run Automated Tests

Runs the application test cases using pytest.

```bash
pytest -v
```

The pipeline continues only when the tests pass.

### 5. Build Docker Image

Builds the Docker image using the application Dockerfile.

```bash
docker build --pull -t pradeepydv90/cicd-python-app:${BUILD_NUMBER} .
```

### 6. Push Docker Image

Authenticates with Docker Hub and pushes the newly created image.

```text
pradeepydv90/cicd-python-app:<BUILD_NUMBER>
```

### 7. Deploy Application

Connects to the Application Deployment Server using SSH.

The deployment process:

- Pulls the latest image.
- Removes the previous application container.
- Starts a new container.
- Configures automatic restart.
- Maps host port 80 to container port 5000.

Example Docker commands:

```bash
docker pull pradeepydv90/cicd-python-app:3

docker rm -f cicd-python-app || true

docker run -d \
  --name cicd-python-app \
  --restart unless-stopped \
  -p 80:5000 \
  pradeepydv90/cicd-python-app:3
```

### 8. Verify Deployment

Checks whether the deployed application is responding.

Home page:

```bash
curl http://DEPLOYMENT_SERVER_IP/
```

Health endpoint:

```bash
curl http://DEPLOYMENT_SERVER_IP/health
```

Expected health response:

```json
{"status":"UP"}
```

## Deployment Configuration

| Configuration | Value |
|---|---|
| Deployment User | `deployuser` |
| Deployment Container | `cicd-python-app` |
| Docker Hub Image | `pradeepydv90/cicd-python-app` |
| Host Port | `80` |
| Container Port | `5000` |
| Restart Policy | `unless-stopped` |

Replace the deployment server IP with your actual server address when accessing the application.

## How to Run the Project

1. Configure the three Ubuntu servers.
2. Install Jenkins on the Controller.
3. Configure the Jenkins Agent using SSH.
4. Install Java, Git, Python, and Docker on the Agent.
5. Install Docker on the Deployment Server.
6. Configure SSH access from the Agent to the Deployment Server.
7. Add the required GitHub, Docker Hub, and SSH credentials in Jenkins.
8. Configure the Jenkins pipeline job using the pipeline repository.
9. Run the Jenkins pipeline.
10. Verify the application using the deployment server's public IP.

## Application Verification

After successful deployment, open:

```text
http://DEPLOYMENT_SERVER_PUBLIC_IP/
```

Health check:

```text
http://DEPLOYMENT_SERVER_PUBLIC_IP/health
```

Make sure the deployment server's cloud security group or firewall allows inbound TCP traffic on port 80.

## Troubleshooting

Some common pipeline issues:

| Error | Possible Cause |
|---|---|
| Host key verification failed | SSH host key is missing or does not match |
| Permission denied (publickey) | SSH key or username configuration issue |
| Docker permission denied | User does not have Docker access |
| Docker login failed | Incorrect Docker Hub credentials |
| Git checkout failed | Repository URL or GitHub credentials issue |
| Pytest failed | Application code or test failure |
| Container exits | Application startup or Docker configuration issue |

Check Jenkins **Console Output** to identify the failed stage and command.

## Project Highlights

- Implemented a Jenkins Controller-Agent architecture.
- Configured remote build execution using SSH.
- Integrated public and private GitHub repositories.
- Automated Python dependency installation.
- Implemented automated testing using pytest.
- Built and pushed Docker images to Docker Hub.
- Automated remote application deployment using SSH.
- Deployed the Flask application inside a Docker container.
- Verified application availability using HTTP and health-check endpoints.

## Learning Outcomes

This project provides hands-on experience with:

- CI/CD pipeline implementation.
- Jenkins administration and agent configuration.
- GitHub source-code integration.
- Jenkins credentials management.
- Python application testing.
- Docker image creation and publishing.
- SSH-based remote deployment.
- Linux server administration.
- Application deployment verification.

## Author

**DevOps CI/CD Hands-on Project**

Built to demonstrate an end-to-end Jenkins CI/CD workflow using Python, Docker, GitHub, and Ubuntu.
