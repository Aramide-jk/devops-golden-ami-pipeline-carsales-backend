DevOps — Golden AMI CI/CD Pipeline · JKAutos Backend
Automated pipeline for building, validating, and deploying a hardened Golden AMI to production  with zero-downtime deployments on AWS EC2 using CodeDeploy, Auto Scaling Groups, and a fully scripted infrastructure. No manual steps. No SSH into servers. No surprises at 3am.
This is the backend infrastructure layer for JKAutos, a car marketplace platform. Everything here — from AMI baking to deployment — is driven by code.

What This Does
Most teams deploy by SSHing into a server, pulling the latest code, and hoping nothing breaks. This project takes a different approach.
The idea is simple: bake everything into the AMI first, then deploy the AMI — not the code. Every release starts by building a fresh, tested, security-scanned machine image. That image becomes the source of truth for every EC2 instance in the Auto Scaling Group. When a new version ships, instances are replaced — not patched in place.
The result is deployments that are consistent, rollback-safe, and fast.

Architecture Overview
GitHub Push (main)
        │
        v
  GitHub Actions
        │
        ├──> CodeBuild (buildspec-docker.yml)
        │         └── Build & push Docker image to ECR
        │
        ├──> CodeBuild (buildspec-ami.yml)
        │         └── Bake Golden AMI via EC2 Image Builder
        │               ├── Install dependencies
        │               ├── Harden OS (via Systems Manager)
        │               └── Scan with Amazon Inspector
        │
        └──> CodeDeploy (appspec.yml)
                  └── Deploy to Auto Scaling Group
                        ├── before_install.sh
                        ├── Swap instances (zero downtime)
                        └── Health check → promote or rollback
<img width="1449" height="1552" alt="Screenshot 2025-12-23 231526" src="https://github.com/user-attachments/assets/00ff92a0-e5b6-4390-9d0a-8b85a0babf3e" />
<img width="2927" height="1368" alt="Screenshot 2025-12-23 211907" src="https://github.com/user-attachments/assets/e0d2e43a-ef57-4c90-8e5a-eca739488f9c" />


Key Files Explained
buildspec-ami.yml
This is the heart of the AMI baking process. It tells CodeBuild how to trigger EC2 Image Builder, wait for the image to finish building, run Amazon Inspector scans against it, and export the resulting AMI ID for downstream use. If Inspector finds critical vulnerabilities, the build fails — the bad image never reaches production.
buildspec-docker.yml
Handles the Docker side of things. Builds the backend image, tags it properly, and pushes it to Amazon ECR. The image is built with the production environment baked in — no runtime surprises.
appspec.yml
CodeDeploy reads this file to understand how to deploy. It maps which scripts to run at each lifecycle hook — before install, after install, application start — and tells CodeDeploy where to place files on the instance.
scripts/before_install.sh
Runs on every EC2 instance before the application is deployed. Handles things like stopping existing processes, cleaning up old deployment artifacts, and making sure the environment is in a known state before the new version lands.
infrastructure/
Contains the AWS resource definitions for the deployment target — the Auto Scaling Group, Launch Template (pointing to the latest Golden AMI), ALB target groups, and IAM roles. This is what the pipeline deploys into.
lambda/
Lambda functions that plug into the pipeline at specific points — for example, triggering an AMI promotion after a successful Inspector scan, or updating the Launch Template with the new AMI ID automatically so the next ASG scale-out uses the fresh image.
build-metadata.json
A lightweight tracking file updated on every build. Stores the AMI ID, build timestamp, Git commit SHA, and region. Useful for tracing exactly which image is running in production and auditing what shipped when.

Pipeline Breakdown
1. Code Push → Build Triggered
A push to main kicks off the pipeline. CodeBuild picks up both build specs — one for Docker, one for the AMI.
2. Docker Image Build
The backend Node.js application is containerised using the Dockerfile, tagged with the Git commit SHA, and pushed to ECR. This image is what runs inside the Golden AMI at deployment time.
3. Golden AMI Baking
EC2 Image Builder takes a base Amazon Linux 2023 AMI, installs the application and its dependencies, applies OS hardening through SSM documents, and produces a new AMI. The build-metadata.json is updated with the new AMI ID.
4. Security Scan
Amazon Inspector automatically scans the freshly baked AMI for CVEs and OS-level vulnerabilities. If anything critical is found, the pipeline stops. The image doesn't ship.
5. Launch Template Update
A Lambda function updates the ASG Launch Template to point to the new AMI ID. From this point, any new instance that spins up will use the hardened, tested image.
6. Zero-Downtime Deployment
CodeDeploy performs a rolling deployment across the Auto Scaling Group. It brings up new instances with the fresh AMI, runs health checks, and only terminates old instances once the new ones are confirmed healthy. If health checks fail, CodeDeploy rolls back automatically.

AWS Services Used
ServiceRoleCodeBuildRuns the AMI baking and Docker build pipelinesEC2 Image BuilderBuilds and hardens the Golden AMIAmazon InspectorScans the AMI for vulnerabilities before promotionSystems Manager (SSM)OS hardening and parameter managementCodeDeployHandles zero-downtime rolling deploymentsAuto Scaling GroupManages the EC2 fleetApplication Load BalancerRoutes traffic; used for health checks during deploymentAmazon ECRStores Docker imagesLambdaAutomates Launch Template updates post-bakeIAMLeast-privilege roles for every service in the pipeline

Prerequisites
Before running this pipeline, you need:

An AWS account with the appropriate IAM permissions
EC2 Image Builder pipeline configured in your region
An existing Auto Scaling Group and ALB set up (see infrastructure/)
CodeDeploy application and deployment group created and linked to the ASG
ECR repository for the Docker image
SSM Parameter Store values populated (database credentials, environment vars)
GitHub Actions secrets configured:

AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_REGION
ECR_REPOSITORY_URI




Deployment
Deployment is fully automated on push to main. There is no manual deploy step.
To trigger a deployment manually:
bash# Via AWS CLI — start a CodeDeploy deployment
aws deploy create-deployment \
  --application-name jkautos-backend \
  --deployment-group-name production \
  --deployment-config-name CodeDeployDefault.AllAtOnce \
  --github-location repository=Aramide-jk/DevOps-golden-ami-cicd-pipeline-JK_autos-backend,commitId=HEAD
To check deployment status:
bashaws deploy get-deployment --deployment-id d-XXXXXXXXX

Zero-Downtime Strategy
The zero-downtime behaviour comes from how CodeDeploy interacts with the ALB and ASG together:

CodeDeploy registers new instances with the ALB target group
ALB health checks run — traffic only shifts once instances pass
Old instances are deregistered from the ALB first (connection draining)
Old instances are terminated only after draining completes

At no point during a deployment is the application unavailable. If a new instance fails its health check, CodeDeploy stops the deployment and rolls back to the previous version automatically.

Local Development
bash# Clone the repo
git clone https://github.com/Aramide-jk/DevOps-golden-ami-cicd-pipeline-JK_autos-backend.git
cd DevOps-golden-ami-cicd-pipeline-JK_autos-backend

# Install dependencies
npm install

# Run locally
npm start

# Build Docker image locally
docker build -t jkautos-backend .
docker run -p 3000:3000 jkautos-backend
