# Test Workflow

## Purpose

`test.yml` runs application tests.

## Inputs

| Input | Required | Default |
|---|---|---|
| `language` | Yes | None |
| `working_directory` | No | `.` |
| `test_command` | No | Empty |

## Default behavior

The workflow sets up the selected language and runs its default test command.

- Python: installs the project's test dependencies and runs pytest.
- Node.js: runs `npm ci` and `npm test`.
- Java: runs the Maven or Gradle wrapper test task.
- Go: runs `go test ./...`.

## Custom command

Provide `test_command` to replace the default test command.

```yaml
with:
  language: python
  test_command: "pytest tests/"
```

Node.js projects need a lockfile when using the default installation command. Java projects need a Maven or Gradle wrapper.

