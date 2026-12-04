# GENERATED L-009 hermetic Rust build (--network=none, SBOM+SLSA-attestation-producing).
# Pinned bases from BASE_IMAGE_DIGESTS.lock; vendored Cargo tree + web-vault + debs from Dockerfile.vendor.
# The upstream Rust toolchain (rustup's portable x86_64-unknown-linux-gnu dist) from the pinned official
# image; the build stage below is ubuntu:24.04 and links against that distro's own libraries.
FROM rust:1.99.1-bookworm@sha256:e6f2cff35d0f309acf8433b4f05878ed77092602c5065cc81801177da0bb3a9c AS rusttoolchain
FROM ubuntu:24.04@sha256:261d8cb462e9e7dba34577fd5e443220b1d9cc650157958bbab4523a5c5124e2 AS build_vaultwarden
# build-stage tools (strategy.build_packages) installed offline from the
# vendored deb closure — build.rs helpers like protoc live here.
RUN --mount=type=bind,source=vendored/build-debs,target=/tmp/bdebs \
    set --; for f in /tmp/bdebs/*.deb; do [ -e "$f" ] && set -- "$@" "$f"; done; \
    for pass in 1 2 3 4 5; do [ $# -eq 0 ] || dpkg -i --skip-same-version "$@" >/dev/null 2>&1 && break; done; \
    dpkg --configure -a && bad= && for d in "$@"; do p=$(dpkg-deb -f "$d" Package) v=$(dpkg-deb -f "$d" Version); \
      case "$(dpkg-query -W -f='${Version} ${db:Status-Abbrev}' "$p" 2>/dev/null)" in "$v ii"*) ;; *) bad="$bad $p=$v" ;; esac; done && \
    { [ -z "$bad" ] || { echo "vendored debs not installed at their vendored version:$bad" >&2; false; }; }
COPY --from=rusttoolchain /usr/local/rustup /usr/local/rustup
COPY --from=rusttoolchain /usr/local/cargo /usr/local/cargo
WORKDIR /src
COPY vendored/vaultwarden-src/ .
ENV CARGO_NET_OFFLINE=true CARGO_HOME=/usr/local/cargo RUSTUP_TOOLCHAIN=1.99.1 RUSTUP_HOME=/usr/local/rustup PATH=/usr/local/cargo/bin:${PATH}
ENV VW_VERSION=1.37.5
ARG SOURCE_DATE_EPOCH=1796332978
ENV SOURCE_DATE_EPOCH=${SOURCE_DATE_EPOCH}
RUN cargo build --release --offline --locked --features "sqlite" --bin vaultwarden && \
    cp target/release/vaultwarden /vaultwarden && /vaultwarden --version && \
    { readelf -lW /vaultwarden | sed -n 's/.*Requesting program interpreter: \(.*\)]$/\1/p'; readelf -dW /vaultwarden | sed -n 's/.*Shared library: \[\(.*\)\]$/\1/p'; } > /vaultwarden.needs
# rs-probe: the HEALTHCHECK helper (standard library only, from the kit's rs-probe.go)
FROM golang:1.27.3-bookworm@sha256:972b4110ba0f47539a975c31e52c64765e1ff19f2d74469ae4a595c6676e80a5 AS build_rs_probe
WORKDIR /probe
COPY rs-probe.go main.go
COPY rs-probe.mod go.mod
ENV CGO_ENABLED=0 GOTOOLCHAIN=local GOFLAGS="-buildvcs=false" GOPROXY=off SOURCE_DATE_EPOCH=1796332978
RUN go build -trimpath -ldflags='-s -w' -o /rs-probe .
# the chiselled rootfs (vendored/chisel, cut by Dockerfile.vendor), the service user, the binaries
FROM ubuntu:24.04@sha256:261d8cb462e9e7dba34577fd5e443220b1d9cc650157958bbab4523a5c5124e2 AS rootfs
ARG SOURCE_DATE_EPOCH=1796332978
ADD vendored/chisel/rootfs.tar /rootfs/
RUN printf 'vaultwarden:x:999:999::/data:/bin/sh\n' >> /rootfs/etc/passwd && printf 'vaultwarden:x:999:\n' >> /rootfs/etc/group && \
    mkdir -p /rootfs/data /rootfs/web-vault && chown -R 999:999 /rootfs/data /rootfs/web-vault
COPY --from=build_vaultwarden /vaultwarden /rootfs/usr/bin/vaultwarden
COPY --from=build_vaultwarden /vaultwarden.needs /tmp/needs/vaultwarden
COPY --from=build_rs_probe /rs-probe /rootfs/usr/local/bin/rs-probe
COPY vendored/web-vault/ /rootfs/web-vault/
RUN chmod 755 /rootfs/usr/bin/vaultwarden /rootfs/usr/local/bin/rs-probe && \
    chown -R 999:999 /rootfs/web-vault
RUN --mount=type=bind,source=vendored/chisel,target=/chisel set -eu; \
    for n in /tmp/needs/*; do while read -r lib; do [ -n "$lib" ] || continue; \
      case "$lib" in /*) [ -e "/rootfs$lib" ] ;; *) [ -n "$(find /rootfs/usr/lib /rootfs/usr/lib64 -name "$lib" 2>/dev/null | head -1)" ] ;; esac || \
      { echo "$(basename "$n") needs $lib, which the chiselled rootfs does not have: add its slice to runtime_base.slices" >&2; exit 1; }; \
    done < "$n"; done; rm -rf /tmp/needs; \
    [ -e /rootfs/etc/os-release ] || { echo "no /etc/os-release: base-files_release-info is missing" >&2; exit 1; }; \
    [ "$(grep -c '^Package: ' /rootfs/var/lib/dpkg/status)" = "$(wc -l < /chisel/packages.tsv)" ] || \
      { echo "/var/lib/dpkg/status does not list every package of vendored/chisel/packages.tsv" >&2; exit 1; }; \
    rm -rf /rootfs/var/log/dpkg.log /rootfs/var/log/alternatives.log /rootfs/var/log/apt /rootfs/var/cache/ldconfig/aux-cache /rootfs/var/cache/fontconfig
FROM scratch
ARG SOURCE_DATE_EPOCH=1796332978
COPY --from=rootfs /rootfs/ /
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin ROCKET_PROFILE=release ROCKET_ADDRESS=0.0.0.0 ROCKET_PORT=8080 PORT=8080 DATA_FOLDER=/data DATABASE_URL=sqlite:///data/db.sqlite3 WEB_VAULT_FOLDER=/web-vault WEB_VAULT_ENABLED=true
LABEL org.opencontainers.image.licenses="AGPL-3.0-only"
LABEL org.opencontainers.image.title="Vaultwarden"
LABEL org.opencontainers.image.source="https://github.com/readystack-dev/vaultwarden"
LABEL com.readystack.license.disclosure="This image includes Vaultwarden (https://github.com/dani-garcia/vaultwarden), licensed under AGPL-3.0-only. No modifications have been made to the Vaultwarden source code: the build compiles upstream's tree unchanged, so the upstream tag is its complete corresponding source. The image also bundles the prebuilt Bitwarden-compatible web vault from dani-garcia/bw_web_builds v2026.10.1, licensed under GPL-3.0-only (unmodified; source available at https://github.com/dani-garcia/bw_web_builds/releases/tag/v2026.10.1). Operating-system packages come from Ubuntu's archive, unmodified. ReadyStack license holders may request the build recipe via contact@readystack.dev."
LABEL org.opencontainers.image.description="Vaultwarden provides a self-hosted password manager compatible with Bitwarden clients, allowing you to securely store and sync credentials across devices. It eliminates vendor lock-in by running entirely on your own infrastructure with no external database dependencies."
LABEL org.opencontainers.image.version="1.37.5-CE-ubuntu24.04-r7"
LABEL org.opencontainers.image.revision="6ed6921cc2b0e03b4d74189574d2a5e71c512e97"
LABEL readystack.upstream.source="https://github.com/dani-garcia/vaultwarden"
LABEL org.opencontainers.image.url="https://readystack.dev/products/vaultwarden"
LABEL org.opencontainers.image.documentation="https://github.com/readystack-dev/vaultwarden#readme"
LABEL org.opencontainers.image.authors="ReadyStack <contact@readystack.dev>"
LABEL org.opencontainers.image.vendor="ReadyStack.dev"
HEALTHCHECK --interval=30s --timeout=10s --start-period=10s \
  CMD /usr/local/bin/rs-probe http://127.0.0.1:8080/alive || exit 1
USER vaultwarden
EXPOSE 8080
ENTRYPOINT ["/usr/bin/vaultwarden"]
