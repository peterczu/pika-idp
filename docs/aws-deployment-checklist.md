# Pika IDP — AWS Deployment Checklist

## 1. Purpose

This document provides the deployment procedure for the Pika Internal Developer Platform (IDP) on AWS.

It covers account preparation, security, Terraform state management, infrastructure provisioning, application deployment, verification and cost control.

The goal is to make deployments repeatable, secure and easy to troubleshoot.

**Important:** No AWS resources should be created until the AWS account is fully activated and deployment is explicitly approved.

---

## 2. Architecture Overview

Pika uses two separate GitHub repositories:

| Repository | Responsibility |
|---|---|
| `pika-idp` | Terraform infrastructure modules and environment configurations |
| `pika-app` | Application source code, Dockerfile and GitHub Actions workflows |

The deployment architecture:

Cloudflare DNS → Application Load Balancer → ECS Fargate → Amazon ECR

Supporting services:

- Amazon VPC and private subnets
- AWS IAM and GitHub OIDC
- Amazon S3 for Terraform state
- Amazon ECR for container images
- Amazon CloudWatch for logs
- VPC endpoints for private AWS service connectivity

### Environment separation

| Environment | Infrastructure root | Application root | Git branch |
|---|---|---|---|
| Development | `environments/dev` | `environments/dev-app` | `main` |
| Staging | `environments/staging` | `environments/staging-app` | `staging` |
| Production | `environments/prod` | `environments/prod-app` | `prod` |

Each environment has independent Terraform state.

---

## 3. AWS Account Readiness

- [ ] AWS account activation confirmed.
- [ ] Account verification completed.
- [ ] AWS Console access confirmed.
- [ ] AWS account ID recorded.
- [ ] Default deployment region confirmed as `eu-north-1`.
- [ ] Root account secured with MFA.
- [ ] Administrative access configured securely.
- [ ] Billing dashboard accessible.
- [ ] AWS Budget created.
- [ ] Billing alerts configured.

**Cost control requirements**

- Avoid NAT Gateway by default.
- Prefer S3 Gateway VPC Endpoint for S3 access.
- Understand the hourly and data-processing costs of interface VPC endpoints.
- Monitor ALB, ECS, ECR and CloudWatch charges.
- Do not deploy staging or production until explicitly required.

---

## 4. GitHub OIDC Configuration

GitHub Actions will authenticate to AWS through OpenID Connect rather than storing long-lived AWS access keys.

### Create the OIDC identity provider

In AWS Console:

1. Open IAM.
2. Select Identity providers.
3. Select Add provider.
4. Choose OpenID Connect.
5. Provider URL:

   `https://token.actions.githubusercontent.com`

6. Audience:

   `sts.amazonaws.com`

7. Create the identity provider.

The OIDC provider is shared by the three Pika deployment environments.

### Verify the provider

- [ ] GitHub OIDC provider exists in AWS IAM.
- [ ] Provider ARN uses the new AWS account ID.
- [ ] Audience is `sts.amazonaws.com`.

---

## 5. IAM Deployment Roles

Create separate deployment roles for development, staging and production.

| Role | Purpose |
|---|---|
| Pika Dev App Deployment Role | Development application deployment |
| Pika Staging App Deployment Role | Staging application deployment |
| Pika Prod App Deployment Role | Production application deployment |

Use the prepared trust policy JSON files in the local `reference` folder.

### Trust policy files

- `pika-dev-app-trust-policy.json`
- `pika-staging-app-trust-policy.json`
- `pika-prod-app-trust-policy.json`

Before creating the roles:

- [ ] Replace the old AWS account ID.
- [ ] Confirm the GitHub OIDC provider ARN.
- [ ] Confirm repository identity and immutable subject.
- [ ] Confirm branch or GitHub Environment restrictions.
- [ ] Validate each JSON policy.

### GitHub deployment restrictions

| Environment | OIDC subject restriction |
|---|---|
| Dev | `main` branch |
| Staging | GitHub Environment `staging` |
| Production | GitHub Environment `prod` |

Configure appropriate branch restrictions and approval protection on the staging and prod GitHub Environments.

### Permissions policies

- [ ] Attach least-privilege permissions to each deployment role.
- [ ] Scope ECR permissions to the appropriate repository.
- [ ] Scope S3 access to the required Terraform state keys.
- [ ] Scope ECS permissions to the relevant cluster and service.
- [ ] Restrict `iam:PassRole` to the ECS task execution role.
- [ ] Avoid `AdministratorAccess`.

---

## 6. Terraform State Storage

Create one S3 bucket for Terraform state storage.

Required configuration:

- [ ] Unique bucket name.
- [ ] Region `eu-north-1`.
- [ ] Block all public access.
- [ ] Enable bucket versioning.
- [ ] Enable server-side encryption.
- [ ] Enable S3 bucket ownership controls.
- [ ] Use native S3 state locking with `use_lockfile = true`.

