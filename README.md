# Automated AWS CI/CD Pipeline: Lambda & CloudFormation PR Environments
[![Deploy AWS Lambda](https://github.com/parkerdm9-dot/Lambda-Ci-CD-Workflow/actions/workflows/lambda-delpoy.yml/badge.svg)](https://github.com/parkerdm9-dot/Lambda-Ci-CD-Workflow/actions/workflows/lambda-delpoy.yml)

[![Validate CloudFormation on PR](https://github.com/parkerdm9-dot/Lambda-Ci-CD-Workflow/actions/workflows/cfn-validatepr.yml/badge.svg?branch=updatecloud)](https://github.com/parkerdm9-dot/Lambda-Ci-CD-Workflow/actions/workflows/cfn-validatepr.yml)

An end-to-end Infrastructure as Code (IaC) and serverless deployment pipeline built with **GitHub Actions** and **AWS**. This repository automates Python AWS Lambda code updates on merges to `main` and spins up isolated, ephemeral AWS CloudFormation test environments for every Pull Request—complete with automated PR feedback and stack teardown upon merge or close.

---

## Architecture & Workflow Overview

This project implements three automated GitHub Actions workflows to separate application delivery from infrastructure validation:

### 1. Ephemeral Pull Request Validation (`validate-cfn-pr.yml`)

* **Trigger:** Automatically runs when a Pull Request modifies files inside `cloudformation/` or `.github/workflows/`.
* **Template Linting:** Executes `aws cloudformation validate-template` to catch YAML syntax errors or invalid resource properties before provisioning infrastructure.
* **Isolated Stack Deployment:** Uses `aws cloudformation deploy` to provision a dynamic, PR-scoped test stack (`pr-test-stack-<PR_NUMBER>`) in `us-east-2` with an `Environment=test` parameter override.
* **Automated PR Feedback:** Uses `actions/github-script` to post a comment directly on the Pull Request confirming deployment and providing the exact stack name for verification.

### 2. Automated PR Environment Cleanup (`cleanup-cfn-pr.yml`)

* **Trigger:** Fires automatically when a Pull Request is merged or closed (`types: [closed]`).
* **Zero-Waste Teardown:** Executes `aws cloudformation delete-stack` and pauses with `aws cloudformation wait stack-delete-complete` to ensure all temporary AWS resources are cleanly destroyed before posting a cleanup confirmation comment to the PR.

### 3. Continuous Deployment for AWS Lambda (`deploy-lambda.yml`)

* **Trigger:** Runs on pushes to `main` affecting the `lambda/` directory.
* **Build & Package:** Installs Python dependencies from `requirements.txt` into a clean deployment artifact (`lambda.zip`).
* **Deployment:** Pushes the updated package directly to the target AWS Lambda function (`CI-CD`) in `us-east-2` via the AWS CLI.

---

## Repository Structure

```text
├── .github/
│   └── workflows/
│       ├── validate-cfn-pr.yml    # Validates & deploys ephemeral PR CloudFormation stacks
│       ├── cleanup-cfn-pr.yml     # Tears down PR test stacks when PRs close or merge
│       └── deploy-lambda.yml      # Packages and deploys Python Lambda updates on push to main
├── cloudformation/
│   └── s3-bucket.yml              # Parameterized S3 bucket template with dynamic stack naming
└── lambda/
    ├── lambda_function.py         # Python Lambda handler
    └── requirements.txt           # Function dependencies


