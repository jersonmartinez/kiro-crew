# ADR-015: Follow the Amazon Linux 2023 Runtime

## Status
Accepted

## Context

KiroCrew's current official container image is based on Amazon Linux 2023 rather than Debian. The downstream runtime image previously assumed `apt-get`, Debian package names, and Debian's Python `site-packages` layout. Reusing that recipe fails before the runtime patch stage.

Amazon Linux 2023 provides the Chromium runtime libraries and OpenSSH client under RPM package names, and Google publishes a Yum repository for the Google Cloud CLI, kubectl, and the GKE auth plugin. Amazon Linux 2023 does not provide a supported LibreOffice package in its enabled repositories, and the official upstream image does not include a general-purpose FFmpeg CLI. KiroCrew has its own digest-verified FFmpeg audio-decoder flow for local transcription.

## Decision

Follow the official upstream operating-system migration. Build the runtime with `dnf`, use Amazon Linux 2023 package names, install Google Cloud tooling from Google's Yum repository, and resolve KiroCrew Python files under `/usr/lib/python3.12/site-packages`.

Do not paper over the distribution gap by mixing in another distribution's repositories or installing LibreOffice interactively in containers. Leave LibreOffice and the general-purpose FFmpeg CLI out of the shared image until there is a maintained, reproducible installation path appropriate for Amazon Linux 2023.

## Alternatives Considered

### Keep the old Debian-based upstream image

Rejected: it would freeze the project on an old KiroCrew release and prevent security and product fixes from upstream.

### Mix Debian, Ubuntu, Rocky Linux, or Fedora repositories into Amazon Linux 2023

Rejected: cross-distribution package mixing makes the runtime harder to reproduce and audit, and can create undefined dependency behavior.

### Vendor a manually downloaded LibreOffice or full FFmpeg build

Rejected for now: it adds a large third-party artifact and a separate security-update obligation. This can be reconsidered in a dedicated change with a pinned, verified, maintained update mechanism.

## Consequences

- The runtime can follow current official KiroCrew images.
- `gcloud`, `kubectl`, `gke-gcloud-auth-plugin`, and `ssh` remain available in both instances.
- Chromium runtime library support is preserved.
- LibreOffice-dependent PPTX thumbnails/PDF previews are unavailable until a supportable installation path exists.
- A general-purpose `ffmpeg` command is unavailable; KiroCrew's pinned audio-decoder flow remains the supported transcription mechanism.
- Future upstream image updates must be validated for operating-system and install-layout changes rather than assuming Debian.
