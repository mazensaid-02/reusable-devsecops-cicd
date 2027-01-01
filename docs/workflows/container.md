# Container Workflow

## Purpose

`container.yml` builds, scans and exports a Docker image as a workflow artifact.

## Inputs

| Input | Default | Description |
|---|---|---|
| `context` | `.` | Docker build context |
| `dockerfile` | `Dockerfile` | Dockerfile path |
| `image_name` | `local/app:ci` | Local image tag |
| `artifact_name` | `container-image` | Uploaded artifact name |

## Execution

1. Checks out the source repository.
2. Configures Docker Buildx.
3. Builds the image without pushing it.
4. Scans the image with Trivy.
5. Saves the image as `image.tar`.
6. Uploads the image as a short-lived artifact.

The image is exported only if the vulnerability scan succeeds.

## Example

```yaml
with:
  context: .
  dockerfile: Dockerfile
  image_name: local/my-app:ci
  artifact_name: my-app-image
```

The publishing workflow can download this artifact and push the image to a registry.

