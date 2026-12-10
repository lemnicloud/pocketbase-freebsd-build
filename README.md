# pocketbase-freebsd-build

A FreeBSD **amd64** build of [PocketBase](https://pocketbase.io/) for the **angelcloud** runtime catalog.

## Why this exists

PocketBase publishes release binaries for Linux, macOS and Windows, but not FreeBSD. angelcloud's `pocketbase` runtime needs a pinned FreeBSD amd64 executable, so this repository builds the upstream `examples/base` command from the Go module at the release tag with `CGO_ENABLED=0`. The result is one statically linked binary with no runtime libraries.

It is part of the [angelcloud](../docs/architecture.md) build family, alongside the catalog's other FreeBSD binary builds. The runtime definition lives in [`../runtimes/catalog/pocketbase`](../runtimes/catalog/pocketbase).

## Artifact

Releases are tagged `v<version>` (for example `v0.42.3`). Publishing a release builds and attaches:

```text
pocketbase-v<version>-freebsd-amd64.tar.zst
pocketbase-v<version>-freebsd-amd64.tar.zst.sha256
```

The tarball's top-level directory is `pocketbase-v<version>-freebsd-amd64/` and contains one file:

```text
pocketbase
```

It is a FreeBSD x86-64 ELF, statically linked and stripped.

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

## Release workflow

[`.github/workflows/release.yml`](.github/workflows/release.yml) runs on `release: published`:

1. `vmactions/freebsd-vm` boots FreeBSD 15.1 amd64 and sets up podman.
2. The Containerfile is built with `VERSION=v<tag>` and the output is packaged as `pocketbase-v<version>-freebsd-amd64.tar.zst`. GNU tar on the FreeBSD runner creates the archive; the workflow avoids macOS metadata.
3. The tarball and its `.sha256` are uploaded to the release.

There is no `workflow_dispatch` input; publishing a release is the trigger.

## Verify an artifact

```sh
sha256 -c pocketbase-v0.42.3-freebsd-amd64.tar.zst.sha256
tar -tf pocketbase-v0.42.3-freebsd-amd64.tar.zst
file pocketbase-v0.42.3-freebsd-amd64/pocketbase
```

`file` should report a FreeBSD x86-64 ELF. The binary has no dynamic dependencies beyond the FreeBSD base system.

## Runtime use

The catalog's `runtimes/catalog/pocketbase/setup/000.sh` downloads the release asset for the pinned `VERSION`, verifies `VERSION_SHA256`, and installs the binary as `/usr/local/bin/pocketbase`.

PocketBase needs no packages of its own: it is a child of `base-15-1-r9` and the binary is static. The `angelbase-pocketbase` entrypoint runs as UID 1000, creates `/srv/data/pb_data`, `/srv/data/pb_hooks` and `/srv/data/pb_public`, and serves on `0.0.0.0:$PORT` (default port 8090). Attach a volume at `/srv/data` when the data should outlive the cell. See [`../runtimes/catalog/pocketbase/README.md`](../runtimes/catalog/pocketbase/README.md) for the superuser action and password handling.

## Versions

[`runtimes/update_versions.py`](../runtimes/update_versions.py) maps the `pocketbase` runtime to this repository with tag prefix `v` and asset pattern `pocketbase-v{version}-freebsd-amd64.tar.zst`; the catalog pins both the version and the digest. The current catalog release is `v0.42.3`.

## License

The build scripts and documentation in this repository are BSD-3-Clause; see [LICENSE](LICENSE).

PocketBase is MIT-licensed upstream. The tarball contains the binary only; keep the upstream license with any redistribution.
