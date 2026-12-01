# Terraform AWS Infrastructure Project

A Terraform-based project that combines an AWS infrastructure configuration with a browser-based product CRUD application. The repository demonstrates infrastructure-as-code, GitHub Actions automation, and client-side JavaScript storage.

## Project Overview

The repository contains two separate areas:

- A static product management frontend built with HTML, CSS, and JavaScript.
- An AWS infrastructure configuration under `infra/` built with Terraform.

The frontend stores product records in the browser's `localStorage`; it does not send data to AWS or to a backend API.

```mermaid
flowchart TD
    User[Browser user] --> Frontend[HTML/CSS/JavaScript frontend]
    Frontend --> LocalStorage[(Browser localStorage)]

    GitHub[GitHub repository] --> InfraWorkflow[infra.yml workflow]
    GitHub --> DockerWorkflow[build-push.yml workflow]

    InfraWorkflow --> Terraform[Terraform]
    Terraform --> AWS[AWS account]
    AWS --> EC2[EC2 instance]
    AWS --> SG[Security group]
    AWS -. Intended .-> VPC[VPC and networking]

    DockerWorkflow -. Build attempt .-> Docker[Docker image]
    Docker -. No deployment configured .-> EC2
```

## Repository Structure

```text
.
├── .github/workflows/
│   ├── build-push.yml
│   └── infra.yml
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

## Frontend

`index.html` and `crud.html` provide the product management interface. Both pages load `style.css` and `main.js`.

The interface supports:

- Creating one or multiple products
- Calculating a total from price, taxes, advertising, and discount
- Reading products from `localStorage`
- Updating a product
- Deleting one product
- Deleting all products
- Searching by title or category

### Product Data Model

Each product is stored as a JavaScript object:

```javascript
{
  title: "",
  price: "",
  taxes: "",
  ads: "",
  discount: "",
  total: "",
  count: "",
  category: ""
}
```

The complete array is serialized to the `product` key in `localStorage`:

```javascript
localStorage.setItem("product", JSON.stringify(prodata));
```

The data is therefore browser-specific and origin-specific. It is not synchronized between users or devices and has no database or server-side API.

### CRUD Flow

```mermaid
sequenceDiagram
    participant User
    participant Page as HTML page
    participant JS as main.js
    participant Storage as localStorage

    User->>Page: Open index.html or crud.html
    Page->>JS: Load main.js
    JS->>Storage: Read product array
    Storage-->>JS: Existing JSON data
    JS-->>Page: Render product table

    User->>Page: Create product
    Page->>JS: Submit form
    JS->>Storage: Save updated array
    JS-->>Page: Refresh table

    User->>Page: Update product
    Page->>JS: Submit changed values
    JS->>Storage: Save updated array
    JS-->>Page: Refresh table

    User->>Page: Delete product
    Page->>JS: Delete selected index
    JS->>Storage: Remove and save array
    JS-->>Page: Refresh table
```

### Known Frontend Issue

The update implementation uses:

```javascript
mood == "create"
```

This is a comparison instead of an assignment. The result is that the update mode may not reset correctly after updating a product. The intended assignment is:

```javascript
mood = "create";
```

Other update behavior should also be validated, especially index handling after filtering or deleting records.

## Terraform Infrastructure

The Terraform configuration is located in `infra/` and uses AWS as its provider.

Run Terraform commands from:

```bash
cd infra
```

### Terraform Files

| File | Purpose |
|---|---|
| `providers.tf` | Configures the AWS provider and S3 backend |
| `variables.tf` | Declares AWS region, VPC CIDR, and VPC name variables |
| `terraform.tfvars` | Supplies variable values for the current configuration |
| `data.tf` | Finds the latest Ubuntu 22.04 AMI |
| `main.tf` | Declares networking and EC2 resources |
| `outputs.tf` | Exposes VPC, subnet, gateway, and EC2 values |
| `init-script.sh` | Intended EC2 initialization script, currently empty |

### AWS Resources

The configuration attempts to create:

- An internet gateway
- A public subnet
- A route table and route table association
- A security group
- An EC2 instance
- S3-backed Terraform state

The resources are intended to work as follows:

```mermaid
flowchart TD
    Provider[AWS provider] --> VPC[VPC aws_vpc.main]
    VPC --> IGW[Internet gateway]
    VPC --> Subnet[Public subnet]
    VPC --> RT[Public route table]
    IGW --> RT
    RT --> SubnetAssociation[Route table association]
    SubnetAssociation --> Subnet
    Subnet --> EC2[EC2 web server]
    VPC --> SG[Security group]
    SG --> EC2
