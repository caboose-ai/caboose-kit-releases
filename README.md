# caboose-kit releases

<!-- badges:start -->
[![version](https://img.shields.io/github/v/release/caboose-ai/caboose-kit-releases?label=version)](https://github.com/caboose-ai/caboose-kit-releases/releases/latest)
<!-- badges:end -->

Public release binaries for [caboose-kit](https://github.com/caboose-ai/caboose-kit),
a Go CLI and Claude Code plugin that makes Go repos AI-ready and keeps them
that way. The source repository is private; this one holds only the
[releases](https://github.com/caboose-ai/caboose-kit-releases/releases).

## Install

Each release has these archives, plus `checksums.txt`:

| Platform | Archive |
| --- | --- |
| macOS, Apple silicon | `caboose-kit_<version>_darwin_arm64.tar.gz` |
| macOS, Intel | `caboose-kit_<version>_darwin_amd64.tar.gz` |
| Linux, x86-64 | `caboose-kit_<version>_linux_amd64.tar.gz` |
| Windows, x86-64 | `caboose-kit_<version>_windows_amd64.zip` |

On macOS or Linux, for example:

```sh
VERSION=0.1.1
ASSET=caboose-kit_${VERSION}_darwin_arm64.tar.gz
curl -fsSLO https://github.com/caboose-ai/caboose-kit-releases/releases/download/v${VERSION}/${ASSET}
curl -fsSLO https://github.com/caboose-ai/caboose-kit-releases/releases/download/v${VERSION}/checksums.txt
grep " ${ASSET}\$" checksums.txt | shasum -a 256 -c -
tar -xzf "${ASSET}" caboose-kit
sudo mv caboose-kit /usr/local/bin/
caboose-kit version
```

Each archive holds the `caboose-kit` binary (`caboose-kit.exe` on Windows),
the source `README.md` and, from v0.1.1 on, `CHANGELOG.md`. Then run
`caboose-kit doctor`.

## How releases get here

Nothing is committed here by hand. When a release PR merges in the source repo,
its Release workflow tags `vX.Y.Z` there and runs goreleaser. goreleaser then
creates the matching release in this repository and uploads the archives and
checksums. For usage and configuration, read the `README.md` that ships inside
every archive; `caboose-kit help` lists the commands.
