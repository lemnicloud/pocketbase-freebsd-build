# pocketbase-freebsd-build

FreeBSD **amd64** build of [PocketBase](https://pocketbase.io/) for the angelbase runtime
catalog.

## Why this exists

PocketBase publishes release binaries for Linux, macOS and Windows, but not FreeBSD. The
angelbase catalog needs a pinned FreeBSD amd64 executable, so this repository builds the
`examples/base` PocketBase command from the upstream Go module at the release tag with
`CGO_ENABLED=0`. The result is one statically linked binary with no runtime libraries.

## Artifact

Releases are tagged `v<version>` (for example `v0.42.3`). Publishing a release builds and
attaches:

```
pocketbase-v<version>-freebsd-amd64.tar.zst
pocketbase-v<version>-freebsd-amd64.tar.zst.sha256
```

The tarball's top-level directory is `pocketbase-v<version>-freebsd-amd64/` and contains one
file:

```
pocketbase
```

It is a FreeBSD x86-64 ELF, statically linked and stripped.

## Build

```sh
podman build --target output -o type=local,dest=./out \
  --build-arg VERSION=v0.42.3 -f Containerfile .
```

The Containerfile uses `docker.io/freebsd/freebsd-toolchain:15.1`:

1. Downloads Go 1.27.1's FreeBSD tarball and its SHA-256 file from `dl.google.com`, verifies
   the checksum, and installs it under `/usr/local`.
2. Installs `git` for the module fetch.
3. Runs `CGO_ENABLED=0 go install -ldflags "-s -w"` for
   `ganigeorgiev.com/pocketbase/pocketbase/examples/base@${VERSION}` and renames the produced
   `base` command to `pocketbase`.

The `VERSION` build argument is the upstream tag. The Containerfile has a default, but the
release workflow always passes the tag being released.

## Release workflow

`.github/workflows/release.yml` runs on `release: published`:

- `vmactions/freebsd-vm` boots FreeBSD 15.1 amd64 and sets up podman.
- The Containerfile is built with `VERSION=v<tag>` and the output is packaged as
  `pocketbase-v<version>-freebsd-amd64.tar.zst`.
- The tarball and its `.sha256` are uploaded to the release.

There is no `workflow_dispatch` input; publishing a release is the trigger.

## Runtime use

The angelbase catalog's `runtimes/catalog/pocketbase/setup/000.sh` downloads
`https://github.com/lemnicloud/pocketbase-freebsd-build/releases/download/v${VERSION}/<asset>`,
verifies `VERSION_SHA256`, and installs the binary as `/usr/local/bin/pocketbase`.

PocketBase needs no packages of its own: it is a child of `base-15-1-r9` and the binary is
static. The `angelbase-pocketbase` entrypoint runs as uid 1000, creates `/srv/data/pb_data`,
`/srv/data/pb_hooks` and `/srv/data/pb_public`, and serves on `0.0.0.0:$PORT`. Attach a
volume at `/srv/data` when the data should outlive the cell. The catalog README covers the
superuser Actions operation and the password handling.

## Versions

`runtimes/update_versions.py` maps the `pocketbase` runtime to this repository with tag
prefix `v` and asset pattern `pocketbase-v{version}-freebsd-amd64.tar.zst`; the catalog pins
both the version and the digest. The current release is `v0.42.3`.

PocketBase is MIT-licensed upstream; the tarball contains the binary only.
