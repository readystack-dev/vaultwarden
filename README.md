# Vaultwarden: ReadyStack build kit

The offline build kit for the Docker image `readystack/vaultwarden:1.37.5-CE-ubuntu24.04-r4`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [1.37.5-CE-ubuntu24.04-r4](https://github.com/readystack-dev/vaultwarden/releases/tag/1.37.5-CE-ubuntu24.04-r4)
- Image: [`docker.io/readystack/vaultwarden:1.37.5-CE-ubuntu24.04-r4`](https://hub.docker.com/r/readystack/vaultwarden/tags), manifest digest `sha256:b5649942b026845157f01132b1c7a2064381b07692e93d3b1fc2263ad31799f2`
- Product page: https://readystack.dev/products/vaultwarden
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=vaultwarden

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
