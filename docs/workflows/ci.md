# CI Orchestrator

## Purpose

`ci.yml` is the main entry point for consumers. It coordinates the reusable CI workflows.

## Execution flow

1. Quality, tests and security run independently when enabled.
2. Build waits for all enabled checks to succeed.
3. Container and supply-chain jobs can run after a successful build.
4. Publishing waits for the container job and, when enabled, the supply-chain job.

## Inputs

The orchestrator accepts language, working directory, custom commands, stage toggles, container settings and registry settings.

See [Configuration](../configuration.md) for the complete input reference.

## Example

```yaml
jobs:
  ci:
    uses: mazensaid-02/reusable-devsecops-cicd/.github/workflows/ci.yml@main
    with:
      language: nodejs
      run_quality: true
      run_tests: true
      run_security: true
      run_build: true
      run_container: false
```

## Important behavior

Container and publishing stages are optional. Publishing cannot run unless container building is enabled and succeeds.

The caller must grant the permissions required by the selected workflows.

