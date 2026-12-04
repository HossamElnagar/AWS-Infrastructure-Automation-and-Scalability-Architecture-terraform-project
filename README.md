# AWS Infrastructure Automation & Scalability Architecture

A Terraform and GitHub Actions showcase that provisions AWS infrastructure, manages remote Terraform state in Amazon S3, and demonstrates infrastructure lifecycle automation for `plan`, `apply`, and `destroy` operations.

The repository also includes a static product-management frontend built with HTML, CSS, and JavaScript. Frontend data is stored locally in the browser with `localStorage`.

## Core DevOps Concepts

- **AWS VPC and EC2 provisioning** with Terraform
- **S3 remote state backend** for centralized Terraform state
- **Infrastructure-as-Code** for repeatable, reviewable AWS resources
- **GitHub Actions CI/CD** for manual infrastructure lifecycle automation
- **Plan, apply, and destroy workflows** for controlled environment operations
- **Static frontend deployment-ready structure** with a lightweight browser application

## Project Overview

```mermaid
flowchart TD
    Developer[Developer] --> GitHub[GitHub Repository]
    GitHub --> InfraPipeline[GitHub Actions: Infrastructure Workflow]
    InfraPipeline --> Terraform[Terraform]
    Terraform --> State[(S3 Remote State)]
    Terraform --> AWS[AWS Account]

    AWS --> VPC[Amazon VPC]
    VPC --> IGW[Internet Gateway]
    VPC --> Subnet[Public Subnet]
    VPC --> RT[Route Table]
    IGW --> RT
    RT --> Subnet
    VPC --> SG[Security Group]
    Subnet --> EC2[Amazon EC2 Instance]
    SG --> EC2

    GitHub --> ContainerPipeline[GitHub Actions: Container Workflow]
    ContainerPipeline --> Registry[Container Registry]
```

### Frontend Architecture

```mermaid
flowchart LR
    User[Browser User] --> Pages[index.html / crud.html]
    Pages --> CSS[style.css]
    Pages --> JS[main.js]
    JS --> Storage[(Browser localStorage)]
```

The frontend supports creating, reading, updating, deleting, and searching product records. It does not require a backend API or database because records persist only in the current browser origin.

## AWS Infrastructure Architecture

The Terraform configuration under `infra/` defines the AWS networking and compute stack:

- Amazon VPC and CIDR configuration
- Internet gateway
- Public subnet
- Public route table and route-table association
- Security group
- Amazon EC2 instance
- Ubuntu 22.04 AMI lookup
- Terraform outputs for infrastructure values
- Amazon S3 remote state storage

```mermaid
flowchart TD
    Provider[AWS Provider] --> VPC[aws_vpc.main]
    VPC --> IGW[Internet Gateway]
    VPC --> Subnet[Public Subnet]
    VPC --> RouteTable[Public Route Table]
    IGW --> RouteTable
    RouteTable --> Subnet
    VPC --> SecurityGroup[Security Group]
    Subnet --> EC2[EC2 Instance]
    SecurityGroup --> EC2
    AMI[Ubuntu 22.04 AMI Lookup] --> EC2
```

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       ├── build-push.yml
│       └── infra.yml
├── infra/
│   ├── data.tf
│   ├── init-script.sh
│   ├── main.tf
│   ├── outputs.tf
│   ├── providers.tf
│   ├── terraform.tfvars
│   └── variables.tf
├── index.html
├── crud.html
├── main.js
├── style.css
├── count for-each
└── README.md
```

## Terraform File Structure

| File | Purpose |
|---|---|
| `providers.tf` | Configures the AWS provider and S3 remote state backend |
| `variables.tf` | Declares the AWS region and VPC input variables |
| `terraform.tfvars` | Supplies environment-specific variable values |
| `data.tf` | Finds the latest supported Ubuntu 22.04 AMI |
| `main.tf` | Defines the VPC, networking, security, and EC2 resources |
| `outputs.tf` | Exposes provisioned infrastructure values |
| `init-script.sh` | EC2 initialization script location |

## GitHub Actions Workflows

### Infrastructure Workflow

`.github/workflows/infra.yml` provides a manually triggered Terraform pipeline named **Iac Workflow (Terraform)**.

It supports:

- `plan` — preview infrastructure changes
- `apply` — create or update AWS resources
- `destroy` — remove managed infrastructure
- `dev` or `prod` environment selection

The workflow:

1. Checks out the repository.
2. Configures AWS credentials.
3. Installs Terraform.
4. Initializes Terraform in `./infra`.
5. Validates the configuration.
6. Runs the selected lifecycle action.

```mermaid
sequenceDiagram
    participant User
    participant GitHub as GitHub Actions
    participant AWS as AWS
    participant S3 as S3 State Bucket

    User->>GitHub: Select plan, apply, or destroy
    GitHub->>AWS: Configure credentials
    GitHub->>S3: Initialize remote state
    GitHub->>GitHub: Run terraform init and validate

    alt plan
        GitHub->>AWS: Generate change plan
    else apply
        GitHub->>AWS: Provision or update resources
    else destroy
        GitHub->>AWS: Remove managed resources
    end
