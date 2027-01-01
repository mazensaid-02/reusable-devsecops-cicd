# Secure LLM Gateway — CI/CD Example

This example demonstrates how to integrate the **Reusable DevSecOps CI/CD Framework** into a real-world Python application.

The example is based on the [Secure LLM Gateway](https://github.com/mazensaid-02/secure-llm-gateway), a FastAPI application that provides authenticated access to LLM inference services.

## Architecture

The application repository consumes the reusable workflows from:

[Reusable DevSecOps CI/CD Framework](https://github.com/mazensaid-02/reusable-devsecops-cicd)

Instead of implementing every CI/CD stage independently, the application calls the framework's reusable pipeline.

## Pipeline Stages

| Stage | Description |
|---|---|
| Quality | Python code quality checks |
| Tests | Automated application tests |
| Security | Application security scanning |
| Build | Application build |
| Container | Docker image build and scan |
| Supply Chain | Container supply-chain security |
| Publish | Publish the image to Docker Hub |

Publishing is enabled only for pushes to the `main` branch.

## Configuration

The consumer workflow is available in [`ci.yml`](ci.yml).

Key configuration:

- Language: Python
- Python version: 3.13
- Container build: Docker
- Registry: Docker Hub
- Image: `mazensaid/secure-llm-gateway`
- Tag: `latest`

## Required GitHub Secrets

Configure the following repository secrets in the application repository:

| Secret | Description |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token with Read & Write permissions |

These credentials are forwarded to the reusable publishing workflow. They must never be hardcoded in the workflow.

## How to Use This Example

1. Copy `ci.yml` into the application repository under `.github/workflows/ci.yml`.
2. Configure the required GitHub repository secrets.
3. Ensure the application repository contains a compatible `Dockerfile` and the files required by the framework's Python workflows.
4. Push to `main` or open a pull request targeting `main`.
5. Inspect the GitHub Actions execution.

The pipeline runs its validation and security stages on pull requests. Docker Hub publishing is restricted to the `main` branch.

## Published Image

The resulting container image is published to:

[Docker Hub — secure-llm-gateway](https://hub.docker.com/r/mazensaid/secure-llm-gateway)

Pull the image with:

```bash
docker pull mazensaid/secure-llm-gateway:latest
```

## Purpose

This example demonstrates how the reusable framework can be adopted by an application repository with minimal workflow configuration while keeping CI/CD logic centralized and reusable.