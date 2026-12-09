# <Project Name>

## 1. Overview
A cloud-native infrastructure and container deployment solution designed to run a scalable, highly available backend service on AWS using Terraform, Docker, Kubernetes, and GitHub Actions.

**Objectives:**
- Provision isolated, multi-AZ cloud networking, compute, and database infrastructure via Infrastructure as Code.
- Package and orchestrate the application securely using hardened Docker containers and Kubernetes manifests.
- Automate configuration validation and container builds through a CI/CD workflow.

## 2. Architecture
The solution follows a standard three-tier VPC design across two Availability Zones (`AZ-a` and `AZ-b`) to separate public ingress from private compute and data layers.

**Main components:**
- **Networking:** Custom VPC with Public, Private App, and Private Data subnets across 2 AZs, Internet Gateway, NAT Gateway, and Application Load Balancer (ALB).
- **Compute:** Amazon EKS cluster running stateless containerized application pods with Horizontal Pod Autoscaling (HPA).
- **Database:** Multi-AZ Amazon RDS (PostgreSQL) with synchronous standby replication, ElastiCache Redis, and Amazon S3 for static assets/backups.
- **CI/CD:** GitHub Actions pipeline validating IaC/manifests and building/pushing images to Amazon ECR.
- **Security:** Least-privilege IAM roles (IRSA), strict Security Group rules, AWS Secrets Manager, and TLS encryption in transit.
- **Monitoring:** CloudWatch and Prometheus/Grafana for metrics, centralized container logs, and health alerts.

See the architecture diagram: `docs/architecture.png`

## 3. Technology Stack
| Technology | Purpose |
| :--- | :--- |
| **Terraform** | Provisions AWS VPC, subnets, security groups, EKS, and RDS infrastructure |
| **Docker** | Packages the application into a lightweight, multi-stage container image |
| **Kubernetes** | Orchestrates pod deployment, scaling (HPA), health probes, and routing |
| **GitHub Actions** | Automates Terraform/YAML validation and Docker image builds |
| **AWS (VPC, EKS, RDS, S3)** | Cloud networking, managed container orchestration, database, and storage |
| **draw.io** | System and network architecture diagramming |

## 4. Project Structure
```text
project/
├── infrastructure/    # Terraform files (vpc.tf, eks.tf, rds.tf, variables.tf, outputs.tf)
├── docker/            # Multi-stage Dockerfile and .dockerignore
├── kubernetes/        # K8s manifests (deployment.yaml, service.yaml, ingress.yaml, hpa.yaml)
├── .github/workflows/ # GitHub Actions CI pipeline (ci.yml)
├── docs/              # Architecture diagram (architecture.png / architecture.drawio)
└── README.md

5. Prerequisites
Git (>= 2.x)

Docker (>= 24.x)

Terraform (>= 1.5.x)

kubectl (>= 1.28.x)

6. Setup and Execution
Clone the repository
Bash
git clone <repository-url>
cd <project-directory>
Infrastructure (Offline Validation)
Bash
cd infrastructure
terraform init -backend=false
terraform fmt -check
terraform validate
Build the Docker image
Bash
cd docker
docker build -t <image-name>:latest .
Validate Kubernetes manifests
Bash
kubectl apply --dry-run=client -f kubernetes/
7. CI/CD Pipeline
Code is pushed or a pull request is opened against main.

Automated checks run (terraform fmt, terraform validate, and Kubernetes YAML validation).

Docker image is built and verified.

Image is tagged and pushed to the container registry (ECR) on merge to main.

Kubernetes deployment is updated with the new image tag.

8. Security and Reliability
Network isolation: Only the ALB resides in public subnets; app pods and databases run in private subnets with restricted Security Groups.

Least-privilege permissions: IAM roles scoped strictly to required resources; pods authenticate via IRSA.

Secrets management: Sensitive credentials injected via Secrets Manager / Kubernetes Secrets rather than hardcoded in code.

HTTPS and encryption: TLS terminated at the ALB; encryption at rest enabled for RDS volumes and S3 buckets.

Health checks and limits: Kubernetes livenessProbe, readinessProbe, and CPU/memory requests/limits configured on all pods.

Monitoring and backups: Centralized logging, metric alerts, and automated Multi-AZ RDS backups.

9. Testing and Validation
[x] Infrastructure configuration formatted and validated (terraform fmt, terraform validate).

[x] Docker image built successfully (docker build).

[x] Container startup and health check verified locally (docker run).

[x] Kubernetes manifests validated against client schema (kubectl apply --dry-run=client).

[x] CI/CD workflow YAML syntax verified.

10. Assumptions and Limitations
Assumptions:

Deployed on AWS within a single region across two Availability Zones.

Application is stateless and stores persistent data externally in RDS and S3.

Moderate baseline traffic with periodic spikes handled by HPA.

Limitations:

No live AWS account was available during the assessment, so terraform apply and live cluster deployment were not executed.

Placeholder values are used for domain names, TLS certificate ARNs, and remote state bucket names.
