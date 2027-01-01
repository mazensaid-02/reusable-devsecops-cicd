# Publish Workflow

## Purpose

`publish.yml` downloads a previously built container image artifact, restores the image, tags it and pushes it to a container registry.

## Inputs

| Input | Required | Default |
|---|---|---|
| `registry` | Yes | None |
| `image_name` | Yes | None |
| `image_tag` | No | `latest` |
| `artifact_name` | No | `container-image` |
| `source_image` | No | `local/app:ci` |

## Secrets

| Secret | Required | Description |
|---|---|---|
| `registry_username` | Yes | Registry username |
| `registry_password` | Yes | Registry password or access token |

## Execution

1. Downloads the image artifact.
2. Loads the Docker image.
3. Creates the target registry tag.
4. Authenticates to the registry.
5. Pushes the image.

## Example

```yaml
with:
  registry: ghcr.io
  image_name: owner/application
  image_tag: latest
  artifact_name: container-image
  source_image: local/app:ci
secrets:
  registry_username: ${{ secrets.REGISTRY_USERNAME }}
  registry_password: ${{ secrets.REGISTRY_PASSWORD }}
```

The registry and image repository must match the target registry's naming requirements.

The orchestrator runs publishing only after a successful container job. If supply-chain generation is enabled, it must also succeed.

