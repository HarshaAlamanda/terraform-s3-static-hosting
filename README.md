# Terraform S3 Static Website Hosting

Infrastructure-as-code that provisions an AWS S3 static-website bucket with Terraform, with a Jenkins pipeline that applies the config and uploads the site files.

## Overview

`s3.tf` provisions the hosting infrastructure on AWS (region `eu-north-1`): an S3 bucket with a randomized name, public-access settings, a public-read bucket policy, and static-website configuration. The site files are not uploaded by Terraform — the included `Jenkinsfile` handles that with `aws s3 sync` after `terraform apply`.

## Architecture

```mermaid
flowchart LR
    HCL["s3.tf (HCL)"] --> TF["Terraform CLI"]
    TF -->|terraform apply| S3["S3 bucket"]
    TF --> POL["Public-read bucket policy"]
    TF --> WEB["Static website hosting"]
    JK["Jenkinsfile"] --> TF
    JK -->|aws s3 sync| S3
    S3 --> BR["Browser"]
```

## What Terraform provisions

From `s3.tf`:

1. **S3 bucket** — named `raj-<random_id>` using an 8-byte `random_id` for a unique name.
2. **Public access block** — all four public-access restrictions disabled, so bucket policies and ACLs can grant public access.
3. **Bucket policy** — allows public `s3:GetObject` on all objects (public read), applied after the public-access block.
4. **Website configuration** — static-website hosting with `index.html` as the index document.
5. **Output** — the bucket's `website_endpoint`.

Terraform does not upload `index.html` or `styles.css`; the Jenkins pipeline does.

## Tech stack

Terraform (AWS + random providers), HCL, AWS S3, Jenkins, HTML/CSS.

## Project structure

```
s3.tf          Terraform config: bucket, public access, policy, website hosting
index.html     Static site entry point
styles.css     Site styling
Jenkinsfile    CI/CD pipeline (terraform apply + s3 sync)
README.md
```

## Quick start

### Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install)
- AWS CLI configured with credentials (`aws configure`)
- An IAM identity with permission to manage S3 buckets and policies

### Deploy

```bash
terraform init
terraform plan
terraform apply
```

The `name` output holds the website endpoint. Upload the site files with `aws s3 sync . s3://<bucket> --exclude "*.tf" --exclude "Jenkinsfile" --exclude "*.md"`, or run the Jenkins pipeline.

### Teardown

```bash
terraform destroy
```

## CI/CD

The `Jenkinsfile` defines a pipeline that checks out the repo, runs `terraform init / validate / apply -auto-approve`, then syncs the site files to the bucket and prints the endpoint.

Before running it, update these in `Jenkinsfile` to match your setup:

- the `git` checkout URL (currently points to a different repo),
- the `withAWS` credential IDs (`'my key'`, `'aws-cred-rajesh'`),
- the regions, if you are not deploying to `eu-north-1`.

## Notes

- The bucket is intentionally public-read for static hosting. Do not store anything private in it.
- The bucket name uses a random suffix for global uniqueness, so each `apply` in a fresh state creates a new bucket.
