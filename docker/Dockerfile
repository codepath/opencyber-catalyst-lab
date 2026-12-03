# docker/Dockerfile — opencyber-catalyst-lab (CYB102 U6)
# Single-container Incident Response lab on Catalyst v0.15.7: a SQLite-backed
# single Go binary. One container, one `docker run`.
#
# Multi-arch (linux/amd64 + linux/arm64). Upstream only ever published an amd64
# container (ghcr.io/securitybrewery/catalyst:v0.15.7), but the v0.15.7 GitHub
# release ships a Linux binary for both architectures. Upstream is archived
# (v0.15.7 is the final release), so the two release tarballs and the release
# checksums file are vendored in docker/vendor/ and this file rebuilds the
# upstream image layout from them:
#   - same base (ubuntu:24.04) and same packages as upstream docker/Dockerfile
#   - `catalyst` binary at /usr/local/bin/catalyst
#   - upstream /entrypoint.sh (runs `catalyst serve --http 0.0.0.0:8080`)
#   - VOLUME /usr/local/bin/catalyst_data, EXPOSE 8080, the /health HEALTHCHECK

# --- Stage 1: pick the binary for the target architecture and verify it --------
FROM ubuntu:24.04 AS catalyst-bin
# Set by BuildKit/buildx per target platform (amd64 or arm64).
ARG TARGETARCH
COPY docker/vendor/ /vendor/
RUN set -eu; \
    arch="${TARGETARCH:-$(dpkg --print-architecture)}"; \
    case "$arch" in \
      amd64) tarball="catalyst_Linux_x86_64.tar.gz" ;; \
      arm64) tarball="catalyst_Linux_arm64.tar.gz" ;; \
      *) echo "unsupported architecture: $arch" >&2; exit 1 ;; \
    esac; \
    cd /vendor; \
    # Verify against the checksums file published with the v0.15.7 release.
    grep " ${tarball}\$" catalyst_0.15.7_checksums.txt > /tmp/expected.sha256; \
    test -s /tmp/expected.sha256; \
    sha256sum -c /tmp/expected.sha256; \
    mkdir /out; \
    tar -xzf "$tarball" -C /out catalyst LICENSE; \
    chmod 755 /out/catalyst

# --- Stage 2: the lab image (mirrors upstream docker/Dockerfile, then the lab layer) ---
FROM ubuntu:24.04

# Link this image to its source repo so GHCR associates the package with it.
LABEL org.opencontainers.image.source="https://github.com/codepath/opencyber-catalyst-lab"

RUN apt-get update \
    && apt-get install -y curl python3 python3-pip python3-venv \
    && rm -rf /var/lib/apt/lists/*

COPY --from=catalyst-bin /out/catalyst /usr/local/bin/catalyst
# Catalyst is AGPL-3.0; ship its license next to the binary we redistribute.
COPY --from=catalyst-bin /out/LICENSE /usr/share/doc/catalyst/LICENSE

VOLUME /usr/local/bin/catalyst_data

HEALTHCHECK --interval=5s --timeout=3s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1

# Upstream's entrypoint, unmodified (v0.15.7 docker/entrypoint.sh).
COPY --chmod=755 docker/vendor/upstream-entrypoint.sh /entrypoint.sh

# IMPORTANT (verified 2026-07-24): the catalyst binary resolves its data directory RELATIVE to the
# current working directory (it writes `catalyst_data/data.db`, NOT an absolute path). The upstream
# image leaves WORKDIR unset (= "/"), so data would land in /catalyst_data — which is NOT the
# declared VOLUME (/usr/local/bin/catalyst_data). Setting WORKDIR to /usr/local/bin makes the
# CWD-relative `catalyst_data` resolve to the declared VOLUME, so a `-v catalyst-lab-data:/usr/local/bin/catalyst_data`
# mount actually persists incident data (and the seeded admin). This applies to BOTH `admin create`
# and `serve`, so both must share the same WORKDIR.
WORKDIR /usr/local/bin

# Add an unprivileged 'student' shell user. Catalyst work happens in the browser; the
# entrypoint drops the student into this shell (consistent with the other OpenCyber labs)
# and exiting it shuts the lab down. The server itself runs in the background as root.
RUN useradd -m -s /bin/bash student

# CodePath wrapper: print a banner, seed a known lab admin on first run, start the server
# in the background, then drop the student into an interactive shell (exit = stop the lab).
COPY --chmod=755 docker/entrypoint.sh /usr/local/bin/cp-entrypoint.sh

EXPOSE 8080
# Upstream's default command, kept for parity (the ENTRYPOINT below ignores it).
CMD ["/entrypoint.sh"]
ENTRYPOINT ["/usr/local/bin/cp-entrypoint.sh"]
