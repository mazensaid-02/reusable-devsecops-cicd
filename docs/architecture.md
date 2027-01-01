# Architecture

## Overview

The framework provides modular GitHub Actions reusable workflows. Consumer repositories call `ci.yml`, which coordinates the CI pipeline.

## Components

- `.github/workflows/`: reusable workflow definitions.
- `.github/actions/`: composite actions for shared steps.
- `docs/`: technical documentation.
- `examples/`: consumer usage examples.
- `scripts/`: local validation utilities.
- `tests/`: workflow test fixtures.

## CI orchestration

The `ci.yml` workflow coordinates the following stages:

1. **Quality, tests and security:** run independently and in parallel when enabled.
2. **Build:** waits for all enabled checks to succeed.
3. **Container:** optionally builds, scans and exports an image after a successful build.
4. **Supply chain:** optionally generates an SBOM and attestation after a successful build.
5. **Publish:** optionally publishes the container image after the container job succeeds. If supply-chain scanning is enabled, that job must also succeed.

Disabled optional jobs are skipped and do not prevent the remaining enabled stages from running.

## Design principles

- Modular reusable workflows.
- Configurable inputs and custom commands.
- Optional pipeline stages.
- Support for multiple application ecosystems.
- Separate build, container and publishing responsibilities.
- Least-privilege GitHub Actions permissions.

## Extending the framework

New workflows should use `workflow_call`, define documented inputs and permissions, and be integrated into `ci.yml` when orchestration is required.

