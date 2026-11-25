# Vaultwarden: ReadyStack build kit

The offline build kit for the Docker image `readystack/vaultwarden:1.37.5-CE-ubuntu24.04-r4`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [1.37.5-CE-ubuntu24.04-r4](https://github.com/readystack-dev/vaultwarden/releases/tag/1.37.5-CE-ubuntu24.04-r4)
- Image: [`docker.io/readystack/vaultwarden:1.37.5-CE-ubuntu24.04-r4`](https://hub.docker.com/r/readystack/vaultwarden/tags), manifest digest `sha256:b5649942b026845157f01132b1c7a2064381b07692e93d3b1fc2263ad31799f2`
- Product page: https://readystack.dev/products/vaultwarden
- Source and build recipe: https://readystack.dev/products/vaultwarden/recipe
- Build trail: https://readystack.dev/products/vaultwarden/trail/1.37.5-CE-ubuntu24.04-r4
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=vaultwarden

## The image

Single container. A Rust (Rocket) server binary (~40MB ELF, dynamically linked against Ubuntu 24.04's OpenSSL 3.0, package libssl3t64) with embedded SQLite statically compiled in. Serves a PREBUILT Bitwarden-compatible web vault UI from /web-vault on disk. NO external database (self-managed SQLite under /data). The image IS the complete running instance (no docker-compose, no Kubernetes, no DB sidecar).

## Who uses Vaultwarden and why

Families, small teams and self-hosters who want a password manager whose server they run themselves.

Vaultwarden is a lightweight, self-hosted password manager server. It implements another password manager's client API, so that manager's existing browser, desktop and mobile apps connect to it.

A typical use: A small office wants shared passwords out of spreadsheets. On Vaultwarden each person has a personal vault, the team shares logins through an organisation with collections, and everyone signs in with two-factor authentication from the apps they already use.

From the upstream project's own description: https://github.com/dani-garcia/vaultwarden.

## This release

- Docker Scout policy grade at release: **A** (94%), graded 2026-11-17 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - Docker Scout counts 14 packages with copyleft licences (GPL, LGPL, MPL), all of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component).
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`vaultwarden`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-11-17; the rebuilt image digest is the published one.
- Base: Ubuntu 24.04.

The current grade, measured again every day, is on https://readystack.dev/products/vaultwarden.

Vaultwarden is distributed under its upstream licence (AGPL-3.0-only); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [1.37.5-CE-ubuntu24.04-r4 release](https://github.com/readystack-dev/vaultwarden/releases/tag/1.37.5-CE-ubuntu24.04-r4): `ReadyStack-vaultwarden-1.37.5-CE-ubuntu24.04-r4.tar.gz` (1.2 GB), SHA-256 `048114320d83372b85623ba5b2e93f0778583fc2552f11a56ff029dcba345b02`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-vaultwarden-1.37.5-CE-ubuntu24.04-r4.rebuild.json.sigstore ReadyStack-vaultwarden-1.37.5-CE-ubuntu24.04-r4.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-vaultwarden-1.37.5-CE-ubuntu24.04-r4.tar.gz
cd 1.37.5-CE-ubuntu24.04-r4
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-vaultwarden-1.37.5-CE-ubuntu24.04-r4.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/vaultwarden/recipe. The complete kit is the release download. Each release is a tag here.

— ReadyStack · https://readystack.dev
