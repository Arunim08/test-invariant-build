# test-invariant-build

Repository 2 of the 3-repo split architecture.

## Contains

- `build/` - Build configuration files for all 10 apps
- `docker-compose.yaml` - Local development setup
- `.github/workflows/build-all-apps.yml` - Builds Docker images
- `.github/workflows/` - Deploy notification workflow

## Quick Start

```bash
# Local testing with docker-compose
docker-compose up

# Or build single app
docker build -f ../test-invariant-apps/apps/app-1-go-api/Dockerfile \
  -t myusername/app-1:test .

# View build logs
# Go to: GitHub Actions > build-all-apps
```

## How It Works

1. Receives dispatch from Repo 1 when code changes
2. Clones Repo 1 (apps + Dockerfiles)
3. Builds all 10 images in parallel
4. Pushes to Docker registry
5. Notifies Repo 3 with image tags

## Environment Variables Required

```
DOCKER_REGISTRY          = docker.io
DOCKER_USERNAME          = your-docker-username
DOCKER_PASSWORD          = your-docker-token
DOCKER_REGISTRY_PATH     = your-docker-username
REPO_1_ACCESS_TOKEN      = GitHub PAT (if Repo 1 is private)
REPO_1_NAME              = yourusername/test-invariant-apps
REPO_3_DISPATCH_TOKEN    = GitHub PAT
REPO_3_NAME              = yourusername/test-invariant-argocd
```

## Related Repos

- **Repo 1** (test-invariant-apps): Apps & Dockerfiles
- **Repo 3** (test-invariant-argocd): ArgoCD configs & deployment
