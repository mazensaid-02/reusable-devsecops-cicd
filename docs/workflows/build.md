# Build Workflow

## Purpose

`build.yml` builds the application or its distributable artifact.

## Inputs

| Input | Required | Default |
|---|---|---|
| `language` | Yes | None |
| `working_directory` | No | `.` |
| `build_command` | No | Empty |

## Default behavior

- Python: compiles Python files using `compileall`.
- Node.js: runs `npm ci` and `npm run build --if-present`.
- Java: packages using the Maven or Gradle wrapper.
- Go: runs `go build ./...`.

## Custom command

Provide `build_command` to replace the default build command.

```yaml
with:
  language: nodejs
  build_command: "npm run build"
```

For unsupported languages, provide a custom build command.

The orchestrator runs this workflow after all enabled quality, test and security checks succeed.

