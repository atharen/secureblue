# server-main — unofficial Secureblue IoT derivative

An AMD64 headless host for rootless Podman. The OS is the **published** Secureblue IoT image plus the delta below; this is not a Secureblue release, kernel build or source fork. No target registry, tailnet or machine identity is preselected. **Build and boot not validated yet.** See [evidence and release gates](docs/validation.md) before installing anything.

## Base and delta

[`base.lock.json`](base.lock.json) locks the signed `ghcr.io/secureblue/iot-main-hardened:latest` index **and** its independently signed `linux/amd64` child. `latest` on upstream `live` is discovery, not our release channel. Verified base: Fedora IoT `45.20261127.0`, source [353366bb](https://github.com/secureblue/secureblue/tree/353366bb6d031e66fc565b0b101a8a069f32fcdb). See the [inspection record](docs/validation.md) for how these were established.

* Install native `tailscale` from its stable RPM repo (disabled for ordinary transactions; package and repodata signature checks, base-provided pinned key), `nano`, `restic`, `btrfs-progs`, `smartmontools`, `ethtool`, `bind-utils`, `ripgrep`, `btop` from Fedora. No host layering or blanket upgrade. Reuse Podman, `crun`, `tmux`, `jq`, `nvme-cli`, `cryptsetup`, `xfsprogs`, Polkit, `run0` and `run0edit`. Set login-shell editor defaults without overriding personal settings. `run0edit FILE` edits an unprivileged temporary copy; its actual editor.conf is comment-only, so `VISUAL`/`EDITOR` apply. `run0edit --editor /usr/bin/nano FILE` is explicit.
* IoT already omits Brew. Remove only the inherited `moby-engine` and its rootless extras via dependency-checked RPM erase; retain CLI (Distrobox dependency), containerd and inherited VM tools. No Brew cleanup of `/var`, Cockpit, desktop, dev tools or additional virt variant. Fail the build on replacement of base packages, new privileged binaries or unexpected enabled units; review rather than bypass failures.
* Enable **unenrolled** tailscaled. Disable the base's SSH listener in the image/presets. Machine-local staged enablement only: [operations](docs/operations.md). **Never rebase a remote-only host**: switching images may change inherited unit enablement. No change to active host access is part of building.
* Keep container signature policy default-reject, Greenboot, hardened allocator, SELinux, kernel, boot arguments, DNS/time and module policy. A local Greenboot check has no external network dependency. Only planned namespace relaxation is `ujust set-container-userns on` **after boot**; unconfined stays denied. Do not grant root or restore setuid bits to make a test pass.
* Block first-boot cleanup's unsigned-origin rebase fallback. On an authorized release build only, merge the exact downstream signer into the vendor policy and include the release identity. An opt-in verifier for the inherited rpm-ostree update timer requires signed downstream build provenance; no unsigned fallback. No custom ISO/UKI or bootloader.
* **Storage limitation:** upstream explicitly blocks NFS/NFSv4, sunrpc and CIFS modules. No NFS/SMB utilities/exception in v1. Local XFS+Btrfs; use a restricted TrueNAS SFTP/Restic destination, not remote container graph storage.

## Local use

In the Secureblue inspection checkout, `cd server-main`. All paths/commands below are relative to **this** project root. In a standalone repo this directory's contents are the root.

```sh
scripts/test-source                 # bash, jq, ShellCheck; offline, no root
scripts/verify-base                 # regctl + Cosign; stdout = verified FROM
scripts/verify-source               # Cosign v2.6.3; verifies signed commit mapping
```

On a **disposable native x86_64 Linux** machine with rootful Podman/Buildah RUN mounts, skopeo, Git and the above tools, run `scripts/build` as root in a clean checkout. Runner versions/pins are in `scripts/ci-tools`. This pulls the platform digest, checks unmodified base lint and upstream provenance, builds with no cache, lints the result and writes `out/image` (OCI layout), RPM inventories, unit inventories, source/base IDs and a digest. A local-only build leaves the vendor policy unchanged. For a release, see [release/installation](docs/release.md). A running OCI container is **not** a boot test.

If a tag moves or the base is older than seven days the build stops. Review the newly signed index AND AMD64 digest, image config, provenance attachment, key, source/recipe/policy changes and RPM/unit diff; submit a lock update by reviewed PR. Treat a Fedora-major, verification-key, service, kernel-policy or updater change as a migration; don't just edit the lock until CI is green.

## Repository boundary

In the inspection checkout this project lives under `server-main/` so none of the enclosing build workflows are imported or triggered locally. To export only the downstream history, from the **outer** repo and **only once you have authorized an empty destination**:

```sh
commit=$(git subtree split --prefix=server-main HEAD)
git push "$AUTHORIZED_DOWNSTREAM_GIT_URL" "$commit:refs/heads/main"
```

Never push the enclosing feature branch, use `origin` (it is upstream), force-push, or use `--mirror`. Future work belongs in a clone of the independent repo; no upstream Git merges. The nested workflow becomes active at `.github/workflows/build.yml` there. Set `main` as its protected default branch. No remote creation/publication is required for local tests.

[Operations / recovery](docs/operations.md) · [Trust, CI, install and rollback](docs/release.md) · [Results and test procedure](docs/validation.md)

Project files: Apache-2.0 (see `LICENSE`). Secureblue's public verification key in `trust/secureblue-2025.pub` is copied from upstream, copyright The Secureblue Authors. Base OS and bundled components retain their respective notices/licenses; this license does not relicense the image's RPMs.
