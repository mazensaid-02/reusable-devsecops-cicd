# Security Workflow

## Purpose

`security.yml` performs secret detection, dependency vulnerability scanning and static application security testing.

## Inputs

| Input | Required | Default |
|---|---|---|
| `language` | Yes | None |
| `working_directory` | No | `.` |

## Jobs

### Secret detection

Uses Gitleaks to scan repository history for exposed secrets.

### Dependency vulnerability scanning

Uses Trivy filesystem scanning to identify CRITICAL and HIGH vulnerabilities. Unfixed findings are ignored by the current configuration.

### Static application security testing

Uses GitHub CodeQL to analyze the selected language.

Supported language mappings include Python, JavaScript/TypeScript, Java/Kotlin and Go.

## Permissions

The CodeQL job requires:

```yaml
permissions:
  contents: read
  security-events: write
  actions: read
```

The caller must grant the required permissions.

See [Security](../security.md) for the broader security model.

