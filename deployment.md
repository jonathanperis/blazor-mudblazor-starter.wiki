# Deployment

## Docker

### Multi-Stage Build

The Dockerfile uses a multi-stage build:
1. **SDK stage** — Restores, builds, and publishes with AOT/trimming
2. **Runtime stage** — Copies published output to lightweight ASP.NET image

Supports both AMD64 and ARM64 architectures.

### Build & Run

```bash
docker build -t blazor-mudblazor -f src/WebClient/Dockerfile .
docker run -p 5000:5000 blazor-mudblazor
```

## GitHub Actions CI/CD

The pipeline (`.github/workflows/main-release-pipeline.yml`):

1. Builds the .NET project
2. Builds and pushes Docker image to Docker Hub
3. Deploys to Azure Web App

Triggers on push to the main branch.

## Azure Web App

The live demo runs on Azure App Service (Brazil South region).
