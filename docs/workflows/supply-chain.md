# Supply Chain Workflow

## Purpose

`supply-chain.yml` generates a Software Bill of Materials (SBOM) and creates a provenance attestation for the generated SBOM file.

## Inputs

| Input | Default | Description |
|---|---|---|
| `working_directory` | `.` | Directory analyzed for dependencies and source files |

## Execution

1. Checks out the repository.
2. Generates an SPDX JSON SBOM using Anchore.
3. Uploads the SBOM artifact.
4. Attests the generated SBOM file using GitHub Attestations.

## Permissions

The workflow requires:

```yaml
permissions:
  contents: read
  id-token: write
  attestations: write
```

## Important distinction

The current workflow attests the SBOM file itself. It does not create an attestation for the container image or application build artifact.

