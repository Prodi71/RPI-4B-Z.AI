# OpenWrt 25.12.6 builder for Raspberry Pi 4 B

GitHub Actions workflow that builds a custom OpenWrt firmware for the
Raspberry Pi 4 B (target `bcm27xx/bcm2711`, profile `rpi-4` — in 25.12 it is
one universal profile covering Pi 4B/400/CM4) from the user-supplied seed
`config.txt`, **and verifies that the produced kernel vermagic matches the
official OpenWrt 25.12.6 release** before publishing the firmware.

If vermagic does not match, the build **fails** — the firmware would not be
able to install `kmod-*` packages from `downloads.openwrt.org`, so it is
unsafe to ship.

> **The config pipeline in this version is verified end-to-end**: running it
> against the real `v25.12.6` source tree (official `config.buildinfo` base +
> pinned feeds + `make defconfig` + kernel configure stage) reproduces the
> official vermagic `46807ee337a11df7be7d383dc0872b8e` exactly, before any
> GitHub run is spent.

## Files

| File | Where it goes in your repo | Purpose |
|------|----------------------------|---------|
| `build-openwrt.yml` | `.github/workflows/build-openwrt.yml` | The workflow |
| `config.txt`        | repo root (or any path, see `config_path` input) | Seed `.config` |

## Quick start

1. Create a new GitHub repo (private is fine).
2. Drop `config.txt` into the repo root.
3. Drop `build-openwrt.yml` into `.github/workflows/`.
4. Push to `main`.
5. In the GitHub UI: **Actions** tab → **Build OpenWrt 25.12.6 (rpi-4)** →
   **Run workflow**.
6. Wait ~90-120 min for the first build with a warm toolchain cache
   (~30-60 min from scratch the first time ever: toolchain + ~1200 kernel
   modules). The official config enables `CONFIG_ALL_KMODS=y`, so the kernel
   is built with every kmod symbol compiled — that is the price of a
   bit-identical kernel config.
7. If `create_release=true` (default), a GitHub Release is created with the
   firmware images attached. Otherwise download from the **Artifacts**
   section of the run.

## Inputs

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `openwrt_version` | string | `25.12.6` | OpenWrt release version (without leading `v`). Must match a tag in `openwrt/openwrt`. |
| `config_path` | string | `config.txt` | Path to the seed `.config` inside your repo. |
| `create_release` | bool | `true` | If true, publish a GitHub Release with the firmware attached. |
| `release_tag` | string | `rpi4-openwrt-25.12.6` | Tag name for the GitHub Release. |

## Vermagic — what it is and how matching works

### What is vermagic?

`vermagic` (version magic) is a short string embedded in every Linux kernel
module (`.ko` file) and in the kernel itself. When you `modprobe` a module
(or `apk add`/`opkg install` a `kmod-*` package), the kernel compares the
module's vermagic against its own — they must match exactly, or the module is
rejected as ABI-incompatible.

In OpenWrt, the vermagic is an **MD5 hash** of the kernel config (only the
`CONFIG_*=y` and `CONFIG_*=m` lines, sorted). It is computed during the
kernel configure stage by this line in `include/kernel-defaults.mk`:

```make
grep '=[ym]' $(LINUX_DIR)/.config.set | LC_ALL=C sort | $(MKHASH) md5 > $(LINUX_DIR)/.vermagic
```

So vermagic depends on the kernel `.config.set`, which is derived from:

1. The Linux kernel source (pinned by the OpenWrt git tag).
2. The target config (`target/linux/bcm27xx/…` — same tag).
3. **The set of selected `kmod-*` packages** — every selected kmod forces its
   kernel symbols to `=m`. **This is the part a naive custom config gets
   wrong**: the official build uses `CONFIG_ALL_KMODS=y`, i.e. the kernel is
   built with **every** kmod symbol enabled. A config that only selects a few
   kmods produces a different set of `=y/=m` lines and therefore a different
   vermagic — exactly what happened on an earlier iteration of this workflow.
4. The buildroot-level `CONFIG_KERNEL_*` options (e.g. `CONFIG_KERNEL_KALLSYMS`
   is **off** in the official build).