```

### Provider and Region

`infra/providers.tf` uses `var.aws_region` for the AWS provider and configures an S3 backend in `eu-west-1`.

`infra/terraform.tfvars` sets:

```hcl
aws_region = "eu-west-1"
vpc_cidr   = "10.0.0.0/16"
vpc_name   = "production-vpc"
```

The infrastructure workflow instead configures AWS in `us-west-1`. This region mismatch must be resolved.

### AMI Lookup

`data.tf` searches for the latest Ubuntu Jammy 22.04 AMI published by Canonical owner ID `099720109477`.

The lookup is valid in structure, but the EC2 resource currently uses an incorrect reference:

```hcl
data.aws_ami.ubuntu.id
```

The repository currently writes:

```hcl
dat.aws_ami.ubuntu.id
```

That typo must be corrected to `data.aws_ami.ubuntu.id`.

### EC2 User Data

The EC2 resource currently contains:

```hcl
user_id = file("init-script.sh")
```

The EC2 resource attribute should be `user_data`, and the referenced script is currently empty.

### Current Terraform Problems

The repository is not currently provisionable without corrections.

- `aws_vpc.main` is referenced by the internet gateway, subnet, route table, security group, and outputs, but no VPC resource is declared in the repository.
- `main.tf` uses `dat.aws_ami.ubuntu.id` instead of `data.aws_ami.ubuntu.id`.
- The EC2 resource uses `user_id` instead of `user_data`.
- `init-script.sh` is empty.
- The security group defines HTTPS-like traffic on port 443 but is missing `cidr_blocks`; the ingress rule syntax is incomplete.
- The SSH ingress rule uses `"tc"` instead of `"tcp"` and is missing `cidr_blocks`.
- The security group has no `egress` rules.
- `var.vpc_cidr` is declared but not used to create the VPC.
- The provider backend points to an existing or externally created S3 bucket and may require permissions and an existing bucket.
- No DynamoDB state locking configuration is included.
- The Terraform state setup is not fully safe for team automation without verifying bucket ownership and backend permissions.
- The EC2 instance does not configure a key pair for SSH access.
- No route, instance, or application deployment validation is included.

### Existing Remote State Configuration

An S3 backend is declared:

```hcl
terraform {
  backend "s3" {
    bucket = "digilians-tfstate"
    key    = "terraform.tfstate"
    region = "eu-west-1"
  }
}
```

This is a backend declaration, but it is not a complete or locally reproducible setup. The bucket must exist, the AWS account must have access, and state locking or account-level safeguards must be added for safe team use.

## GitHub Actions

### Infrastructure Workflow

`.github/workflows/infra.yml` is a manual workflow with the choices:

- `plan`
- `apply`
- `destroy`
- Environment: `dev` or `prod`

It:

1. Checks out the repository.
2. Configures AWS credentials.
3. Installs Terraform.
4. Runs `terraform init`.
5. Runs `terraform validate`.
6. Executes the selected Terraform action.

The workflow runs Terraform in `./infra` and requires:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

It currently configures `us-west-1`, while `terraform.tfvars` and the S3 backend use `eu-west-1`. Regions must be aligned.

A production workflow should use GitHub environments and approval rules and should prefer OIDC short-lived credentials over static AWS access keys.

### Docker Build Workflow

`.github/workflows/build-push.yml` is a manually triggered workflow that intends to:

1. Check out the repository.
2. Set up Docker Buildx.
3. Log in to Docker Hub.
4. Build and push an image.

It has critical configuration errors:

- `docker/login-action` expects Docker Hub credentials, but the workflow passes AWS credential fields.
- AWS credential fields are not valid Docker login action inputs.
- The workflow uses placeholder image tags.
- No Dockerfile is present in the repository.
- No Docker registry username or password secrets are configured.
- The workflow has no EC2 deployment step.
- No application container is started on the EC2 instance.
- The region `us-east-1` does not match the Terraform region.

Because there is no Dockerfile and no valid registry login configuration, the build-and-push workflow cannot succeed as written.

## Variables and Secrets

### Terraform Variables

| Variable | Purpose |
|---|---|
| `aws_region` | AWS region used by the provider |
| `vpc_cidr` | Intended VPC address range |
| `vpc_name` | Name prefix for AWS resources |

### Required GitHub Secrets

For the infrastructure workflow:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

For a Docker workflow, the registry credentials would be different, for example:

```text
DOCKERHUB_USERNAME
DOCKERHUB_TOKEN
```

Static AWS keys should be replaced by OIDC or a scoped IAM role where possible. Secrets must never be committed to source control.

### terraform.tfvars

`infra/terraform.tfvars` is currently visible in this repository snapshot. The `.gitignore` also contains `*.tfvars`, so future variable files are generally ignored and may not be uploaded.

Do not commit credentials or private infrastructure values. Use `terraform.tfvars.example` for non-sensitive examples and pass secrets through environment variables or GitHub Secrets.

## Local Frontend Setup

No build process is required.

Start a local static server:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080/index.html
http://localhost:8080/crud.html
```

