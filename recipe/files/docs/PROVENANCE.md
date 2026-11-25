# Provenance — Vaultwarden (`1.37.5-CE-ubuntu24.04-r4`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/dani-garcia/vaultwarden
- Revision built: `1.37.5` (commit `6ed6921cc2b0e03b4d74189574d2a5e71c512e97`)
- Source tree: `a220a57538bb53b70b9b7242a24b96f47675c6b98b8140ea821b71b0cf1b9a0d` over 575 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-rust`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- Not compiled here, shipped as upstream's prebuilt files: the web UI in /web-vault is upstream's prebuilt release https://github.com/dani-garcia/bw_web_builds/releases/download/v2026.10.1/bw_web_v2026.10.1.tar.gz (sha256 `354de9056c87…`)
- SOURCE_DATE_EPOCH: `1794569017` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/vaultwarden:1.37.5-CE-ubuntu24.04-r4` — index digest `sha256:c17b1254ac87c93660cec6d935081019296718b0b77e6834aa9674d25ee08e9e` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:b5649942b026845157f01132b1c7a2064381b07692e93d3b1fc2263ad31799f2` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/vaultwarden:1.37.5-CE-ubuntu24.04-r4`

## Pinned inputs, and why

- 30 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 4, image digests 3, language runtimes and toolchains 1, dependency versions readystack sets 4, files the vendor stage downloads 1, pins in the kit's dockerfiles 7, readystack's build engine 6, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-vaultwarden-1.37.5-CE-ubuntu24.04-r4.trail.json`, published beside this archive and signed with the release key (`ReadyStack-vaultwarden-1.37.5-CE-ubuntu24.04-r4.trail.json.sigstore`), and readable at https://readystack.dev/products/vaultwarden/trail/1.37.5-CE-ubuntu24.04-r4.

