# ADR-016: AWS CLI Shared Config With Instance-Local Credentials

## Status

Accepted

## Context

KiroCrew already ships Google Cloud tooling and keeps GCP authentication in each persistent instance home. AWS support needs a similarly reproducible runtime, but AWS CLI configuration has two different risk classes:

- `config` normally contains non-secret regions, output formats, profile names, role ARNs, and IAM Identity Center settings. Operators benefit from keeping a reusable template in the repository checkout.
- `credentials` and SSO cache data are secret or sensitive bearer material. They must not be committed, baked into an image, or silently shared between Kiro A and Kiro B.

A single repository-managed `.aws` directory mounted directly as `~/.aws` would be simple, but it would share every credential and token cache between both agents and would place bearer material in a host checkout. Conversely, keeping every file only inside instance volumes would hide the desired cloud-provider structure and make users recreate common non-secret profiles by hand.

## Decision

Install AWS CLI v2 (`awscli-2`) in the shared runtime image and split AWS CLI state by sensitivity:

- Track only templates in `cloud-providers/aws/.aws/config.example` and `cloud-providers/aws/.aws/credentials.example`.
- Generate the local non-secret `cloud-providers/aws/.aws/config` with `make aws-init`; ignore it and all other generated files in that directory.
- Mount `cloud-providers/aws/.aws` at `/opt/cloud-providers/aws/.aws` in both instances and set `AWS_CONFIG_FILE=/opt/cloud-providers/aws/.aws/config`.
- Set `AWS_SHARED_CREDENTIALS_FILE=/home/kirocrew/.aws/credentials`, so `aws configure` writes secret access keys into the selected instance's persistent home volume.
- Keep SSO token caches under `/home/kirocrew/.aws/sso/cache`, also instance-local.
- Provide `aws-init`, `aws-configure`, `aws-sso-login`, and `aws-test` Make targets that can run directly through the Dockerized `make` service.

The repository-local AWS directory is therefore a non-secret configuration and documentation boundary, not a credential store.

## Alternatives Considered

### Mount one repository `.aws` directory as `~/.aws` for both instances

Rejected: access keys, session tokens, and SSO cache entries would be shared by both agents and would live in the repository checkout. Even with ignore rules, this weakens the per-instance credential boundary used for GitHub, Kiro, and GCP.

### Bake credentials or complete AWS configuration into the image

Rejected: images are reproducible artifacts and may be shared or cached. Credentials must never be embedded in them.

### Keep all AWS state only in instance volumes

Rejected: this is safe for secrets but loses the requested repository structure and forces every user to recreate routine non-secret configuration manually. It also makes profile conventions harder to document and review.

## Consequences

- AWS CLI v2 is available in both Kiro instances and can be verified in CI.
- Users can maintain multiple AWS accounts as named profiles in an ignored local config file derived from a tracked template.
- Kiro A and Kiro B can use different AWS credentials because secrets remain in separate persistent volumes.
- Users must run `aws configure` or `aws sso login` once per instance/profile that needs distinct credentials.
- Anyone able to run commands or prompts in an instance can use that instance's AWS credentials; IAM must remain least-privilege.
- When `KIROCREW_SANDBOX_MIN_LEVEL=strict` is enabled, agent subprocesses cannot read `/home/kirocrew/.aws`. That credential-hiding behavior intentionally takes precedence over AWS access from agent shells.
- Real credentials, SSO caches, and generated config files remain outside Git and Docker build contexts; only `*.example` templates are tracked.
- Docker Desktop bind-mount permission behavior may require the shared config file to be writable by the container user even when it was created by a root-owned helper container. This is acceptable only because that file is explicitly non-secret; it reinforces the rule that access keys and tokens must never be stored there.
