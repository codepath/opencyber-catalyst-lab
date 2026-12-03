# Third-party software vendored in this directory

These files are vendored so the lab image can be built for both `amd64` and
`arm64` without a network connection at build time. The build verifies each
archive against the official release checksums before using it.

## Catalyst

- **Version:** v0.15.7 — the final upstream release (the project is archived).
- **Source:** https://github.com/SecurityBrewery/catalyst/tree/v0.15.7
- **License:** GNU Affero General Public License v3.0 (AGPL-3.0). The full text is
  in [`LICENSE-catalyst`](./LICENSE-catalyst) and ships inside the image at
  `/usr/share/doc/catalyst/LICENSE`.
- **Modifications:** none. The official release binaries are vendored and run
  unmodified.

## Files

- `catalyst_Linux_x86_64.tar.gz`, `catalyst_Linux_arm64.tar.gz` — the official
  v0.15.7 release archives. Each contains the `catalyst` binary, its `LICENSE`,
  and a `README.md`.
- `catalyst_0.15.7_checksums.txt` — the official release checksums file. The
  Dockerfile checks each archive against it (`sha256sum -c`).
- `LICENSE-catalyst` — the AGPL-3.0 license text, extracted from the release so
  it is readable without unpacking an archive.
- `upstream-entrypoint.sh` — upstream's v0.15.7 `docker/entrypoint.sh`, unmodified.
