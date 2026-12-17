# Cloud providers

[English](README.md) · [Español](README.es.md)

This directory keeps cloud-provider bootstrap material separate from project code and runtime images.

## Layout

```text
cloud-providers/
└── aws/
    ├── README.md              # AWS setup and operations guide
    ├── README.es.md           # Guía de AWS en español
    └── .aws/
        ├── config.example     # Non-secret AWS CLI config template
        └── credentials.example # Credential format reference only
```

## Security model

- Templates may contain regions, output formats, profile names, and commented examples.
- Do not commit access keys, secret keys, session tokens, SSO cache entries, or account-specific private data.
- Generated AWS files under `cloud-providers/aws/.aws/` are ignored by Git and Docker build contexts, except the two `*.example` templates.
- Runtime credentials are instance-local: Kiro A and Kiro B write secrets to their own persistent home volumes, not to this repository directory.
- The shared AWS config mount is for non-secret CLI configuration only.

See [aws/README.md](aws/README.md) for setup, Dockerized Make commands, profiles, SSO, and troubleshooting.
