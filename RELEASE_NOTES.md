# Vaultwarden 1.37.5 — ReadyStack release `1.37.5-CE-ubuntu24.04-r7`

Generated 2026-12-04 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/vaultwarden:1.37.5-CE-ubuntu24.04-r7` (linux/amd64). Index digest `sha256:3cab1de468df77b1e4cdc2fc1460cb4a713ce7bb2646216b78519763c04ef976` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:8e4d7be504044f3772cfac6b45c0ca0bbd27728767653721dc83155b46d83aa0` [`TARGET_DIGEST.txt`].
- **Upstream:** Vaultwarden 1.37.5 built from source at `1.37.5` of https://github.com/dani-garcia/vaultwarden (the web UI in /web-vault is upstream's prebuilt release https://github.com/dani-garcia/bw_web_builds/releases/download/v2026.10.1/bw_web_v2026.10.1.tar.gz (sha256 `354de9056c87…`)) — upstream notes: https://github.com/dani-garcia/vaultwarden/releases/tag/1.37.5 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `vaultwarden`.
- **Build:** `source-rebuild-rust`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `1.37.5-CE-ubuntu24.04-r6`.

## What changed in this release

- Upstream version unchanged (1.37.5); ReadyStack rebuild.
- Vaultwarden 1.37.5 is unchanged from the release this supersedes (1.37.5-CE-ubuntu24.04-r6); this release rebuilds it. Changes: libssl3t64 moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1); openssl moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1). Settings, ports and data volumes are those of 1.37.5-CE-ubuntu24.04-r6: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-04)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `vaultwarden` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/vaultwarden:1.37.5-CE-ubuntu24.04-r7` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Anyone who can reach the server can create an account until you turn sign-ups off: add -e SIGNUPS_ALLOWED=false on a server whose admin page has never been saved; once the admin page has been saved, that variable is ignored, so switch off Allow new signups in the admin page's General settings and press Save.
- **Before exposing this service:** Serve the web vault over HTTPS: browsers refuse its cryptography on plain HTTP except on localhost.
- **Before exposing this service:** If you enable /admin, set ADMIN_TOKEN to an Argon2 hash from `vaultwarden hash`, not a plain-text token.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:8e4d7be504044f3772cfac6b45c0ca0bbd27728767653721dc83155b46d83aa0`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 5 of 5 use cases passed (5 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **medium** (upstream): Open self-registration by default [`RSD-vaultwarden-1f727b03ef`]

## Defects fixed

- 23 problems found before release and fixed before it shipped (23 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/vaultwarden:1.37.5-CE-ubuntu24.04-r7
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

