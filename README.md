# Kubernetes App GoApp Dashboard

A web-based dashboard application that displays the status of LXD virtual machines, built with Go and deployed on Kubernetes using Helm charts.

## Project Overview

This project implements a Kubernetes application that provides a web interface for monitoring LXD VMs. It connects to an LXD server through Vault for secure credential management and displays instance information including name, type, status, and network addresses.

The application is designed for deployment across multiple environments (dev, staging, live) using CI/CD pipelines with Gitea Actions.

![Go-app](images/LXD-dashboard.png)

## Folder Architecture

```
.
├── app/                    # Go application source code
│   ├── main.go            # Main application logic and HTTP handlers
│   ├── index.html         # HTML template for the dashboard UI
│   └── Dockerfile         # Multi-stage Docker build file
├── helm-chart/            # Helm chart for Kubernetes deployment
│   ├── Chart.yaml         # Chart metadata
│   ├── values.yaml        # Default values
│   ├── values-dev.yaml    # Dev environment overrides
│   ├── values-staging.yaml # Staging environment overrides
│   ├── values-live.yaml   # Live environment overrides
│   └── templates/         # Kubernetes manifest templates
├── .gitea/workflows/      # Gitea CI/CD workflows
│   ├── deploy_all.yml     # Main deployment workflow
│   └── delete-deployment.yml # Cleanup workflow
├── manual-deployment/     # Manual deployment resources (alternative approach)
│   ├── docker-compose.yml # Docker Compose file for local deployment
│   ├── docker-compose.example.yml # Example configuration
│   ├── deployment.yaml    # Kubernetes deployment manifest
│   └── manual-push.md     # Manual deployment instructions
└── Makefile               # Development and linting commands
```

## Current Workflow (GHA)

```mermaid
graph TD
    A[Push/Dispatch] --> B[YAML & Helm Linting]
    B --> C[Go Linting]
    C --> D[Create Namespace Secrets]
    D --> E[Build Docker Image]
    E --> F[Deploy to dev]
    F --> G[Deploy to staging]
    G --> H[Deploy to live]
```

## Current GHA Deployment Steps

1. **YAML and Helm Linting** - Validates all YAML and Helm chart files
2. **Go Linting** - Checks Go code quality and syntax
3. **Namespace Secrets Creation** - Creates necessary Kubernetes secrets in dev, staging, and live namespaces:
   - `openbao-creds` secret with Vault credentials
   - `harbor-pull` secret for container registry authentication
4. **Docker Image Build & Push** - Builds the Go application Docker image and pushes to Harbor registry
5. **Environment Deployment** - Deploys to each environment in sequence:
   - Dev (requires approval)
   - Staging (requires approval) 
   - Live (requires approval)

## Manual Deployment Steps

### Prerequisites
- Kubernetes cluster with `kubectl` access
- Vault instance with proper AppRole configuration
- Harbor registry for container images

### Setup Steps
1. Create the required secrets in your target namespace:
```bash
kubectl create secret generic openbao-creds \
  --from-literal=VAULT_ADDR=https://<your-vault-host>:8200 \
  --from-literal=VAULT_ROLE_ID=<your-role-id> \
  --from-literal=VAULT_SECRET_ID=<your-secret-id> \
  --namespace <target-namespace>
```

2. Prepare Docker Compose configuration:
```bash
cp docker-compose.example.yml docker-compose.yml
# Edit docker-compose.yml with your actual values
```

3. Build and push the image:
```bash
docker build -t harbor.local/microk8s/kubernetes-app-goapp-dashboard:latest ./app
docker push harbor.local/microk8s/kubernetes-app-goapp-dashboard:latest
```

4. Deploy to Kubernetes:
```bash
kubectl apply -f deployment.yaml
```

## Secrets Used in GHA

The following secrets are required in the Gitea repository settings:

- `VAULT_ADDR` - Address of the Vault server (e.g., https://vault.example.com:8200)
- `VAULT_ROLE_ID` - Vault AppRole role ID for authentication
- `VAULT_SECRET_ID` - Vault AppRole secret ID for authentication

These secrets are used to:
1. Authenticate with Vault during CI/CD pipeline
2. Fetch LXD API credentials from Vault 
3. Authenticate with Harbor container registry
4. Configure Kubernetes access during deployment

## Environment Variables

The application uses the following environment variables:

- `PORT` - HTTP port for the web server (default: 8080)
- `LXD_ADDR` - Address of the LXD API endpoint
- `VAULT_ADDR` - Address of the Vault server 
- `VAULT_ROLE_ID` - Vault AppRole role ID
- `VAULT_SECRET_ID` - Vault AppRole secret ID
- `VAULT_SKIP_VERIFY` - Set to "true" to skip TLS certificate verification (default: false)

## Features

- Real-time LXD instance status monitoring
- Responsive web UI with clear visual indicators
- Environment-specific deployment configurations
- Secure credential management through HashiCorp Vault
- Multi-environment CI/CD pipeline (dev, staging, live)
- Docker-based containerization for easy deployment
- Kubernetes Helm chart for declarative deployment

## Security Considerations

1. All credentials are managed through HashiCorp Vault using AppRole authentication
2. TLS certificate verification is enabled by default in production
3. Secrets are injected into pods as environment variables or Kubernetes secrets
4. The application connects to LXD API over secure channels only
5. CI/CD pipeline requires manual approval for production deployments

## Development Setup

1. Install dependencies:
```bash
make init
make tidy
```

2. Run linters:
```bash
make lint
```

3. Build and test:
```bash
make check
```

4. Deploy locally (for testing):
```bash
kubectl apply -f manual-deployment/deployment.yaml
```