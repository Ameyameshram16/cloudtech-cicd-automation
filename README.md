# CloudTech – Automated CI/CD Deployment on AWS

A hands-on DevOps project that automates the build and deployment of a static website using GitHub, Jenkins, Docker, Amazon ECR, and K3s Kubernetes on AWS.

## Project overview

A code change pushed to the GitHub `main` branch sends a webhook to Jenkins. Jenkins checks out the source, builds a Docker image, authenticates to Amazon Elastic Container Registry (ECR), pushes a versioned image, and updates the Kubernetes Deployment. Kubernetes performs a rolling update of the website containers.

## Architecture

```text
Developer change
      |
      v
GitHub repository (main)
      |
      | GitHub webhook
      v
Jenkins pipeline on Amazon EC2
      |
      +--> Checkout source
      |
      +--> Build Docker image
      |
      +--> Authenticate to Amazon ECR
      |
      +--> Push versioned image
      |
      v
Amazon ECR (private image repository)
      |
      v
K3s Kubernetes on the same EC2 instance
      |
      +--> Deployment (2 replicas)
      |
      +--> Service (NodePort)
      |
      v
CloudTech website
```

## Technology stack

- **AWS EC2** – Amazon Linux 2023 host for the self-managed tools
- **Jenkins** – CI/CD automation
- **GitHub** – Public source-code repository and webhook trigger
- **Docker** – Container image build
- **Amazon ECR** – Private Docker image registry
- **K3s / Kubernetes** – Container orchestration and rolling deployment
- **Nginx Alpine** – Web server inside the application container
- **HTML, CSS, JavaScript** – Static website

## Pipeline stages

1. **Checkout** – Jenkins retrieves the latest source from the GitHub `main` branch.
2. **Build Docker Image** – Builds the website image from the `Dockerfile`, using the Jenkins build number as the image tag.
3. **Authenticate with ECR** – Uses the EC2 instance role to obtain an ECR login token.
4. **Push to ECR** – Tags and pushes the image to the private `cloudtech` repository.
5. **Deploy to Kubernetes** – Updates the `cloudtech` Deployment to the new ECR image and waits for the rollout to complete.

## Kubernetes deployment

- Deployment name: `cloudtech`
- Desired replicas: `2`
- Container port: `80`
- Service exposure: NodePort (the project was tested through port `30080`)
- Image source: Amazon ECR private repository

Both replicas ran on the same EC2 node. This demonstrates Kubernetes replica management and rolling updates, but it is **not high availability across multiple EC2 instances or availability zones**.

## Repository structure

```text
.
├── Dockerfile
├── Jenkinsfile
├── cloudtech-deployment.yaml
├── cloudtech-service.yaml
├── index.html
├── style.css
├── script.js
├── README.md
└── screenshots/
    ├── live-website-version-2.webp
    ├── github-webhook-delivery.webp
    ├── ecr-repository.webp
    ├── kubernetes-deployment.webp
    ├── jenkins-pipeline-job.webp
    └── jenkins-login-page.webp
```

## Screenshots

### Live website – Version 2

![CloudTech website](screenshots/live-website-version-2.webp)

### GitHub webhook

![GitHub webhook delivery](screenshots/github-webhook-delivery.webp)

### Amazon ECR repository

![Amazon ECR repository](screenshots/ecr-repository.webp)

### Kubernetes deployment verification

![Kubernetes deployment](screenshots/kubernetes-deployment.webp)

### Jenkins pipeline job

![Jenkins pipeline job](screenshots/jenkins-pipeline-job.webp)

## How the project was tested

- Confirmed Jenkins could clone the public GitHub repository.
- Built the Docker image successfully.
- Authenticated to Amazon ECR and pushed a versioned image.
- Configured Kubernetes to pull the image from ECR using an image pull secret.
- Verified two Kubernetes pods reached `Running` and `Ready`.
- Updated the website source in GitHub and observed a webhook delivery.
- Confirmed Jenkins detected the new commit, built and pushed a new image, and completed the Kubernetes rolling update.
- Refreshed the website and verified the visible text `CI/CD Automated Deployment - Version 2`.

## Security and operational notes

- Do not commit AWS access keys, passwords, Kubernetes credentials, Jenkins secrets, or registry tokens to GitHub.
- The ECR image pull secret uses a time-limited ECR authorization token. In a long-running deployment, configure a secure token-refresh mechanism.
- Restrict Jenkins access (port `8080`) to trusted IP addresses. Do not expose the Kubernetes API (port `6443`) publicly.
- The project used a single EC2 instance for learning and cost control. It is not a production high-availability architecture.
- The EC2 public IP and other temporary infrastructure details are intentionally not documented here.

## Cleanup performed after the demo

The AWS infrastructure was used as a temporary learning environment. Before deleting resources, preserve this repository and its screenshots in GitHub.

When cleaning up AWS, review and remove the resources that were created for this project, such as:
- EC2 instance
- Associated EBS volumes and snapshots, if no longer required
- Elastic IP address, if allocated
- Security group rules created only for the project
- IAM role and attached policies created only for the project
- Amazon ECR image repository `cloudtech` and its images

Check the AWS billing console after cleanup. Keep the GitHub repository; deleting AWS resources does not require deleting the source repository.

## Learning outcomes

- Built a Docker image for a static website.
- Created a Jenkins declarative pipeline.
- Connected GitHub webhooks to Jenkins.
- Published versioned container images to Amazon ECR.
- Deployed an application to Kubernetes using K3s.
- Verified Kubernetes rolling updates after a source-code change.
