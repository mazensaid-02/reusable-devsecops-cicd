# Getting Started

## Requirements

- A GitHub repository.
- GitHub Actions enabled.
- An application supported by the framework.
- Required repository permissions and secrets for the selected stages.

## Create a consumer workflow

In your application repository, create `.github/workflows/ci.yml`:

```yaml
name: Application CI

on:
  push:
    branches: [main]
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

The example uses `main` for demonstration. For production use, pin the reusable workflow to a reviewed release tag or commit SHA.

## Configure the language

The `language` input selects the default setup and commands.

Currently supported defaults include:

- `python`
- `nodejs`
- `java`
- `go`

## Customize commands

You can provide custom commands using `quality_command`, `test_command` and `build_command`.

## Enable optional stages

Container building, supply-chain generation and publishing are optional. See [Configuration](configuration.md) for their inputs and requirements.

## Next steps

- Read [Architecture](architecture.md).
- Review [Configuration](configuration.md).
- Review [Security](security.md).

