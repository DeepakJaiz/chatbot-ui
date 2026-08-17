# 🔄 DeepakJaiz Node.js Service CI/CD Pipeline Walkthrough

## Overview
This GitHub Actions pipeline automates the complete CI/CD lifecycle for a Node.js service, from code validation to production deployment on EC2.

## Pipeline Flow
```mermaid
graph TD
    A[Push/PR to main] --> B[validate-code]
    B --> C[test-unit]
    C --> D[build-push]
    D --> E[deploy-ec2]
```

## Stage Breakdown

### 1. `validate-code` - Code Quality Gate
**Purpose:** Ensures code meets quality standards before testing
- Checks out code
- Sets up Node.js 20 with npm caching
- Installs dependencies with retry (3 attempts)
- Runs linting (with retry)
- **Output:** Clean, linted code passes to next stage

### 2. `test-unit` - Test Validation
**Purpose:** Validates functionality through unit tests
- **Depends on:** `validate-code` success
- Runs after code validation passes
- Executes unit tests with retry logic
- Uploads test reports and build artifacts
- **Output:** Tested code with coverage reports

### 3. `build-push` - Docker Image Creation
**Purpose:** Creates immutable Docker image for deployment
- **Depends on:** `test-unit` success
- Authenticates to GitHub Container Registry (GHCR)
- Builds Docker image with multi-tag strategy:
  - `ghcr.io/{owner}/{repo}:{commit-sha}` (versioned)
  - `ghcr.io/{owner}/{repo}:latest` (latest)
- Uses GitHub Actions cache for faster builds
- **Output:** Pushed Docker image ready for deployment

### 4. `deploy-ec2` - Production Deployment
**Purpose:** Deploys new version to production EC2 instance
- **Depends on:** `build-push` success
- **Requires:** `production` environment approval
- Connects via SSH to EC2
- Pulls new Docker image
- Runs health check loop (10 attempts, 3s intervals)
- Performs zero-downtime deployment:
  1. Start new container
  2. Health check validation
  3. Stop old container
  4. Rename new to current
  5. Cleanup old images

## Configuration Notes
- **Environment Variables:** Centralized configuration at workflow level
- **Concurrency:** Only one deployment per branch at a time
- **Security:** Uses repository secrets for authentication

## Developer Best Practices
1. **PR Validation:** All jobs must pass before merge
2. **Artifact Review:** Check test reports in workflow artifacts
3. **Image Tags:** Use commit SHA for version tracking
4. **Rollback:** Re-deploy previous successful image if needed
5. **Local Testing:** Use `act` to test workflows locally (note: `condition: env.ACT != 'true'` skips certain steps)