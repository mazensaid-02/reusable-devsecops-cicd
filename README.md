
# Reusable DevSecOps CI/CD Framework

A modular, configurable, and reusable GitHub Actions workflow framework for integrating code quality, automated testing, security scanning, application builds, container security, and software supply-chain practices into application repositories.

The goal is to let teams reuse a common CI foundation without having to copy and maintain the same pipeline definitions in every repository.

> **Project status:** CI workflows are implemented. The framework is still evolving; validate it in your own repositories before relying on it for production releases. Deployment and infrastructure workflows are planned, not implemented.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Workflow Execution](#workflow-execution)
- [Supported Languages](#supported-languages)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Container Image Publishing](#container-image-publishing)
- [Security and Permissions](#security-and-permissions)
- [Repository Structure](#repository-structure)
- [Validation](#validation)
- [Current Limitations](#current-limitations)
- [Roadmap](#roadmap)

---

## Overview

Application repositories often implement similar CI/CD pipelines independently. This creates duplicated YAML, inconsistent security checks, and additional maintenance.

This project provides reusable GitHub Actions workflows that can be called from other repositories.

A consuming repository defines a small workflow and passes configuration to this framework. The central `ci.yml` workflow orchestrates the individual reusable workflows.

### Design goals

- **Reusable:** Share pipeline logic across multiple repositories.
- **Modular:** Run individual CI stages independently or through the orchestrator.
- **Configurable:** Enable or disable stages and provide custom commands.
- **Language-aware:** Provide default integrations for common development ecosystems.
- **Security-focused:** Integrate secret detection, dependency scanning, and static analysis.
- **Registry-agnostic:** Support publishing to compatible container registries.
- **Maintainable:** Keep workflow logic centralized and version-controlled.

---

## Features

| Capability | Implementation | Default |
|---|---|---|
| Code quality | Ruff, npm lint, Maven/Gradle validation, Go vet | Enabled |
| Automated tests | pytest, npm test, Maven/Gradle test, Go test | Enabled |
| Secret detection | Gitleaks | Enabled |
| Dependency vulnerability scanning | Trivy filesystem scan | Enabled |
| Static application security testing | GitHub CodeQL | Enabled |
| Application build | Python, Node.js, Java, Go, or custom command | Enabled |
| Container image build | Docker Buildx | Opt-in |
| Container vulnerability scanning | Trivy image scan | Opt-in |
| Container image artifact transfer | GitHub Actions artifacts | Opt-in |
| SBOM generation | Anchore SBOM Action, SPDX JSON | Opt-in |
| SBOM provenance attestation | GitHub artifact attestations | Opt-in |
| Container image publishing | Docker login and push | Opt-in |

The defaults above apply when using the central `ci.yml` orchestrator. Individual reusable workflows can also be called directly.

---

## Architecture

The framework uses a modular architecture:

- `ci.yml` is the central orchestrator.
- Each CI capability has its own reusable workflow.
- The orchestrator passes inputs and secrets to the relevant workflows.
- Optional stages are activated through boolean inputs.

```mermaid
flowchart TD
    A["Consumer Repository"] --> B["Reusable CI: ci.yml"]

    B --> C["Code Quality"]
    B --> D["Automated Tests"]
    B --> E["Security Scans"]

    C --> F["Application Build"]
    D --> F
    E --> F

    F --> G["Container Build and Scan"]
    F --> H["SBOM and Provenance"]

    G --> I["Container Image Artifact"]
    I --> J["Publish Container Image"]

    H --> J
```

The container and supply-chain stages are optional. Publishing requires the container stage to be enabled and successful.

### Workflow modules

| Workflow | Responsibility |
|---|---|
| `ci.yml` | Orchestrates the CI stages |
| `quality.yml` | Runs code quality checks |
| `test.yml` | Runs automated tests |
| `security.yml` | Runs secret, dependency, and CodeQL scans |
| `build.yml` | Builds the application |
| `container.yml` | Builds, scans, and exports a container image |
| `supply-chain.yml` | Generates an SBOM and attests the SBOM |
| `publish.yml` | Downloads, retags, and publishes a container image |
| `validate.yml` | Reserved for future deployment and infrastructure validation |

---

## Workflow Execution

The central workflow has the following execution behavior:

1. Code quality, tests, and security scans run independently when enabled.
2. The application build waits for all enabled quality, test, and security jobs to succeed.
3. The container workflow runs only when `run_container` is enabled and the application build succeeds.
4. The supply-chain workflow runs only when `run_supply_chain` is enabled and the application build succeeds.
5. Publishing runs only when `run_publish` and `run_container` are enabled, the container workflow succeeds, and the supply-chain workflow succeeds if it was enabled.

### Default execution

With the default inputs:

- Code quality: enabled
- Tests: enabled
- Security: enabled
- Application build: enabled
- Container build: disabled
- Supply-chain: disabled
- Publishing: disabled

### Stage dependencies

| Stage | Requires |
|---|---|
| Quality | Nothing beyond the consumer repository |
| Tests | Nothing beyond the consumer repository |
| Security | Nothing beyond the consumer repository |
| Build | Every enabled quality, test, and security stage must succeed |
| Container | Successful application build |
| Supply-chain | Successful application build |
| Publish | Successful container stage; successful supply-chain stage if enabled |

Disabling a stage does not automatically disable its dependants. For example, enabling container building while disabling application building will result in the container stage being skipped.

---

## Supported Languages

Default language integrations are provided for:

| Language | Quality | Tests | Build | CodeQL |
|---|---|---|---|---|
| Python | Ruff | pytest | Python compile check | Python |
| Node.js | npm lint script | npm test | npm build script | JavaScript / TypeScript |
| Java | Maven or Gradle validation | Maven or Gradle test | Maven or Gradle package/build | Java / Kotlin |
| Go | go vet | go test | go build | Go |

### Custom commands

The quality, test, and build workflows accept custom commands.

For example, a repository can provide its own quality command:

```yaml
with:
  language: python
  quality_command: "make lint"
```

Or a custom test command:

```yaml
with:
  language: python
  test_command: "make test"
```

For an ecosystem without a default integration, provide the commands needed by your project and ensure the required runtime and tools are available on the runner.

**Note:** Custom commands do not automatically add support for that language to CodeQL. The current CodeQL mapping covers Python, Node.js, Java, and Go.

---

## Getting Started

### 1. Create a consumer workflow

In the repository that will consume this framework, create:

`.github/workflows/ci.yml`

### 2. Call the reusable workflow

The following example enables the default CI stages for a Python project:

```yaml
name: Application CI

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  ci:
    uses: mazensaid-02/reusable-devsecops-cicd/.github/workflows/ci.yml@main

    permissions:
      contents: read
      actions: read
      security-events: write
      id-token: write
      attestations: write

    with:
      language: python
```

Replace `main` with a released version tag or a commit SHA when you want to pin the framework to a specific revision. A stable release tag is not assumed to exist yet.

### 3. Configure the project

The default commands expect the conventional project files and tools for the selected language.

Examples:

- Python: pytest and, if present, `requirements.txt`.
- Node.js: `package-lock.json` for `npm ci`, and the relevant npm scripts.
- Java: a Maven or Gradle wrapper.
- Go: a valid Go module.

Use custom commands when your repository uses a different build or test process.

---

## Configuration

All configuration is passed through the central `ci.yml` workflow.

### Required input

| Input | Type | Description |
|---|---|---|
| `language` | string | Project language or ecosystem |

### Project commands and paths

| Input | Type | Default | Description |
|---|---|---|---|
| `working_directory` | string | `.` | Project directory for quality, tests, security filesystem scanning, build, and SBOM generation |
| `quality_command` | string | `""` | Custom code quality command |
| `test_command` | string | `""` | Custom test command |
| `build_command` | string | `""` | Custom application build command |

### Stage switches

| Input | Type | Default | Description |
|---|---|---|---|
| `run_quality` | boolean | `true` | Run code quality checks |
| `run_tests` | boolean | `true` | Run automated tests |
| `run_security` | boolean | `true` | Run security scans |
| `run_build` | boolean | `true` | Build the application |
| `run_container` | boolean | `false` | Build and scan a container image |
| `run_supply_chain` | boolean | `false` | Generate an SBOM and provenance attestation |
| `run_publish` | boolean | `false` | Publish the container image |

### Container configuration

| Input | Type | Default | Description |
|---|---|---|---|
| `container_context` | string | `.` | Docker build context |
| `dockerfile` | string | `Dockerfile` | Dockerfile path |
| `image_name` | string | `local/app:ci` | Local image name and tag |
| `artifact_name` | string | `container-image` | GitHub Actions artifact name |

### Registry configuration

| Input | Type | Default | Description |
|---|---|---|---|
| `registry` | string | `""` | Target registry hostname |
| `registry_image_name` | string | `""` | Image repository path in the target registry |
| `image_tag` | string | `latest` | Published image tag |

### Registry secrets

| Secret | Required by orchestrator | Description |
|---|---|---|
| `registry_username` | No | Registry username |
| `registry_password` | No | Registry password or access token |

The secrets become necessary when publishing is enabled. Configure them as GitHub Actions repository or organization secrets.

---

## Container Image Publishing

Container publishing is an optional stage.

The framework uses the following process:

1. Build the image using Docker Buildx.
2. Scan the image with Trivy.
3. Export the image to a tar archive.
4. Upload the archive as a GitHub Actions artifact.
5. Download the artifact in the publishing workflow.
6. Load and retag the image.
7. Authenticate with the target registry.
8. Push the image.

The image is not pushed by the container build workflow.

### Enable container building

```yaml
with:
  language: python
  run_container: true
  container_context: .
  dockerfile: Dockerfile
  image_name: local/secure-llm-gateway:ci
```

The application build must also be enabled and succeed.

### Enable publishing

To publish, enable both container building and publishing, then provide the registry configuration and credentials:

```yaml
with:
  language: python
  run_container: true
  run_publish: true

  registry: docker.io
  registry_image_name: your-dockerhub-username/your-image
  image_tag: latest

secrets:
  registry_username: ${{ secrets.REGISTRY_USERNAME }}
  registry_password: ${{ secrets.REGISTRY_PASSWORD }}
```

The example above shows the relevant configuration fields. Add them to the consumer job that calls the reusable workflow.

### Registry examples

| Registry | `registry` | Example `registry_image_name` |
|---|---|---|
| Docker Hub | `docker.io` | `username/application` |
| GitHub Container Registry | `ghcr.io` | `owner/application` |
| Nexus Repository | `nexus.example.com:8083` | `docker-hosted/application` |

For Nexus, use the hostname, port, and repository path that match your Nexus Docker registry configuration.

The registry username and password/token must be configured as GitHub Actions secrets. The framework does not create registry repositories or credentials.

---

## Security and Permissions

The consumer workflow must grant the permissions required by the reusable workflows.

The example below grants the permissions used by the current orchestrator:

```yaml
permissions:
  contents: read
  actions: read
  security-events: write
  id-token: write
  attestations: write
```

GitHub does not allow a called reusable workflow to elevate permissions beyond those granted by its caller. If the caller does not grant a required permission, the corresponding operation may fail.

### Security tools

| Tool | Purpose |
|---|---|
| Gitleaks | Detects exposed secrets |
| Trivy filesystem scan | Detects dependency vulnerabilities |
| GitHub CodeQL | Performs static application security analysis |
| Trivy image scan | Scans container images for vulnerabilities |
| Anchore SBOM Action | Generates an SPDX JSON software bill of materials |
| GitHub artifact attestations | Attests the generated SBOM |

### Supply-chain note

The current supply-chain workflow generates an SPDX JSON SBOM and creates a provenance attestation for the **SBOM file itself**.

It does not currently attest the application build artifact or container image.

### Security considerations

- Store registry credentials in GitHub Actions secrets.
- Do not hardcode credentials in workflow files.
- Use least-privilege token permissions.
- Review scan findings before publishing.
- Pin reusable workflow references to a release tag or commit SHA for stronger version control.
- Review third-party actions and update their versions deliberately.

---

## Repository Structure

```text
reusable-devsecops-cicd/
├── .github/
│   ├── actions/
│   │   ├── security-scan/
│   │   │   └── action.yml
│   │   └── setup-tools/
│   │       └── action.yml
│   └── workflows/
│       ├── ci.yml
│       ├── quality.yml
│       ├── test.yml
│       ├── security.yml
│       ├── build.yml
│       ├── container.yml
│       ├── supply-chain.yml
│       ├── publish.yml
│       └── validate.yml
├── docs/
│   ├── architecture.md
│   ├── configuration.md
│   ├── getting-started.md
│   ├── security.md
│   └── workflows/
│       ├── ci.md
│       └── security.md
├── .gitignore
└── README.md
```

Some directories and files are placeholders for future work. The implemented reusable workflows are listed in the [Workflow modules](#workflow-modules) section.

---

## Validation

Workflow syntax and common GitHub Actions configuration issues can be checked locally with [actionlint](https://github.com/rhysd/actionlint).

Run:

```powershell
actionlint
```

You can also check the Git diff before committing:

```powershell
git diff --check
```

Passing actionlint is a static validation result. It does not prove that every workflow will execute successfully on GitHub Actions. Test the workflows in consumer repositories before relying on them.

---

## Current Limitations

- Default language integrations currently cover Python, Node.js, Java, and Go.
- Custom commands do not automatically configure every language runtime or third-party tool.
- CodeQL is currently configured for the four supported language mappings.
- Node.js default commands expect npm and a lockfile where `npm ci` is used.
- Java default commands expect a Maven or Gradle wrapper.
- Container building requires a valid Dockerfile and build context.
- Container publishing requires a successful container stage, registry configuration, and credentials.
- The supply-chain workflow attests the SBOM file, not the application or container image.
- The deployment and infrastructure workflows are not implemented yet.
- The framework still requires end-to-end validation in consuming repositories.

---

## Roadmap

### CI improvements

- Expand language and ecosystem support.
- Improve workflow validation and integration testing.
- Add examples for common project types.
- Complete and document reusable composite actions.
- Improve versioning and release management.

### CD and infrastructure

- Docker deployment workflows.
- Kubernetes manifest validation and deployment.
- Helm chart validation and deployment.
- Ansible validation and automation.
- Terraform validation and infrastructure workflows.
- GitOps integration with Argo CD.

These are planned capabilities, not current features.

---

## License

See the [LICENSE](LICENSE) file for licensing terms.
