# QuestarrNG for Unraid

<p align="center">
  <a href="https://github.com/snapetech-org/QuestarrNG/releases/latest"><img src="https://img.shields.io/github/v/release/snapetech-org/QuestarrNG?sort=date&amp;label=QuestarrNG&amp;color=007ec6" alt="QuestarrNG application release"></a>
  <a href="https://github.com/orgs/snapetech-org/packages/container/package/questarrng"><img src="https://img.shields.io/badge/docker-questarrng-007ec6?logo=docker&amp;logoColor=white" alt="docker questarrng"></a>
  <a href="templates/questarrng.xml"><img src="https://img.shields.io/badge/Unraid-template-eb6036?logo=unraid&amp;logoColor=white" alt="Unraid template"></a>
  <br>
  <a href="ca_profile.xml"><img src="https://img.shields.io/badge/CA-profile-6949b8" alt="CA profile"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-de5a32" alt="license GPL-3.0"></a>
  <a href="https://github.com/snapetech-org/QuestarrNG/issues"><img src="https://img.shields.io/badge/support-issues-5865f2?logo=github&amp;logoColor=white" alt="support issues"></a>
</p>

This repository contains QuestarrNG's standalone Unraid Community Applications
profile and Docker template. Application source, releases, and GHCR images are
maintained in [QuestarrNG](https://github.com/snapetech-org/QuestarrNG).

QuestarrNG is a standalone PC game discovery and acquisition manager. It
supports IGDB metadata, download clients, and optional SeerrNG integration.

[Install](#manual-installation) · [Docker template](templates/questarrng.xml) · [Profile](ca_profile.xml) · [Submit changes](#submit-to-community-applications) · [Support](#source-and-support)

Installing on your own server? Review the container image, host directories and port mapping in the template before applying it in Unraid. For changes to the catalog entry, validate the application profile and XML together.

## Manual installation

Use the [QuestarrNG template XML](templates/questarrng.xml) with Unraid's Docker
template workflow. It installs `ghcr.io/snapetech-org/questarrng:latest`, which
tracks the latest stable release, and configures persistent appdata, a game
library, and downloads.

- Web UI: port `5000`
- Appdata: `/mnt/user/appdata/questarrng` mapped to `/app/data`
- Game library: `/mnt/user/media/games` mapped to `/data`
- Downloads: `/mnt/user/downloads` mapped to `/downloads`
- Default file ownership: `PUID=99`, `PGID=100`

Set the mapped paths and ownership to match your Unraid shares. Complete the
first-run account setup and configure IGDB credentials in QuestarrNG settings.
For downloads, make sure the configured client and QuestarrNG can see the same
paths; add a path mapping in QuestarrNG when the client reports a different
download directory. SeerrNG integration is optional.

## Submit to Community Applications

Submit this repository URL in the [Unraid Community Apps portal](https://ca.unraid.net/submit):

`https://github.com/snapetech-org/questarrng-unraid`

The template and repository profile are kept here so the portal scans only
Unraid package files, rather than unrelated XML files in the application
source. Run Validate and Scan in the portal before submitting.

## Source and support

- [QuestarrNG application source and documentation](https://github.com/snapetech-org/QuestarrNG)
- [QuestarrNG package and integration support](https://github.com/snapetech-org/QuestarrNG/issues)

This template repository is distributed under GPLv3; see [LICENSE](LICENSE).

## Local security scanning

Run `./scripts/security-scan-local.sh` to check whether Semgrep or Trivy applies to this repository; both skip the current documentation/package-only content. See [security-scanning.md](docs/security-scanning.md).