### Terraform state keys

| Environment | State key |
|---|---|
| Dev infrastructure | `pika/dev/terraform.tfstate` |
| Staging infrastructure | `pika/staging/terraform.tfstate` |
| Prod infrastructure | `pika/prod/terraform.tfstate` |
| Dev application | `pika/dev-app/terraform.tfstate` |
| Staging application | `pika/staging-app/terraform.tfstate` |
| Prod application | `pika/prod-app/terraform.tfstate` |

The deployment role must have only the S3 permissions required for its environment.

---

## 7. GitHub Repository Secrets

Configure these secrets in the `pika-app` repository.

Navigate to:

Settings → Secrets and variables → Actions → Repository secrets.

| Secret | Value |
|---|---|
| `AWS_PIKA_APP_ROLE_ARN` | Development IAM deployment role ARN |
| `TF_STATE_BUCKET` | Terraform state S3 bucket name |

Do not use placeholder values.

Staging and production should use their respective deployment roles and environment-specific configuration when their workflows are prepared.

---

## 8. Infrastructure Deployment

Deploy infrastructure before deploying the application.

### Development infrastructure

Terraform root:

`environments/dev`

Deployment sequence:

1. Configure AWS authentication.
2. Initialize Terraform with the S3 backend.
3. Validate Terraform configuration.
4. Review Terraform plan.
5. Obtain approval.
6. Apply the approved plan.
7. Verify created resources.

Expected infrastructure:

- VPC
- Public and private subnets
- Internet Gateway
- Route tables
- Security groups
- Application Load Balancer
- ECR repository
- ECS cluster
- IAM execution role
- CloudWatch log group
- VPC endpoints

Do not proceed if the Terraform plan includes unexpected resources or expensive networking components.

---

## 9. Application Deployment

The application is maintained separately in `pika-app`.

Deployment sequence:

1. Checkout Pika App.
2. Checkout Pika IDP.
3. Authenticate to AWS using GitHub OIDC.
4. Authenticate Docker to ECR.
5. Initialize Terraform application state.
6. Validate Terraform configuration.
7. Generate Terraform deployment plan.
8. Build Docker image.
9. Push image to ECR using the Git commit SHA.
10. Apply the saved Terraform plan.
11. Verify ECS service health.

The application deployment root for development is:

`environments/dev-app`

The workflow currently uses manual execution through `workflow_dispatch`.

**Do not run the workflow until the AWS account, infrastructure, IAM roles, state bucket and GitHub secrets are ready.**

---

## 10. Deployment Verification

After deployment, verify:

- [ ] ECS cluster is active.
- [ ] ECS service is stable.
- [ ] Desired task count matches running task count.
- [ ] ECS tasks are healthy.
- [ ] Application Load Balancer target group reports healthy targets.
- [ ] CloudWatch logs are available.
- [ ] Application responds through the ALB DNS name.
- [ ] Container image exists in ECR.
- [ ] Terraform state is stored in S3.

Do not consider deployment successful until the application is reachable and the ECS service is stable.

---

## 11. Cost and Security Controls

### Cost controls

- [ ] No NAT Gateway unless explicitly justified.
- [ ] Monitor VPC endpoint charges.
- [ ] Monitor ALB hourly charges.
- [ ] Monitor ECS Fargate running time.
- [ ] Monitor CloudWatch log ingestion and retention.
- [ ] Configure ECR lifecycle policies.
- [ ] Review AWS Budgets regularly.

### Security controls

- [ ] No long-lived AWS access keys in GitHub.
- [ ] GitHub OIDC used for authentication.
- [ ] IAM roles follow least privilege.
- [ ] ECS tasks have no public IP.
- [ ] ECS security group accepts application traffic only from ALB.
- [ ] Terraform state bucket is private.
- [ ] GitHub secrets contain no unnecessary credentials.
- [ ] Production deployments require appropriate approval.

---

## 12. Rollback and Cleanup

Before changing or destroying infrastructure:

1. Inspect the current Terraform state.
2. Review the proposed changes.
3. Identify dependent resources.
4. Confirm the impact.
5. Obtain explicit approval.

Never run `terraform destroy` against a shared or production environment without a reviewed cleanup plan.

Retain important Terraform state and deployment records.

---

## 13. Final Deployment Approval

Before the first AWS deployment:

- [ ] AWS account fully activated.
- [ ] Billing controls configured.
- [ ] OIDC provider created.
- [ ] IAM roles and trust policies verified.
- [ ] Deployment permissions verified.
- [ ] S3 state bucket configured.
- [ ] GitHub secrets configured.
- [ ] Infrastructure Terraform plan reviewed.
- [ ] Deployment cost understood.
- [ ] Explicit deployment approval received.

**Deployment status:** Pending AWS account activation.

**Current restriction:** Local preparation only. No live AWS resources are to be created until activation and explicit approval.