```

### Container Build Workflow

`.github/workflows/build-push.yml` demonstrates a manually triggered Docker build-and-push pipeline using Docker Buildx. It checks out the repository, prepares Docker Buildx, logs in to a container registry, and builds and publishes an image with the commit SHA tag.

Configure valid registry credentials and the appropriate image destination as GitHub secrets before running this workflow.

## Required GitHub Secrets

Infrastructure workflow:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

For container automation, configure the credentials required by your selected container registry, such as Docker Hub username and token secrets.

GitHub OIDC is recommended for AWS authentication in production because it avoids long-lived access keys.

## Local Frontend Setup

No build step is required for the static frontend.

```bash
python3 -m http.server 8080
```

Open:

- `http://localhost:8080/index.html`
- `http://localhost:8080/crud.html`

## Terraform Setup

Prerequisites:

- Terraform installed
- AWS CLI installed
- An AWS account with permission to create the configured resources
- An existing S3 bucket for remote Terraform state

Configure local AWS credentials:

```bash
aws configure
```

Initialize and validate the infrastructure:

```bash
cd infra
terraform init
terraform fmt
terraform validate
terraform plan
```

Create the infrastructure:

```bash
terraform apply
```

Remove the infrastructure:

```bash
terraform destroy
```

## Running the GitHub Actions Infrastructure Pipeline

1. Add the required AWS credentials as GitHub Actions secrets.
2. Verify that the S3 backend bucket exists and is accessible.
3. Align the AWS region across Terraform and workflow configuration.
4. Open the **Actions** tab.
5. Select **Iac Workflow (Terraform)**.
6. Choose `plan`, `apply`, or `destroy` and the target environment.
7. Run the workflow.

For production environments, use a GitHub environment with required reviewers and protected deployment rules.

## Variables

| Variable | Purpose |
|---|---|
| `aws_region` | AWS region used by the provider |
| `vpc_cidr` | CIDR range for the VPC |
| `vpc_name` | Name used for VPC resources |

## Security Best Practices

- Use GitHub OIDC or short-lived credentials instead of storing long-term AWS access keys.
- Apply least-privilege IAM permissions to Terraform and CI/CD roles.
- Keep the S3 state bucket private, encrypted, and protected from public access.
- Enable bucket versioning and logging for state recovery and auditability.
- Restrict SSH access to trusted IP ranges and require key-based authentication.
- Store registry tokens and other secrets only in GitHub Actions secrets or an approved secrets manager.
- Protect `apply` and `destroy` operations with environment approvals for production.
- Never commit private keys, access keys, passwords, or Terraform secret variable files.

## Contributors

- Hossam Hassan — [@HossamElnagar](https://github.com/HossamElnagar)
