# Configuration

All configuration is passed through the `ci.yml` reusable workflow.

## General inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `language` | string | Required | Application language or ecosystem |
| `working_directory` | string | `.` | Application directory |
| `quality_command` | string | Empty | Custom quality command |
| `test_command` | string | Empty | Custom test command |
| `build_command` | string | Empty | Custom build command |

## Stage controls

| Input | Type | Default |
|---|---|---|
| `run_quality` | boolean | `true` |
| `run_tests` | boolean | `true` |
| `run_security` | boolean | `true` |
| `run_build` | boolean | `true` |
| `run_container` | boolean | `false` |
| `run_supply_chain` | boolean | `false` |
| `run_publish` | boolean | `false` |

## Container inputs

| Input | Default | Description |
|---|---|---|
| `container_context` | `.` | Docker build context |
| `dockerfile` | `Dockerfile` | Dockerfile path |
| `image_name` | `local/app:ci` | Local image reference |
| `artifact_name` | `container-image` | Image artifact name |

## Publishing inputs

| Input | Default | Description |
|---|---|---|
| `registry` | Empty | Registry hostname |
| `registry_image_name` | Empty | Target image repository |
| `image_tag` | `latest` | Published image tag |

When publishing is enabled, configure a valid registry and image repository.

## Secrets

| Secret | Required when publishing | Description |
|---|---|---|
| `registry_username` | Yes | Registry username |
| `registry_password` | Yes | Registry password or access token |

Pass secrets from the consumer workflow:

```yaml
secrets:
  registry_username: ${{ secrets.REGISTRY_USERNAME }}
  registry_password: ${{ secrets.REGISTRY_PASSWORD }}
```

## Important dependencies

- Build runs only after enabled quality, test and security jobs succeed.
- Container requires a successful build.
- Supply-chain generation requires a successful build.
- Publishing requires `run_container: true` and a successful container job.
- If `run_supply_chain` is enabled, publishing also waits for that job to succeed.

See the individual workflow documentation for workflow-specific inputs.

