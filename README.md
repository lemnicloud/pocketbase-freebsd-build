# pocketbase-freebsd-build

[![Release workflow](https://github.com/lemnicloud/pocketbase-freebsd-build/actions/workflows/release.yml/badge.svg)](https://github.com/lemnicloud/pocketbase-freebsd-build/actions/workflows/release.yml)
[![License: BSD-3-Clause](https://img.shields.io/badge/license-BSD--3--Clause-blue.svg)](LICENSE)

A FreeBSD **amd64** build of [PocketBase](https://pocketbase.io/), published as release archives.

It is used by [angelbase](https://angelbase.ai.id), a Heroku/fly.io-style platform that runs services in FreeBSD jails, for its `pocketbase` runtime. See the [user documentation](https://angelbase.ai.id/docs/) for the platform. Anyone who needs a FreeBSD PocketBase binary can use the releases directly.

## Why this exists

PocketBase publishes release binaries for Linux, macOS and Windows, but not FreeBSD. angelbase's `pocketbase` runtime needs a pinned FreeBSD amd64 executable, so this repository builds the upstream `examples/base` command from the Go module at the release tag with `CGO_ENABLED=0`. The result is one statically linked binary with no runtime libraries.

It is one of angelbase's FreeBSD binary builds, alongside [`vaultwarden-freebsd-build`](https://github.com/lemnicloud/vaultwarden-freebsd-build), [`wkhtmltopdf-freebsd-build`](https://github.com/lemnicloud/wkhtmltopdf-freebsd-build) and [`workerd-freebsd-build`](https://github.com/lemnicloud/workerd-freebsd-build). The runtime definition lives in the [`runtimes`](https://github.com/lemnicloud/runtimes/tree/master/catalog/pocketbase) catalog.

## Artifact

Releases are tagged `v<version>` (for example `v0.42.3`). Publishing a release builds and attaches:

```text
pocketbase-v<version>-freebsd-amd64.tar.zst
pocketbase-v<version>-freebsd-amd64.tar.zst.sha256
```

The tarball's top-level directory is `pocketbase-v<version>-freebsd-amd64/` and contains:

```text
pocketbase
LICENSE.md
```

`pocketbase` is a FreeBSD x86-64 ELF, statically linked and stripped. `LICENSE.md` is PocketBase's MIT license, taken from the module at the release tag.

## Build

Build on a **FreeBSD 15.1 amd64** host with `podman` (the container base is FreeBSD, so a Linux container runtime cannot build it):

```sh
podman build --target output -o type=local,dest=./out \
  --build-arg VERSION=v0.42.3 -f Containerfile .
./out/pocketbase --version
```

The `Containerfile` uses `docker.io/freebsd/freebsd-toolchain:15.1`:

1. Downloads Go 1.27.1's FreeBSD tarball and its SHA-256 file from `dl.google.com`, verifies the checksum, and installs it under `/usr/local`.
2. Installs `git` for the module fetch.
3. Runs `CGO_ENABLED=0 go install -ldflags "-s -w"` for `ganigeorgiev.com/pocketbase/pocketbase/examples/base@${VERSION}` and renames the produced `base` command to `pocketbase`.

`VERSION` is the upstream tag. The Containerfile has a default, but the release workflow always passes the tag being released.

## Release

[Upstream releases](.github/workflows/upstream.yml) checks the latest stable upstream release every six hours. It automatically builds and publishes a newer version after FreeBSD binary and package checks pass. Failed builds retry on the next check. Existing releases with missing assets require repair. Run **Upstream releases** manually to check now, or run **Release** with a bare version to build an artifact. Select **publish** on the default branch to create a release.

Alternatively, create a GitHub release whose tag is `v<version>` (the upstream PocketBase tag) and publish it; the workflow attaches the archive and checksum. For the workflow's steps:

[`.github/workflows/release.yml`](.github/workflows/release.yml) runs on `release: published`:

1. `vmactions/freebsd-vm` boots FreeBSD 15.1 amd64 and sets up podman.
2. The Containerfile is built with `VERSION=v<tag>`, and the binary and `LICENSE.md` are packaged as `pocketbase-v<version>-freebsd-amd64.tar.zst`.
3. The tarball and its `.sha256` are uploaded to the release.

There is no `workflow_dispatch` trigger; publishing a release is the only trigger.

## Verify an artifact

```sh
sha256 -c pocketbase-v0.42.3-freebsd-amd64.tar.zst.sha256
tar -tf pocketbase-v0.42.3-freebsd-amd64.tar.zst
file pocketbase-v0.42.3-freebsd-amd64/pocketbase
```

`file` should report a FreeBSD x86-64 ELF. The binary has no dynamic dependencies beyond the FreeBSD base system.

## Use in angelbase

The catalog's [`pocketbase` runtime](https://github.com/lemnicloud/runtimes/tree/master/catalog/pocketbase) (`setup/000.sh`) downloads the release asset for the pinned `VERSION`, verifies `VERSION_SHA256`, and installs the binary as `/usr/local/bin/pocketbase`.

PocketBase needs no packages of its own: it is a child of `base-15-1-r9` and the binary is static. The `angelbase-pocketbase` entrypoint runs as UID 1000, creates `/srv/data/pb_data`, `/srv/data/pb_hooks` and `/srv/data/pb_public`, and serves on `0.0.0.0:$PORT` (default port 8090). Attach a volume at `/srv/data` when the data should outlive the cell. See the [runtime guide](https://github.com/lemnicloud/runtimes/blob/master/catalog/pocketbase/README.md) for the superuser action and password handling.

## Versions

[`update_versions.py`](https://github.com/lemnicloud/runtimes/blob/master/update_versions.py) in the runtimes repository maps the `pocketbase` runtime to this repository with tag prefix `v` and asset pattern `pocketbase-v{version}-freebsd-amd64.tar.zst`; the catalog pins both the version and the digest. The current catalog release is `v0.42.3`.

## Contributing

Issues and pull requests are welcome, for example for a build failure on a new PocketBase release. Keep changes to the Containerfile and workflow small and say how you tested them. A change to what the build produces should be explained in the pull request.

## Security

Report vulnerabilities in this repository's build files privately as described in [SECURITY.md](SECURITY.md). Vulnerabilities in PocketBase itself belong to the [upstream project](https://github.com/pocketbase/pocketbase).

## License

The build scripts and documentation in this repository are BSD-3-Clause; see [LICENSE](LICENSE).

PocketBase is MIT-licensed upstream. The release archive contains the binary and PocketBase's `LICENSE.md`; keep it with any redistribution.
