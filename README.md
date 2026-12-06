# CloudTech – End-to-End CI/CD Automation on AWS

An end-to-end DevOps project demonstrating automated application deployment using **Jenkins, Docker, Amazon ECR, Kubernetes (K3s), AWS EC2, and GitHub Webhooks**.

The project automates the process of building a Docker image, publishing it to Amazon ECR, and deploying updated application versions to a Kubernetes cluster whenever code changes are pushed to GitHub.

---

## Project Overview

CloudTech is a static website hosted inside an Nginx Docker container. A Jenkins pipeline automates the build, image publishing, and Kubernetes deployment process.

The project demonstrates practical experience with:

- Continuous Integration and Continuous Deployment (CI/CD)
- Docker image creation and containerization
- Jenkins declarative pipelines
- AWS infrastructure and container registry
- Kubernetes deployments and rolling updates
- GitHub webhook integration
- Linux administration and automation

## Architecture

```text
        Developer
            |
            v
       GitHub Repository
            |
            | GitHub Webhook
            v
       Jenkins on AWS EC2
            |
            v
       Docker Image Build
            |
            v
       Amazon ECR
            |
            v
       Kubernetes (K3s)
            |
            v
       CloudTech Website
```

## Technology Stack

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosts Jenkins and K3s |
| Amazon Linux 2023 | Operating system |
| Jenkins | CI/CD automation |
| GitHub | Source code management |
| GitHub Webhooks | Automated pipeline triggers |
| Docker | Application containerization |
| Amazon ECR | Docker image registry |
| K3s Kubernetes | Container orchestration |
| Nginx | Web server |
| Linux | Server administration |

## CI/CD Workflow

The Jenkins pipeline consists of the following stages:

1. **Checkout:** Retrieves application source code from GitHub.
2. **Build Docker Image:** Builds a Docker image using the project Dockerfile.
3. **Authenticate with ECR:** Authenticates Docker with Amazon ECR using AWS CLI.
4. **Push to ECR:** Tags and pushes the image to the ECR repository.
5. **Deploy to Kubernetes:** Updates the Kubernetes Deployment with the new image.
6. **Verify Rollout:** Waits for Kubernetes to complete the deployment rollout.

## Kubernetes Deployment

The application is deployed using a Kubernetes Deployment with two replicas.

- Deployment name: `cloudtech`
- Replicas: 2
- Container port: 80
- Container image: Amazon ECR
- Update strategy: Kubernetes rolling update

**Infrastructure note:** Both replicas run on a single EC2-hosted K3s node. This demonstrates Kubernetes deployment and rolling-update functionality, but does not provide node-level high availability.

## AWS Infrastructure

The project used:

- One EC2 instance (`t3.large`)
- Amazon Linux 2023
- Jenkins CI/CD server
- Docker Engine
- K3s Kubernetes
- Amazon ECR private repository
- IAM instance role for AWS access
- EC2 security group rules

The temporary project infrastructure was terminated after testing. The GitHub repository is retained as the project record.

## Project Screenshots

Screenshots below document the implementation and successful pipeline execution.

### 1. CloudTech Website

![CloudTech Website](screenshots/website.webp)

### 2. Jenkins Pipeline

![Jenkins Pipeline](screenshots/jenkins-pipeline.webp)

### 3. GitHub Webhook

![GitHub Webhook](screenshots/github-webhook.webp)

### 4. Amazon ECR Image

![Amazon ECR](screenshots/ecr-image.webp)

### 5. Kubernetes Pods

![Kubernetes Pods](screenshots/kubernetes-pods.webp)

### 6. Kubernetes Deployment

![Kubernetes Deployment](screenshots/kubernetes-deployment.webp)

> Add your actual screenshots to the `screenshots/` folder using these filenames. These image links will work once the files are committed to GitHub.

## Project Validation

The following results were observed during testing:

- Jenkins pipeline completed successfully.
- Docker image was built successfully.
- Image was pushed to Amazon ECR.
- Kubernetes Deployment image was updated.
- Kubernetes rollout completed successfully.
- Both application replicas reached `Running` status.
- GitHub webhook successfully triggered the Jenkins job after a repository update.
- Updated website content was visible through the Kubernetes NodePort service.

## Repository Structure

```text
cloudtech-cicd-automation/
│
├── Dockerfile
├── Jenkinsfile
├── cloudtech-deployment.yaml
├── cloudtech-service.yaml
│
├── index.html
├── style.css
├── script.js
│
├── screenshots/
│   ├── website.webp
│   ├── jenkins-pipeline.webp
│   ├── github-webhook.webp
│   ├── ecr-image.webp
│   ├── kubernetes-pods.webp
│   └── kubernetes-deployment.webp
│
└── README.md
```

## Key Learnings

Through this project, I gained hands-on experience with:

- Building an end-to-end CI/CD pipeline using Jenkins.
- Integrating GitHub Webhooks with Jenkins.
- Building and managing Docker images.
- Publishing container images to Amazon ECR.
- Deploying containerized applications on Kubernetes.
- Performing Kubernetes rolling updates.
- Configuring AWS IAM access for automation.
- Troubleshooting deployment and container-related issues.

## Future Improvements

- Add automated application testing.
- Integrate Prometheus and Grafana monitoring.
- Configure HTTPS using an Ingress controller.
- Add pipeline notifications.
- Implement automated rollback on deployment failure.
- Use a managed Kubernetes environment for a multi-node deployment.

---

**Author:** Ameya Meshram

**GitHub:** [Ameyameshram16](https://github.com/Ameyameshram16)

**Project Repository:** [CloudTech CI/CD Automation](https://github.com/Ameyameshram16/cloudtech-cicd-automation)

