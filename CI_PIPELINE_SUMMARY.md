# Developer Guide: CI/CD Pipeline

This pipeline automates building, testing, and deploying your Node.js application to an EC2 production instance. Here's how each component works:

## Pipeline Architecture

```mermaid
graph LR
    A[Install] --> B[Lint]
    B --> C[Test]
    C --> D[Build & Push]
    D --> E[Deploy]
```

All stages run sequentially - each job must succeed before the next begins.

## Job Details

### 1. Install Dependencies (`install-install`)
**Purpose**: Create a reproducible dependency installation environment.
**What happens**:
- Checks out your code
- Sets up Node.js 20 with npm caching
- Runs `npm ci` for clean, locked dependency installation
**Key detail**: Runs on every PR/push to establish a baseline

### 2. Lint Code (`lint-lint`)
**Purpose**: Enforce code quality standards before testing.
**What happens**:
- Re-checks out code and sets up Node.js (fresh environment)
- Runs `npm run lint` to check style/conventions
**Special behavior**: Skipped during local testing with `act` (uses `if: ${{ env.ACT != 'true' }}`)

### 3. Run Tests (`test-test`)
**Purpose**: Validate application functionality.
**What happens**:
- Runs your test suite via `npm test`
- **Important**: Uploads test reports and build artifacts to GitHub for later inspection
**Failure impact**: Prevents any builds or deployments from proceeding

### 4. Build and Push Docker Image (`build-build`)
**Purpose**: Create a deployable container image.
**What happens**:
- Sets up Docker Buildx for efficient builds
- Authenticates with GitHub Container Registry (GHCR)
- Builds image using your Dockerfile and pushes with two tags:
  - `ghcr.io/your-repo/{commit-sha}` - immutable version
  - `ghcr.io/your-repo/latest` - always points to most recent build
**Permission needed**: Requires `packages: write` to push to GHCR

### 5. Deploy to EC2 (`deploy-deploy`)
**Purpose**: Perform zero-downtime deployment to production.
**What happens**:
- Connects via SSH to your EC2 instance using stored key
- Executes this deployment sequence:
  1. Login to GHCR and pull new image
  2. Stop and remove old container (if exists)
  3. Start new container in parallel with health check monitoring
  4. Wait up to 30 seconds for health check to pass
  5. If healthy: stop old, rename new container to expected name
  6. If unhealthy: clean up and exit with failure
**Safety features**:
- Automatic rollback if health check fails
- Cleans up unused Docker images
- Uses `production` environment (may require manual approval)

## Environment Configuration
| Variable | Purpose | Location |
|----------|---------|----------|
| `NODE_VERSION` | Node.js version (20) | Top-level env |
| `GHCR_IMAGE` | Full GHCR image path | Top-level env |
| `EC2_INSTANCE` | Target EC2 instance ID | Top-level env |
| `DEPLOY_USER` | SSH username for deployment | Top-level env |

## Required Secrets
- `EC2_SSH_KEY`: SSH private key for EC2 deployment
- `GITHUB_TOKEN`: Provided automatically for GHCR operations

## Troubleshooting
1. **Health check failures**: Check `/health` endpoint availability and container logs
2. **Deployment stalls**: Verify SSH connectivity and EC2 security groups allow port 7777
3. **Build failures**: Ensure Dockerfile is in repository root and dependencies are properly configured

## Local Development
Use [Act](https://github.com/nektos/act) for local testing. Jobs with `if: ${{ env.ACT != 'true' }}` will be skipped automatically.