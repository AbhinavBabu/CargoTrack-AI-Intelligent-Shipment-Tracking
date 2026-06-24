# CargoTrack: AI-Intelligent Shipment Tracking

![CargoTrack Logo](https://img.shields.io/badge/CargoTrack-AI--Powered-blue?style=for-the-badge)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)

CargoTrack is an enterprise-grade shipment tracking and logistics platform, enhanced with cutting-edge AI capabilities. Built as a Cloud Architecture Capstone Project, this platform leverages Amazon Bedrock and advanced machine learning services to provide intelligent routing, automated compliance checks, and a generative AI copilot.

## 🚀 Key Features

### 🤖 AI & Intelligent Features
- **Shipment Intelligence Copilot**: An interactive AI assistant that provides risk explanations, compliance recommendations, and timeline insights. Powered by **Amazon Bedrock (Nova Lite)** for fast, cost-effective, and highly capable generative AI inferences.
- **Intelligent Document Processing**: Automatically extracts critical logistics data from invoices, shipping labels, and customs documents using **Amazon Textract**.
- **Automated Compliance Checks**: SQS and LLM-driven autonomous agents that evaluate shipments for sanctions, dangerous goods, and regulatory compliance.
- **Route Intelligence Briefings**: Automatically generated AI briefings detailing potential weather, geopolitical, or logistical risks for specific routes.
- **Logistics Knowledge Base**: Built-in RAG (Retrieval-Augmented Generation) specialized catalogs for HS codes, incoterms, sanctions, and route intelligence.

### 📦 Core Logistics Features
- Comprehensive shipment management (Create, view, edit, cancel).
- Public tracking timeline with real-time status updates.
- Secure document uploading and management.
- CSV report generation for shipment history and summaries.
- Role-based access control (Admin & User roles).

---

## 🛠️ Technology Stack & AWS Architecture

The application is deployed on Amazon Web Services (AWS) using a modern, scalable, and cloud-native architecture.

### AWS Services Utilized
- **Compute & Orchestration**: Amazon EKS (Kubernetes), Amazon ECR, Application Load Balancer (ALB).
- **AI & Machine Learning**: **Amazon Bedrock (Nova Lite)**, **Amazon Textract**.
- **Database**: Amazon RDS (PostgreSQL), Amazon DynamoDB (Audit Logs).
- **Storage**: Amazon S3 (Documents, Terraform State).
- **Networking & Security**: Amazon VPC, CloudFront, AWS WAFv2, AWS KMS, Secrets Manager, IAM Roles for Service Accounts (IRSA).
- **Event-Driven Architecture**: Amazon EventBridge, Amazon SQS, AWS Lambda.
- **Monitoring & Observability**: Amazon CloudWatch, Amazon SNS.

### Application Stack
- **Frontend**: React, TypeScript, Vite, Tailwind CSS
- **Backend Services**: Node.js, Express, TypeScript, Prisma ORM
- **CI/CD & GitOps**: ArgoCD, GitHub Actions

---

## 🏗️ Infrastructure as Code (Terraform)

The entire AWS infrastructure is codified using **Terraform**. The architecture is highly modularized, ensuring reusability, security, and environment separation.

### Complete Terraform Structure

```text
cargotrack-infra/
├── bootstrap/          # Sets up the remote backend (S3 for state, DynamoDB for locks)
├── modules/            # Reusable infrastructure components
│   ├── audit/          # DynamoDB table for audit logging
│   ├── cdn/            # CloudFront distributions and WAFv2 WebACLs
│   ├── compute/        # Auto Scaling Groups, EC2 configurations
│   ├── database/       # RDS PostgreSQL instances, Secrets Manager
│   ├── dns/            # Route53 zones and ACM certificates
│   ├── ecr/            # Elastic Container Registry repositories
│   ├── eks/            # EKS Cluster (v1.30) and Managed Node Groups
│   ├── endpoints/      # VPC Endpoints (S3 Gateway, Interface Endpoints)
│   ├── eventing/       # EventBridge bus, SQS queues, Lambda processors
│   ├── irsa/           # IAM Roles for Service Accounts (OIDC integration)
│   ├── monitoring/     # CloudWatch Alarms, Dashboards, and SNS Topics
│   ├── networking/     # VPC, Subnets (Public/Private), NAT Gateways, Route Tables
│   ├── security/       # Security Groups defining network boundaries
│   └── storage/        # S3 buckets for application documents
└── environments/       # Environment-specific deployments
    ├── dev/            # Development environment configuration
    └── prod/           # Production environment configuration
```

### Deployment Workflow
1. **Bootstrap Backend**: `cd cargotrack-infra/bootstrap && terraform init && terraform apply`
2. **Deploy Environment**: `cd cargotrack-infra/environments/dev && terraform init && terraform apply`

*(For detailed EKS deployment instructions, please refer to the [EKS Deployment Guide](EKS_DEPLOYMENT_GUIDE.md)).*

---

## 🔄 GitOps & CI/CD (ArgoCD)

Deployment to the Amazon EKS cluster is managed via **GitOps** using **ArgoCD**. This ensures our Kubernetes state is always synchronized with our Git repository.

- **App-of-Apps Pattern**: We utilize an overarching root application (`gitops/apps/root-app.yaml`) that automatically cascades and manages all internal microservices and resources.
- **Continuous Delivery**: Any changes merged into the repository's Kubernetes manifests (`k8s/` or `helm/`) are detected by ArgoCD, which automatically syncs and deploys the updates to the EKS cluster without manual intervention.

### Setting up ArgoCD locally
```bash
kubectl apply -f gitops/apps/root-app.yaml
```

---

## 🔌 Core API Endpoints

### AI & Intelligence APIs
| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/copilot/ask` | Chat with the Shipment Intelligence Copilot |
| GET | `/api/briefing/:id` | Get AI route briefing for a shipment |
| POST | `/api/compliance/trigger` | Trigger background AI compliance check |

### Shipment & Document APIs
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/shipments` | List shipments (Auth required) |
| POST | `/api/shipments` | Create a new shipment |
| GET | `/api/tracking/:trackingNumber` | Public shipment tracking |
| POST | `/api/documents/shipment/:id` | Upload shipment document (Triggers Textract) |

---

## 💻 Local Development

To run the platform locally using Docker Compose:

```bash
# 1. Clone the repository
git clone <repo-url> && cd CargoTrack-AI-Intelligent-Shipment-Tracking

# 2. Configure Environment
cp .env.example .env

# 3. Start the application
docker compose up -d --build
```

**Stopping Local Environment:**
```bash
docker compose down          # Stop containers
docker compose down -v       # Stop and remove volumes (data loss!)
```
