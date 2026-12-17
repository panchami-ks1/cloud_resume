# Cloud Resume

A static personal resume webpage with a serverless visitor counter and automated deployment to **Amazon S3** via **GitHub Actions**, inspired by the [AWS Cloud Resume Challenge](https://cloudresumechallenge.dev/).

---

## Overview

This repository contains the **frontend assets** and **CI/CD deployment workflow** for a cloud-hosted resume website:

- **Static Frontend (`website/`):** Responsive two-column resume built with HTML5, W3.CSS, and Font Awesome stylesheets.
- **Serverless Visitor Counter (`website/index.js`):** Fetches live view counts from an externally provisioned **AWS Lambda Function URL** (hosted in `eu-north-1`).
- **Automated S3 Deployment (`.github/workflows/cicd.yml`):** Automatically syncs the `website/` directory to an Amazon S3 bucket on every push to `main`.

> **Scope Note:** The backend AWS infrastructure (Lambda function code, DynamoDB table, S3 bucket policy, CloudFront distribution, and DNS) was provisioned directly in AWS and is not stored as IaC in this repository yet.

---

## Architecture

```mermaid
flowchart LR
    Dev["Push to main"] --> GHA["GitHub Actions (cicd.yml)"]
    GHA -->|"s3-sync-action (website/)"| S3["Amazon S3 Static Hosting"]
    Visitor["Browser"] --> S3
    Visitor -->|"GET fetch()"| Lambda["AWS Lambda Function URL (eu-north-1)"]
    Lambda --> DDB[("DynamoDB Counter (external AWS)")]
```

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, W3.CSS (`4.15`), Font Awesome (`4.7.0` CSS), Vanilla JavaScript (`fetch`) |
| **Serverless Backend (External)** | AWS Lambda Function URL (`eu-north-1`) |
| **Hosting & CI/CD** | Amazon S3, GitHub Actions (`jakejarvis/s3-sync-action`) |

---

## Project Structure

```text
cloud_resume/
├── .github/
│   └── workflows/
│       └── cicd.yml                 # Syncs website/ to S3 on push to main
├── website/
│   ├── index.html                   # Static resume markup
│   ├── index.js                     # Visitor counter fetch script
│   └── Cloud_resume_files/          # Bundled stylesheets (w3.css, font-awesome, Roboto fonts CSS)
└── README.md
```

---

## Running Locally

No build step is required. Serve the `website/` directory using any local static HTTP server:

```bash
git clone https://github.com/panchami-ks1/cloud_resume.git
cd cloud_resume
python3 -m http.server 8000 --directory website
```

Then open `http://localhost:8000` in your browser.

---

## Deployment (GitHub Actions -> Amazon S3)

Pushing to `main` triggers `.github/workflows/cicd.yml`, which syncs `website/` to S3. Configure the following **GitHub Repository Secrets** before deploying:

| Secret | Description |
| :--- | :--- |
| `AWS_S3_BUCKET` | Target S3 bucket name hosting the static site |
| `AWS_ACCESS_KEY_ID` | IAM access key with S3 sync permissions |
| `AWS_SECRET_ACCESS_KEY` | IAM secret access key |

> **Note:** `cicd.yml` currently specifies `AWS_REGION: 'us-east-1'` — update it to match your S3 bucket's region if hosted elsewhere.

---

## Known Issues & Planned Improvements

- **Script Load Timing (`website/index.html`):** Move `<script src="index.js">` before `</body>` (or add `defer`) so `.counter-number` exists in the DOM before `updateCounter()` runs, and add `try/catch` error handling around `fetch()`.
- **Font Awesome Assets:** Include the `fonts/` webfont files or switch to a CDN link so icons render properly.
- **Infrastructure as Code (IaC):** Add Terraform or AWS SAM/CloudFormation templates along with the Python Lambda handler and DynamoDB table definition so the full stack is version-controlled and reproducible.
- **CI/CD Hardening:** Pin GitHub Actions to versioned tags (or commit SHAs) instead of `@master`, replace the archived `jakejarvis/s3-sync-action` with `aws-actions/configure-aws-credentials` + `aws s3 sync`, and add a CloudFront cache invalidation step.
- **Cleanup:** Remove leftover `website/test.txt`, duplicate `website/Cloud_resume_files/index.js`, and `.DS_Store`, and add a `.gitignore`.
