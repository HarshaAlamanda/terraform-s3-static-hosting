<div align="center">

# Terraform S3 Static Website Hosting

**Infrastructure as Code for deploying static websites on AWS S3 with Terraform**

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_S3-FF9900?style=for-the-badge&logo=amazons3&logoColor=white)
![HCL](https://img.shields.io/badge/HCL-5C4EE5?style=for-the-badge&logo=hashicorp&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)

</div>

---

## Overview

This project automates the provisioning and deployment of a static website on **AWS S3** using **Terraform (HCL)**. It handles the full lifecycle: creating the S3 bucket, configuring public access and bucket policies, enabling static website hosting, and uploading site assets -- all through a single `terraform apply` command.

A **Jenkinsfile** is included for CI/CD integration, enabling automated infrastructure deployments.

## Architecture

```mermaid
flowchart LR
    subgraph Developer["Developer Workstation"]
        TF["Terraform CLI"]
        HCL["s3.tf (HCL Config)"]
    end

    subgraph CI["CI/CD Pipeline"]
        JK["Jenkinsfile"]
    end

    subgraph AWS["AWS Cloud"]
        S3["S3 Bucket"]
        BP["Bucket Policy\n(Public Read)"]
        SWH["Static Website\nHosting"]
        OBJ["Objects\nindex.html | styles.css"]
    end

    subgraph Users["End Users"]
        BR["Browser"]
    end

    HCL --> TF
    JK --> TF
    TF -->|"terraform apply"| S3
    TF --> BP
    TF --> SWH
    TF --> OBJ
    S3 --> BR
```

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **Terraform** | Infrastructure as Code engine |
| **HCL** | Declarative configuration language |
| **AWS S3** | Static website hosting |
| **Jenkins** | CI/CD pipeline automation |
| **HTML/CSS** | Static website content |

## Project Structure

```
terraform-s3-static-hosting/
```` s3.tf            # Terraform config: S3 bucket, policy, hosting, uploads
```` index.html       # Static website entry point
```` styles.css       # Website styling
```` Jenkinsfile      # CI/CD pipeline definition
```` README.md
```

## Quick Start

### Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) installed
- AWS CLI configured with valid credentials (`aws configure`)
- IAM user with S3 permissions

### Deploy

```bash
# Initialize Terraform
terraform init

# Preview the infrastructure changes
terraform plan

# Deploy the static website
terraform apply

# Access your site at the output URL
```

### Teardown

```bash
terraform destroy
```

## What Terraform Provisions

1. **S3 Bucket** -- Created with a unique name via random ID
2. **Public Access** -- Bucket ACL and policy configured for public read
3. **Static Hosting** -- Website hosting enabled with `index.html` as the entry point
4. **Asset Upload** -- `index.html` and `styles.css` uploaded as S3 objects
5. **Output** -- Website endpoint URL provided after deployment

## CI/CD

The included **Jenkinsfile** automates the Terraform workflow:

```
Pipeline: Init --> Plan --> Apply --> Output URL
```

---

> **Note:** Ensure your AWS credentials are configured before running. The bucket name uses a random suffix to guarantee global uniqueness.
