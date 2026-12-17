# KiroCrew Documentation

English is the default and canonical documentation language. Spanish translations are maintained in parallel and should be updated in the same change when behavior, security, or operational guidance changes.

## Start here

- [English documentation and operations guide](en/README.md)
- [Documentación y guía de operaciones en español](es/README.md)

## Topics

- [English security guide](en/security.md)
- [Guía de seguridad en español](es/security.md)
- [English architecture decision records](en/decisions/)
- [Registros de decisiones en español](es/decisions/)
- [Interactive architecture diagrams](architecture/)
- [Engineering budgets](operations/budgets.md)
- [Project security policy](../SECURITY.md) · [Security operations guide](en/security.md)
- [SSH and GCP IAP operations](en/README.md#ssh-and-gcp-iap) · [Operaciones SSH e IAP de GCP](es/README.md#ssh-e-iap-de-gcp)
- [AWS CLI setup](../cloud-providers/aws/README.md) · [Configuración de AWS CLI](../cloud-providers/aws/README.es.md)

## Documentation rules

- Keep product names, commands, paths, environment variables, service names, and technical identifiers unchanged across languages.
- Treat `docs/en/` as the canonical English source and `docs/es/` as its maintained translation.
- Do not include credentials, tokens, private paths, or environment-specific project names in documentation or generated artifacts.
- Record significant security and architecture decisions as sequential ADRs in both language trees.
- The English and Spanish decision trees currently contain ADR-001 through ADR-016.
- Generated browser evidence is intentionally ignored; keep Archify source JSON in `architecture/source/`, generated HTML in `architecture/html/`, and user-facing SVGs in `assets/`.