Vermagic does **not** depend on the host OS/GCC, timestamps, or which
userspace packages are installed into the image.

### How the workflow guarantees a match

| Condition the workflow enforces | Why it matters |
|----------------------------------|----------------|
| Checkout `openwrt/openwrt` at the exact tag `v25.12.6` | Same kernel source = same `.config.set` defaults |
| **Base `.config` on the official `config.buildinfo`** downloaded from `downloads.openwrt.org` (checksum-verified against the official `sha256sums`) | The build starts from the exact config the official buildbot used — including `CONFIG_ALL_KMODS=y`, `CONFIG_TARGET_MULTI_PROFILE`, `# CONFIG_KERNEL_KALLSYMS is not set`, `CONFIG_KERNEL_BUILD_USER/DOMAIN`, `CONFIG_VERSION_REPO`, ... |
| **Pin feeds to the exact commits from the official `feeds.buildinfo`** | Feed branch HEADs drift over time (renames/removals); the pinned commits are what the official image was built against |
| **Seed allowlist**: the seed may only add `CONFIG_PACKAGE_*` selections (userspace) and change partition sizes; deselecting any `kmod-*`/`kernel` or touching `CONFIG_KERNEL_*`/target options is a hard error | Any kernel-config change breaks the vermagic; the error happens in seconds, not after a 90-minute build |
| **Pre-build guard + auto-repair**: after `make defconfig`, every line of the official config must be present (userspace `PACKAGE_*` lines that the host's kconfig dropped are re-added verbatim first — see trap 3 below), ~1200 kmods must be selected, and critical lines are asserted | Catches config divergence *before* the expensive build, and survives a host-specific kconfig quirk |
| Post-build verification against the official `*.manifest` | The ground-truth gate: the produced `.vermagic` must equal the official one or the job fails |

#### Four traps worth knowing about (all hit during development)

1. **The single-profile device line.** `CONFIG_TARGET_bcm27xx_bcm2711_DEVICE_rpi-4=y`
   looks innocent, but the official config uses multi-profile mode
   (`CONFIG_TARGET_MULTI_PROFILE=y`). Setting the single-profile choice member
   makes kconfig *silently drop* `CONFIG_TARGET_MULTI_PROFILE`,
   `CONFIG_TARGET_PER_DEVICE_ROOTFS` and the `TARGET_DEVICE_*` trio. The
   allowlist therefore rejects that line — target lines come from the
   official base config only.
2. **`wpad` variants conflict.** The image defaults to `wpad-basic-mbedtls`.
   Just adding `CONFIG_PACKAGE_wpad-openssl=y` is not enough: kconfig keeps
   the default variant and demotes your pick to `=m` (built, not installed).
   The seed therefore also carries
   `# CONFIG_PACKAGE_wpad-basic-mbedtls is not set`.
3. **The vanishing LuCI menu (host-specific kconfig quirk).** On some CI
   hosts (observed on `ubuntu-24.04` runners) `make defconfig` silently
   drops *userspace* `PACKAGE_*` selections from the expanded `.config` —
   in the observed case the entire LuCI menu vanished, so the built image
   would have had no web UI at all. The very same tree, feeds and input
   `.config` expand correctly on other hosts and in the official buildbot
   (the official image ships LuCI), and the pre-build guard exists precisely
   because this went unnoticed in earlier runs. The guard now auto-repairs
   the damage: any `CONFIG_PACKAGE_*` line (official or from your seed)
   that `make defconfig` dropped is appended back to `.config` verbatim.
   This is safe by construction:
   - `PACKAGE_*` lines never influence the kernel `.config` — the kernel
     config (and thus the vermagic) is generated from the target defaults
     plus `CONFIG_KERNEL_*`/`CONFIG_TARGET_*` options only;
   - the build system reads `.config` directly (`rules.mk` does
     `-include .config`), so the re-added selections are honoured;
   - if anything *other* than a package line goes missing, or if a package
     is missing from the feed index itself, the guard fails hard instead.
   Side effect on affected hosts: `make` prints a cosmetic
   `WARNING: your configuration is out of sync. Please run make menuconfig,
   oldconfig or defconfig!` before every target — this is the runner's own
   re-check discovering the re-added lines. It is harmless and does not
   affect the build result or the vermagic.
4. **Userspace packages that carry `Kernel-Config:` metadata.** A handful
   of non-kmod packages (`libgpiod`, `frr-bgpd`, `fscrypt`, `nu801`, ...)
   attach kernel options to themselves. Selecting one in the seed changes
   the kernel `.config` and therefore the vermagic — the workflow rejects
   such seed lines *before* the build instead of failing the post-build
   vermagic comparison 90 minutes later. Picking `kmod-*` packages is
   explicitly fine: `CONFIG_ALL_KMODS=y` already makes every kmod `=m` in
   the official kernel, so a `=y` pick merely installs it into the image.

### How the workflow verifies the match

After the build, the workflow:

1. Reads the produced vermagic from
   `build_dir/target-aarch64_cortex-a72_musl/linux-bcm27xx_bcm2711/linux-6.12.112/.vermagic`
   — this file contains just the 32-character MD5 hash.
2. Fetches the official manifest from
   `https://downloads.openwrt.org/releases/25.12.6/targets/bcm27xx/bcm2711/openwrt-25.12.6-bcm27xx-bcm2711.manifest`
3. Finds the `kernel - <version>~<vermagic>-<release>` line and parses
   out the vermagic.
4. Compares the two strings. If different, the build fails with a detailed
   error.

A `vermagic_report.txt` is always uploaded next to the firmware (and embedded
in the Release notes) so you can audit the comparison later. It also records
the official kmod feed URL for this vermagic
(`…/targets/bcm27xx/bcm2711/kmods/6.12.112-1-<vermagic>/`).

## Seed config rules (what `config.txt` may contain)

| Allowed | Rejected (hard error before the build) |
|---------|----------------------------------------|
| `CONFIG_PACKAGE_*` selects (userspace and kmods — kmods are all built anyway, `=y` just installs them into the image) | any `CONFIG_KERNEL_*` option |
| `# CONFIG_PACKAGE_<userspace> is not set` deselects | `# CONFIG_PACKAGE_kmod-* is not set` / kernel-package deselects |
| `CONFIG_TARGET_KERNEL_PARTSIZE=` / `CONFIG_TARGET_ROOTFS_PARTSIZE=` | `CONFIG_LOCALVERSION*`, target options, `CONFIG_ALL*`, feeds, developer options |
| — | the single-profile line `CONFIG_TARGET_bcm27xx_bcm2711_DEVICE_rpi-4=y` (kills `MULTI_PROFILE`; see the trap above) |
| — | userspace packages that carry `Kernel-Config:` metadata (`libgpiod`, `frr-bgpd`, `fscrypt`, `nu801`, …) — they change the kernel `.config` and the vermagic (see trap 4) |

Notes on packages:

- ABI-versioned libraries (`libubox20260213`, `libiwinfo20230701`, `kernel`,
  …) have no config symbol of their own — they are pulled in automatically as
  dependencies. Their lines in the seed are harmless no-ops; the guard
  prints a single consolidated warning listing them.
- `opkg` still exists in 25.12 but is off by default (the release uses
  `apk`); the seed selects it explicitly, so both managers are in the image.
  `luci-app-package-manager` works with both.

## What's in each artifact

The build job produces **two separate Actions artifacts** so you can grab
just the firmware (small, ~60 MB) without waiting for the full package
bundle (~300 MB) to download.

### 1. `openwrt-25.12.6-rpi-4-firmware` (~60 MB)

The small, essential bundle. **Attached to the GitHub Release** when
`create_release=true`. Contains:

| File | Purpose |
|------|---------|
| `openwrt-25.12.6-bcm27xx-bcm2711-rpi-4-squashfs-factory.img.gz`  | First install — flash to microSD |
| `openwrt-25.12.6-bcm27xx-bcm2711-rpi-4-squashfs-sysupgrade.bin.gz` | In-place upgrade from older OpenWrt |
| `openwrt-…-ext4-factory.img.gz` / `-ext4-sysupgrade.img.gz` | ext4 variants (official config builds both filesystems) |
| `openwrt-25.12.6-bcm27xx-bcm2711.manifest` | Package list installed in the image |
| `sha256sums` / `sha256sums.asc` / `sha256sums.sig` | Checksums + OpenWrt project GPG signature |
| `version.buildinfo` | OpenWrt source revision |
| `config.buildinfo` | Minimal diff of this build's config (as published by official builds) |
| `feeds.buildinfo` | Exact feed revisions used |
| `official-config.buildinfo` | The official release config this build is based on (audit trail) |
| `official-feeds.buildinfo` | The official feed pins this build used |
| `*.bom.cdx.json` / `profiles.json` | CycloneDX SBOM + device profiles |
| `vermagic_report.txt` | This build's vermagic audit |
| `config.seed` | Final expanded `.config` |
| `build.log` | Full verbose build log |

### 2. `openwrt-25.12.6-rpi-4-packages` (~300 MB)

Every `.apk` package the build produced — thanks to the official
`CONFIG_ALL_KMODS=y` this includes the **complete kmod feed for this
vermagic** (~1200 kmods) plus all userspace packages. Preserves the `bin/`
layout so the bundle works as a local apk repository:

```
openwrt-25.12.6-rpi-4-packages/
├── target/
│   ├── packages/                     ← from bin/targets/bcm27xx/bcm2711/packages/
│   │   ├── kernel-6.12.112~46807e…-r1.apk
│   │   ├── *.apk
│   │   ├── packages.adb              ← apk repository index
│   │   └── index.json
│   └── kmods/
│       └── 6.12.112-1-46807ee337a11df7be7d383dc0872b8e/   ← the full kmod feed
│           ├── kmod-*.apk  (≈1200 files)
│           ├── packages.adb
│           └── index.json
└── aarch64_cortex-a72/               ← from bin/packages/aarch64_cortex-a72/
    ├── base/    ← base-files, libc, busybox, dropbear, …
    ├── luci/    ← LuCI web UI + apps
    ├── packages/ ← generic userspace (curl, jq, htop, sing-box, …)
    ├── routing/
    └── telephony/
```

To use the packages artifact as a local feed on the running OpenWrt box:

```bash
# 1. Download + unzip the packages artifact on your PC
# 2. Serve the directory over HTTP (python -m http.server is fine)
cd openwrt-25.12.6-rpi-4-packages
python3 -m http.server 8000

# 3. On the OpenWrt box (25.12 uses apk):
#    add the feed for userspace packages:
apk add --allow-untrusted --repository \
  http://192.168.1.10:8000/aarch64_cortex-a72/packages/ <package-name>
#    or for kmods (mind the versioned directory):
apk add --allow-untrusted --repository \
  http://192.168.1.10:8000/target/kmods/6.12.112-1-46807ee337a11df7be7d383dc0872b8e/ \
  kmod-<name>
```

Of course, since vermagic matches the official release, you can equally
install kmods straight from `downloads.openwrt.org` — no local feed needed.

## Caching strategy (the "aggressive" profile)

| Cache | Path | Key | Notes |
|-------|------|-----|-------|
| `ccache` | `openwrt/.ccache` | `ccache-<version>-rpi4-<hash of config.txt>` | OpenWrt's own cache dir (`rules.mk` forces it); ~50-70% hit on rebuilt modules |
| `dl/` | `openwrt/dl` | `dl-<version>-<hash of config.txt>` | most upstream tarballs are version-pinned |
| toolchain | `openwrt/staging_dir/toolchain-*`, `staging_dir/host`, `build_dir/host` | `toolchain-<version>-rpi4` (no config hash) | the toolchain depends only on the tag+target — a package list change must not throw away a 90-minute toolchain |

GitHub Actions cache limit is 10 GB per repo; this setup typically uses
~5-6 GB (ccache grows with `CONFIG_ALL_KMODS=y`).

## Vermagic mismatch — troubleshooting

If the workflow fails at the "Verify vermagic" step, the most likely
causes (in order of probability):

### 1. The seed was changed in a way that alters the kernel config

The compose step's allowlist and the pre-build guard should catch this
within the first ~3 minutes ("Seed line rejected…" / "Lines from the
OFFICIAL config.buildinfo did not survive…"). Fix the seed per the rules
above; the error message names the offending line.

### 2. OpenWrt tag / release artifacts do not exist

```
::error::Could not fetch official manifest (HTTP 404).
```

The tag `v25.12.6` either doesn't exist in `openwrt/openwrt` yet, or the
release artifacts haven't been published to `downloads.openwrt.org`. Check
the [OpenWrt releases page](https://github.com/openwrt/openwrt/releases)
and pick a tag that has manifest files published.

### 3. Custom kernel patches

If you added files under `target/linux/bcm27xx/patches-6.12/` or modified
`package/kernel/`, those change the kernel config or source, which changes
the MD5 hash. Remove them or accept the vermagic mismatch.

### 4. Different OpenWrt sub-target

The workflow hardcodes `bcm27xx/bcm2711`. If you change it (e.g. to
`bcm27xx/bcm2710` for Pi 3), you must also update `TARGET_SUBTARGET`,
`TARGET_DASH`, the allowlist target lines and the guard's device asserts —
and re-verify against that sub-target's manifest.

## Local build (without GitHub Actions)

To reproduce the build locally on an Ubuntu 24.04 box:

```bash
git clone https://github.com/openwrt/openwrt.git --branch v25.12.6 --depth 1
cd openwrt

# Install deps (see workflow for the full list)
sudo apt-get install -y build-essential clang flex bison g++ gawk \
    gcc-multilib g++-multilib gettext git libncurses-dev libssl-dev \
    python3 python3-setuptools python3-packaging rsync unzip zlib1g-dev \
    libelf-dev libfuse-dev libusb-1.0-0-dev swig time aria2 jq

BASE_URL="https://downloads.openwrt.org/releases/25.12.6/targets/bcm27xx/bcm2711"

# 1. Feeds pinned to the official commits
curl -fsSL -o feeds.conf "$BASE_URL/feeds.buildinfo"
./scripts/feeds update -a
./scripts/feeds install -a

# 2. Base config = official config.buildinfo (+ your seed appended on top)
curl -fsSL -o official.config.buildinfo "$BASE_URL/config.buildinfo"
grep -vE '^(CONFIG_(SDK|SDK_LLVM_BPF|IB|MAKE_TOOLCHAIN)=|# CONFIG_(SDK|SDK_LLVM_BPF|IB|MAKE_TOOLCHAIN) is not set)' \
  official.config.buildinfo > .config
{
  grep -E '^CONFIG_PACKAGE_|^CONFIG_TARGET_(KERNEL|ROOTFS)_PARTSIZE=' /path/to/your/config.txt
  echo "CONFIG_CCACHE=y"
  echo "# CONFIG_SDK is not set"
  echo "# CONFIG_IB is not set"
  echo "# CONFIG_MAKE_TOOLCHAIN is not set"
} >> .config

# 3. Expand and build
make defconfig
make -j"$(nproc)" V=w

# 4. Verify vermagic matches official
PRODUCED=$(find build_dir -name '.vermagic' -exec cat {} \;)
echo "Produced: $PRODUCED"
curl -fsSL "$BASE_URL/openwrt-25.12.6-bcm27xx-bcm2711.manifest" \
  | awk -F' - ' '/^kernel - /{print $2}' \
  | awk -F'~' '{print $2}' \
  | awk -F'-' '{print $1}'
# the two values must be identical: 46807ee337a11df7be7d383dc0872b8e
```

## References

- OpenWrt 25.12 release notes: <https://openwrt.org/releases/25.12/notes-25.12.0>
- OpenWrt vermagic source (`include/kernel-defaults.mk`): <https://github.com/openwrt/openwrt/blob/v25.12.6/include/kernel-defaults.mk>
- Official target directory used as the source of truth: <https://downloads.openwrt.org/releases/25.12.6/targets/bcm27xx/bcm2711/>
- Forum thread on vermagic matching: <https://forum.openwrt.org/t/build-image-with-official-kernel-vermagic-without-building-all-kmods/156921>
- Raspberry Pi target wiki page: <https://openwrt.org/toh/raspberry_pi_foundation/raspberry_pi>
- Firmware selector for `rpi-4`: <https://firmware-selector.openwrt.org/?version=25.12.6&target=bcm27xx%2Fbcm2711&id=rpi-4>
