# Mobile Harness runtime bundles

Runtime bundles for the Mobile Harness Android app
([`AHMEDHANI77/mobile-harness-rs`](https://github.com/AHMEDHANI77/mobile-harness-rs)).

The app installs one of these archives as its Ubuntu guest: it unpacks it under
PRoot, checks the marker files inside it, and then runs coding agents in it.
They live in a separate public repository because release assets on a private
repository cannot be downloaded by the app: GitHub answers 404 to an anonymous
request, and the phone has no GitHub session.

## Contents

Each bundle is an Ubuntu 24.04 arm64 root filesystem carrying git, Node.js,
npm, OpenJDK 17, Gradle and the OpenCode CLI, plus the marker files the app
validates. `THIRD-PARTY-NOTICES.md` inside the archive lists every component,
its version, its licence and where it came from; package copyright files and
`/usr/share/common-licenses` are included as the licences require.

## What is not in them

Google's Android SDK. Neither the platform jar nor build-tools ship here,
because Google's SDK terms do not permit redistribution. The app downloads the
Android platform from `dl.google.com` itself at install time, pinned by version,
size and SHA-256. Build-tools are not installed at all: Google publishes them for
x86_64 hosts only, so `aapt2` cannot run in an arm64 guest.

Nothing in these archives is private to anyone: they are Ubuntu, public language
runtimes and the MIT-licensed OpenCode CLI, built from a public recipe.

## How they are built

`scripts/runtime-bundles/` in `mobile-harness-rs` holds the builder and the
verification script, and `.github/workflows/runtime-bundle.yml` runs both under
qemu-aarch64 on every change. The bundle is verified before it is published:
bash, node, npm, git, java, gradle and opencode all have to answer inside the
archive, and the markers have to match the app's constants.

## Releases

One release per bundle version, tagged `runtime-<version>`, with two assets:

| Asset | What it is |
| --- | --- |
| `pocketdev-core-arm64-ubuntu24-<version>.tar.zst` | the archive the app installs |
| `pocketdev-core-arm64-ubuntu24-<version>.tar.zst.sha256` | its checksum, in `sha256sum -c` format |

The app pins the file name, size and checksum in
`RuntimeInstaller.CORE_BUNDLE`, so a bundle and an app only work together when
those numbers match. A published release is never replaced: the workflow refuses
to overwrite an existing tag, because the app has already pinned those bytes.

Provenance comes from the workflow that built the archive
(`.github/workflows/runtime-bundle.yml` in `mobile-harness-rs`): its run carries
the verification log and the PRoot smoke log, and the archive is published with
the SHA-256 that run recorded. GitHub artifact attestations are not available
here yet, because that workflow runs in a user-owned private repository, which
GitHub refuses to attest; the step is in place and will start producing
attestations if that repository becomes public or moves to an organisation. So
today the check is the checksum plus the run, not a signature:

```sh
curl -sLO https://github.com/AHMEDHANI77/mobile-harness-runtime/releases/download/runtime-<version>/pocketdev-core-arm64-ubuntu24-<version>.tar.zst.sha256
sha256sum -c pocketdev-core-arm64-ubuntu24-<version>.tar.zst.sha256
```