## Terraform Setup

Install Terraform and the AWS CLI, then configure AWS credentials locally.

```bash
aws configure
cd infra
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Do not apply the current configuration until `aws_vpc.main`, resource references, security group rules, EC2 attributes, and scripts are corrected.

Destroy resources with:

```bash
terraform destroy
```

## GitHub Actions Setup

1. Add AWS credentials or configure OIDC.
2. Align the AWS region in Terraform and workflows.
3. Verify that the S3 backend bucket exists and is accessible.
4. Fix and validate the Terraform resources.
5. Run the `Iac Workflow (Terraform)` manually and select `plan`, `apply`, or `destroy`.

Before enabling Docker automation:

1. Add a Dockerfile.
2. Replace AWS fields in the Docker login step with Docker registry credentials.
3. Replace placeholder image names.
4. Add an EC2 deployment method if container deployment is required.

## Troubleshooting

### Terraform Cannot Find `aws_vpc.main`

Add a complete VPC resource, for example:

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  tags = {
    Name = var.vpc_name
  }
}
```

### Unknown or Invalid AMI Reference

Change:

```hcl
dat.aws_ami.ubuntu.id
```

to:

```hcl
data.aws_ami.ubuntu.id
```

### Invalid EC2 Attribute

Change:

```hcl
user_id = file("init-script.sh")
```

to:

```hcl
user_data = file("init-script.sh")
```

Use a script that configures the instance as intended.

### Invalid Security Group Protocol

Replace `"tc"` with `"tcp"` and specify the expected source CIDR blocks.

Example:

```hcl
egress {
  from_port   = 0
  to_port     = 0
  protocol    = "-1"
  cidr_blocks = ["0.0.0.0/0"]
}
```

### Docker Login Fails

Do not pass AWS access keys to `docker/login-action`. Configure Docker Hub username and token inputs or configure the intended container registry explicitly.

### AWS Region Disagreement

Use one consistent region in:

- `infra/providers.tf` backend configuration
- `infra/terraform.tfvars`
- `.github/workflows/infra.yml`
- `.github/workflows/build-push.yml`
- The AWS CLI environment

### Product Update Does Not Reset

Change `mood == "create"` to `mood = "create"` and re-test create, update, and delete operations.

### Product Data Is Missing

`localStorage` is browser-specific. Clearing browser storage or opening a private window will remove or isolate saved records.

## Security Notes

- Never commit AWS access keys or Docker registry tokens.
- Never commit private SSH keys or `.pem` files.
- Restrict SSH ingress to a trusted IP address rather than `0.0.0.0/0`.
- Use HTTPS/TLS for public application traffic.
- Use least-privilege AWS IAM policies.
- Prefer GitHub OIDC for AWS authentication.
- Protect apply and destroy workflows with environment approvals.
- Keep Terraform state private and encrypted.

## Improvements and TODO

- [ ] Add the missing `aws_vpc.main` resource.
- [ ] Correct all Terraform resource references and attribute names.
- [ ] Use `var.vpc_cidr` for VPC and subnet configuration.
- [ ] Add explicit security group ingress and egress rules.
- [ ] Add SSH key configuration and a trusted SSH source.
- [ ] Complete `init-script.sh` or remove unused EC2 user data.
- [ ] Align AWS regions across provider, backend, and workflows.
- [ ] Add DynamoDB state locking or another supported locking mechanism.
- [ ] Replace static AWS keys with GitHub OIDC.
- [ ] Add a Dockerfile.
- [ ] Replace placeholder Docker image names.
- [ ] Add valid Docker registry secrets.
- [ ] Implement EC2 image deployment if Docker is required.
- [ ] Fix the frontend update mode assignment.
- [ ] Add frontend input validation and safer table rendering.
- [ ] Replace `localStorage` with a backend API if shared persistence is required.
- [ ] Add EC2 public IP output and deployment instructions.
- [ ] Add workflow checks for Terraform formatting and validation.
- [ ] Require approval before Terraform apply or destroy in production.
- [ ] Add tests for product CRUD operations.
- [ ] Add a non-sensitive `terraform.tfvars.example` file.
