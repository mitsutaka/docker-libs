[![build](https://github.com/mitsutaka/docker-libs/actions/workflows/build.yml/badge.svg)](https://github.com/mitsutaka/docker-libs/actions/workflows/build.yml)

# docker-libs

Docker containers, published to the GitHub Container Registry.

```console
docker pull ghcr.io/mitsutaka/<name>:<tag>
```

## Images

<!-- BEGIN GENERATED IMAGE TABLE -->
| Image | Tag |
| --- | --- |
| [ipmi_exporter](https://github.com/mitsutaka/docker-libs/pkgs/container/ipmi_exporter) | `v1.10.1-44`, `latest` |
| [mbsync](https://github.com/mitsutaka/docker-libs/pkgs/container/mbsync) | `1.5.1-r1-42`, `latest` |
| [offlineimap](https://github.com/mitsutaka/docker-libs/pkgs/container/offlineimap) | `8.0.3-52`, `latest` |
| [openssh](https://github.com/mitsutaka/docker-libs/pkgs/container/openssh) | `10.3_p1-r2-25`, `latest` |
| [openvpn-client](https://github.com/mitsutaka/docker-libs/pkgs/container/openvpn-client) | `2.7.10-r0-11`, `latest` |
| [rsync](https://github.com/mitsutaka/docker-libs/pkgs/container/rsync) | `3.5.2-r1-25`, `latest` |
| [rsyncd](https://github.com/mitsutaka/docker-libs/pkgs/container/rsyncd) | `3.5.2-r1-25`, `latest` |
| [sshd](https://github.com/mitsutaka/docker-libs/pkgs/container/sshd) | `20261216-1`, `alpine` |
| [utils](https://github.com/mitsutaka/docker-libs/pkgs/container/utils) | `62`, `latest` |
| [znc](https://github.com/mitsutaka/docker-libs/pkgs/container/znc) | `1.10.3-r0-25`, `latest` |
<!-- END GENERATED IMAGE TABLE -->

The table above is generated from the `TAG` and `BRANCH` files by
`make readme`, and CI fails if it is stale — do not edit it by hand.

`debian`, `centos` and `fedora` are local development images. They have no `TAG`
file and so are never published; build them with `make build-debian`.

## Excluded images

Images listed in the [`EXCLUDE`](EXCLUDE) file are skipped by CI and by
`make build-all`. Currently `stone`, `ejabberd` and `ubuntu`; see the file for
the reasons.

```console
make excluded          # show what is skipped and why it is split
make build-stone       # build an excluded image anyway, on request
```

Deleting a line from `EXCLUDE` re-enables the image. `excluded.sh` is the only
reader of the file, so CI and the Makefile cannot disagree about what is skipped.

## How an image is defined

Each image is a directory whose files carry its metadata:

| File | Required | Purpose |
| --- | --- | --- |
| `Dockerfile` | yes | the build |
| `TAG` | to publish | version tag. an image with no `TAG` is never published |
| `BRANCH` | no | an extra floating tag, usually `latest` |
| `BUILDX_PLATFORMS` | no | platform list for this image, overriding the default |

`image_meta.sh` is the single reader of this convention; both the local build and
CI go through it. The default platform list lives in the top-level
[`PLATFORMS`](PLATFORMS) file, which is the only place it is written down.

## Releasing

CI publishes an image only when the tag named in its `TAG` file is not already
present in the registry. **Bumping `TAG` is what triggers a release** — merge
that change to `master` and the workflow builds and pushes it. Nothing else
needs to be touched, and re-running the workflow on an unchanged tree is a no-op.

The scheduled refresh checks packages installed in each published image against
the repositories for its pinned base image. When upgrades are available, it
commits unused release tags, regenerates this table, and dispatches the build
workflow. Package-focused images use the new package version as their tag;
aggregate and custom-built images receive a new image revision. This does not
track custom software fetched outside the OS package manager, such as
`ipmi_exporter`, `offlineimap3`, or `unrar`; update those versions manually.

A rebuild of the same upstream version gets a `-N` revision suffix, for example
`v1.10.1` → `v1.10.1-1` → `v1.10.1-2`.

Pull requests build every image they touch for `linux/amd64` without pushing,
whether or not `TAG` moved, so a change is validated before it merges. `make
check` (hadolint, shellcheck and the README table) runs on every push and pull
request.

## Local builds

```console
make list              # images make will build
make excluded          # images that are skipped, and why the list is split
make check             # everything CI checks: lint, shellcheck, readme-check
make updates-check     # report published images with upgradable OS packages
make updates-update    # assign unused release tags to those images
make lint              # hadolint every Dockerfile
make shellcheck        # shellcheck every script and entrypoint
make readme            # regenerate the image table in this file
make build-rsync       # build one image for the host platform
make build-all         # build all of them
make clean             # remove the buildx builder
```

`make build-*` loads the result into the local docker image store, which docker
only supports for a single platform. To exercise the full multi-platform build
that CI runs:

```console
make build-rsync LOAD=false
```

To push by hand, bypassing CI:

```console
echo "$GITHUB_TOKEN" | docker login ghcr.io -u mitsutaka --password-stdin
PUSH=true ./build.sh rsync
```

## Scripts

Every script works from any directory: each resolves the repository from its own
location rather than trusting `$PWD`.

| Script | Purpose |
| --- | --- |
| `image_meta.sh NAME` | resolve tags and platforms for one image |
| `tag_exists.sh NAME` | is this image's `TAG` already published? `0` yes, `1` no, `2` error |
| `update_tags.sh` | check published images for OS package updates and assign new tags |
| `excluded.sh` | the excluded image names, parsed from `EXCLUDE` |
| `changed_images.sh BASE [HEAD]` | image directories touched since `BASE`, for PR validation |
| `build_matrix.sh` | JSON array of images needing a build, for the CI matrix |
| `image_table.sh` | the published-image table above, as Markdown |
| `build.sh NAME` | build one image |
