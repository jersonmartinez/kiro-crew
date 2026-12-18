# AWS CLI for KiroCrew

[English](README.md) · [Español](README.es.md)

The KiroCrew runtime image includes AWS CLI v2. The repository also provides a structured `.aws` template directory so every user can bootstrap non-secret configuration without editing Compose files.

## How the pieces fit together

```text
cloud-providers/aws/.aws/config.example
  -> copied by `make aws-init` to cloud-providers/aws/.aws/config (ignored)
  -> mounted into both instances as /opt/cloud-providers/aws/.aws/config

aws configure / aws sso login inside kiro-a or kiro-b
  -> secrets and token cache stay in that instance's persistent home volume
```

Compose sets these paths in both instances:

- `AWS_CONFIG_FILE=/opt/cloud-providers/aws/.aws/config` — shared, non-secret CLI configuration.
- `AWS_SHARED_CREDENTIALS_FILE=/home/kirocrew/.aws/credentials` — per-instance secrets inside `kiro-a-home` or `kiro-b-home`.

This split lets operators maintain reusable profiles in the repository checkout while keeping access keys and SSO cache data out of Git and isolated per instance.

## First-time setup

Initialize the local ignored config file:

```bash
make aws-init
```

Or, without Make installed on the host, use the Dockerized Make helper:

```bash
docker compose --profile tools run --rm make aws-init
```

Edit `cloud-providers/aws/.aws/config` if you need named profiles, roles, or IAM Identity Center settings. The file is ignored by Git. Do not put secret access keys there.

## Configure credentials

For long-lived IAM user credentials, run the interactive AWS CLI flow in the instance that should own those credentials:

```bash
make aws-configure INSTANCE=kiro-a
make aws-configure INSTANCE=kiro-b
```

Docker-only equivalent:

```bash
docker compose --profile tools run --rm make aws-configure INSTANCE=kiro-a
docker compose --profile tools run --rm make aws-configure INSTANCE=kiro-b
```

`aws configure` writes access keys to `/home/kirocrew/.aws/credentials` in the selected instance volume. Region and output values are written to the shared non-secret config file.

## Multiple AWS accounts

Use named profiles. Uncomment or adapt the examples in `cloud-providers/aws/.aws/config`, then configure credentials per profile:

```bash
make aws-configure INSTANCE=kiro-a AWS_PROFILE=example-readonly
make aws-test INSTANCE=kiro-a AWS_PROFILE=example-readonly
```

Docker-only equivalent:

```bash
docker compose --profile tools run --rm make aws-configure INSTANCE=kiro-a AWS_PROFILE=example-readonly
docker compose --profile tools run --rm make aws-test INSTANCE=kiro-a AWS_PROFILE=example-readonly
```

Use least-privilege IAM policies. A profile intended for read-only discovery should not carry write permissions.

## IAM Identity Center (SSO)

Adapt the commented `example-sso` profile in `cloud-providers/aws/.aws/config`, then run:

```bash
make aws-sso-login INSTANCE=kiro-a AWS_PROFILE=example-sso
make aws-test INSTANCE=kiro-a AWS_PROFILE=example-sso
```

Docker-only equivalent:

```bash
docker compose --profile tools run --rm make aws-sso-login INSTANCE=kiro-a AWS_PROFILE=example-sso
docker compose --profile tools run --rm make aws-test INSTANCE=kiro-a AWS_PROFILE=example-sso
```

SSO token cache files are written under `/home/kirocrew/.aws/sso/cache` in the selected instance volume. They are not stored in the repository.

## Verification

`make aws-test` verifies:

1. `aws --version` is available in the runtime image.
2. `aws configure list` can read the active CLI configuration.
3. `aws sts get-caller-identity` succeeds with the selected profile.

The STS call is expected to fail until valid credentials or an SSO session exist. That failure is useful: it confirms whether the instance is actually authenticated.

Examples:

```bash
make aws-test INSTANCE=kiro-a
make aws-test INSTANCE=kiro-b AWS_PROFILE=example-readonly
```

## Troubleshooting

### `Permission denied` while writing `/opt/cloud-providers/aws/.aws/config`

Docker Desktop can create bind-mounted files as root-owned when `aws-init` itself runs inside the Dockerized Make container. Rerun the initializer after pulling this change:

```bash
docker compose --profile tools run --rm make aws-init
```

The initializer preserves the existing config content and normalizes it so the runtime user can write it. This is another reason the shared config file must never contain secrets.

## Important security notes

- `cloud-providers/aws/.aws/credentials.example` is a format reference only; it is not used at runtime.
- Never commit real credentials or SSO cache data. Generated files under `cloud-providers/aws/.aws/` are ignored, except `config.example` and `credentials.example`.
- Kiro A and Kiro B do not share AWS secret material because each has a separate persistent home volume.
- If `KIROCREW_SANDBOX_MIN_LEVEL=strict` is enabled, agent subprocesses cannot read `/home/kirocrew/.aws`; this is intentional credential isolation. See ADR-014 and ADR-016 before combining strict mode with AWS-dependent agents.
- Anyone who can run commands or prompts in an instance can use that instance's AWS credentials. Use least-privilege roles and prefer short-lived SSO credentials where possible.
