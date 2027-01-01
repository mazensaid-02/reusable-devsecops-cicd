# Security

## Security controls

The framework currently integrates:

- **Gitleaks:** secret detection.
- **Trivy:** filesystem and container vulnerability scanning.
- **CodeQL:** static application security testing.
- **Anchore SBOM Action:** software bill of materials generation.
- **GitHub Attestations:** provenance attestation for the generated SBOM.

## Permissions

The orchestrator declares:

```yaml
permissions:
  contents: read
  security-events: write
  id-token: write
  attestations: write
```

The consumer workflow must grant the permissions required by the reusable workflow. A called workflow cannot elevate permissions beyond those granted by its caller.

The CodeQL job also requires `actions: read`.

## Registry credentials

Publishing uses the `registry_username` and `registry_password` secrets.

Store credentials in GitHub Actions secrets. Never hardcode credentials in workflow files or application repositories.

## Vulnerability policy

The current Trivy configurations scan for CRITICAL and HIGH vulnerabilities, ignore unfixed findings and fail the job when qualifying findings are detected.

## Limitations

- Security results depend on the selected language and scanner support.
- CodeQL requires a supported language and build configuration.
- The current supply-chain workflow attests the SBOM file, not the container image itself.
- The framework does not guarantee that an application is free of vulnerabilities.

Review permissions, action versions and security policies regularly.

