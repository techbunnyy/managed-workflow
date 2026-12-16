# Managed Terraform Workflow

A centralized, reusable GitHub Actions workflow for Terraform CI/CD across all projects.

## 📋 Overview

This repository provides standardized Terraform workflows that can be called from any project:

- **terraform-plan.yml** - Plan workflow (CI)
- **terraform-apply.yml** - Apply workflow (CD)
- **terraform-pipeline.yml** - Master pipeline (calls plan + optional apply)

## 🎯 Benefits

✅ **Single Source of Truth** - All projects use the same Terraform CI/CD logic  
✅ **Consistency** - Standardized state management, cleanup, security  
✅ **Easy Updates** - Fix once, all projects benefit  
✅ **DRY Principle** - Don't repeat workflow code  
✅ **Persistent State** - State stored at `/home/runner/terraform-state/`  
✅ **Built-in Cleanup** - Removes `.terraform/` and lock files after each run  

## 📦 Directory Structure

```
managed-workflow/
├── .github/workflows/
│   ├── terraform-plan.yml       (Reusable: Terraform plan step)
│   ├── terraform-apply.yml      (Reusable: Terraform apply step)
│   └── terraform-pipeline.yml   (Reusable: Master pipeline)
├── terraform/
│   ├── ci/                      (CI-specific scripts, optional)
│   └── cd/                      (CD-specific scripts, optional)
└── README.md
```

## 🚀 Quick Usage

In your Terraform project, create `.github/workflows/terraform.yml`:

```yaml
name: Terraform CI/CD

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  terraform:
    uses: techbunnyy/managed-workflow/.github/workflows/terraform-pipeline.yml@main
    with:
      trigger-apply: ${{ github.ref == 'refs/heads/main' && github.event_name == 'push' }}
    secrets:
      OCI_USER: ${{ secrets.OCI_USER }}
      OCI_FINGERPRINT: ${{ secrets.OCI_FINGERPRINT }}
      OCI_TENANCY: ${{ secrets.OCI_TENANCY }}
      OCI_REGION: ${{ secrets.OCI_REGION }}
      OCI_PRIVATE_KEY: ${{ secrets.OCI_PRIVATE_KEY }}
```

## 🗂️ State Management

**Location:** `/home/runner/terraform-state/terraform.tfstate`

- Stored locally on self-hosted runner
- Persists across all workflow runs
- Shared across all projects
- Size: ~12 KB (compact)

## 📝 Full Documentation

See [workflows documentation](#) for detailed usage, examples, and best practices.
