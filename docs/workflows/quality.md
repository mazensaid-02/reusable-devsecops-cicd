# Quality Workflow

## Purpose

`quality.yml` performs application code quality checks.

## Inputs

| Input | Required | Default |
|---|---|---|
| `language` | Yes | None |
| `working_directory` | No | `.` |
| `quality_command` | No | Empty |

## Default behavior

- Python: installs Ruff and runs `ruff check .`.
- Node.js: runs `npm ci` and `npm run lint --if-present`.
- Java: runs Maven or Gradle validation using the project wrapper.
- Go: runs `go vet ./...`.

## Custom command

When `quality_command` is provided, it replaces the default quality command.

```yaml
with:
  language: python
  quality_command: "ruff check ."
```

Node.js projects using the default command need a lockfile for `npm ci`. Java projects need a Maven or Gradle wrapper.

