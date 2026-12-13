# Provenance: where every file an agent runs comes from

Every program and script this repository asks an agent to run, with how to check it. You always have a
choice: **download and verify** the published file, or (Sentinel's two public tools only) **build it from source** and get
the same bytes. Terms: [`GLOSSARY.md`](../GLOSSARY.md).

How to verify a download: fetch the release's `SHA256SUMS` from the same release page, then
`sha256sum -c SHA256SUMS --ignore-missing` (Linux), `shasum -a 256 <file>` (macOS) or
`Get-FileHash <file> -Algorithm SHA256` (Windows) and compare. The installers (`install.sh`,
`install.ps1`, `direct/install.sh`) do this for you and stop on a mismatch.

## Path A: the Devnet dVPN app (download, or read the source)

**The app's source code is public**, each an export of the release commit in the table (internal labels in
comments, test titles and docs replaced): Windows [`sentinel-solana-dvpn-windows`](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-windows) at
`d48083174d20` (`82ef4a4cc`), Linux [`sentinel-solana-dvpn-linux`](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-linux) at `cc1461386569` (`a95a33460`), macOS [`devnet-dvpn-mac-build`](https://github.com/Sentinel-Bluebuilder/devnet-dvpn-mac-build)
at `a9242bb975f3` (`235d113ff`). You can check that the file you have is the one released (the hashes below come
from each release's `SHA256SUMS`), and read the code it was built from. A rebuild is not checked to give the same bytes (the column "Reproducible?"): the hash is the check of
the file. What you can check after install is which chain program and token it pays: see "Program and mint" below.

**Source:** every command, per OS: `docs/CLI.md` in [Linux](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-linux/blob/main/docs/CLI.md) · [Windows](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-windows/blob/main/docs/CLI.md) · [macOS](https://github.com/Sentinel-Bluebuilder/devnet-dvpn-mac-build/blob/a9242bb975f3/docs/CLI.md); the code itself: the three source repos above.

**What is checked against the source.** Before each release, `node tools/check-glossary.mjs --require-src`
runs against the app's source at the release commit and must exit 0. It checks that every failure code the
CLI can print has exactly one row and one anchor in [`docs/CODES.md`](CODES.md), the page each failure's
`docUrl` opens. For `v0.3.0`: Windows (`82ef4a4cc`) 127 codes, Linux (`a95a33460`) 128 codes (`service-installed` is Linux only), exit 0 on both. Anyone can run it the same way on the
public source: `node tools/check-glossary.mjs --src <a clone of sentinel-solana-dvpn-windows at that commit> --require-src`.

| File | SHA-256 | Release | Source @ commit | Build command | Toolchain | Reproducible? | Last verified |
|---|---|---|---|---|---|---|---|
| `Devnet-dVPN-Setup-0.3.0-rc.9-x64.exe` (Windows x64) | `739faf6280ed34b0eec71b0f25f9e0e873a6d0a41eb04ea994e39785a2bb3bc9` | [v0.3.0](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-windows/releases/tag/v0.3.0) | [`sentinel-solana-dvpn-windows`](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-windows) @ `d48083174d20` (export of `82ef4a4cc`: internal labels in comments, test titles and docs replaced; 6 lines outside `src/` differ: the GPL offer URL, a dev-check default path, 4 test-data lines) | `npm ci`, then `npm run package:win` on Windows | Electron (versions: the source's `package.json`) | no | 2026-11-21: download-back OK; live on Windows 11 (default upgrade, a fresh Program Files install, /D empty and new folders locked, a /D race refused) |
| `devnet-dvpn_0.3.0-rc.9_amd64.deb` (Linux x86_64) | `af5df6229e6b3437561e195a013eb603c4673a33b69d8f2580861f04600cd526` | [v0.3.0](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-linux/releases/tag/v0.3.0) | [`sentinel-solana-dvpn-linux`](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-linux) @ `cc1461386569` (export of `a95a33460`: internal labels in comments, test titles and docs replaced; 8 lines differ outside the app logic: 2 inside a JSX comment, and 6 default build/list paths redacted by the export tool) | `npm ci`, then `npm run release:linux` on Linux | Electron (versions: the source's `package.json`) | no | 2026-11-21: download-back OK; installed from its checksum line and live on Ubuntu (setup, a foreign binary refused, the sudo kill-switch refusal, connect + disconnect) |
| `devnet-dvpn-0.3.0-rc.9.x86_64.rpm` (Linux x86_64) | `5f17159ac7e069a12039d2f51d86e74b63e460626862350671112b1c71b7cd5b` | [v0.3.0](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-linux/releases/tag/v0.3.0) | [`sentinel-solana-dvpn-linux`](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-linux) @ `cc1461386569` (export of `a95a33460`: internal labels in comments, test titles and docs replaced; 8 lines differ outside the app logic: 2 inside a JSX comment, and 6 default build/list paths redacted by the export tool) | `npm ci`, then `npm run release:linux` on Linux | Electron (versions: the source's `package.json`) | no | 2026-11-21: download-back OK; installed from its checksum line and live on Ubuntu (setup, a foreign binary refused, the sudo kill-switch refusal, connect + disconnect) |
| `Devnet-dVPN-0.3.0-rc.9-x86_64.AppImage` (Linux x86_64) | `eb405b41dd967d0c8965b47a907a57a1fb246ae7f417e744c01471babdb09b3f` | [v0.3.0](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-linux/releases/tag/v0.3.0) | [`sentinel-solana-dvpn-linux`](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-linux) @ `cc1461386569` (export of `a95a33460`: internal labels in comments, test titles and docs replaced; 8 lines differ outside the app logic: 2 inside a JSX comment, and 6 default build/list paths redacted by the export tool) | `npm ci`, then `npm run release:linux` on Linux | Electron (versions: the source's `package.json`) | no | 2026-11-21: download-back OK; installed from its checksum line and live on Ubuntu (setup, a foreign binary refused, the sudo kill-switch refusal, connect + disconnect) |
| `Devnet-dVPN-0.3.0-rc.9-arm64.dmg` (macOS Apple silicon) | `5f702788cc7f1bf6c956c442de3fafa147fcb9805eccde8be677706ace026c49` | [v0.3.0](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-macos/releases/tag/v0.3.0) | [`devnet-dvpn-mac-build`](https://github.com/Sentinel-Bluebuilder/devnet-dvpn-mac-build) @ `a9242bb975f3` (export of `235d113ff`) | `npm ci`, then `npm run release:mac` on a Mac | Electron (versions: the source's `package.json`) | no | 2026-11-21: download-back OK; verify-release on the published files: 0 new failures |
| `Devnet-dVPN-0.3.0-rc.9-arm64-mac.zip` | `4ae80075b9c1981258a6ce06b3e1df74f888c49f939814a2b7ba86c3502c0de9` | [v0.3.0](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-macos/releases/tag/v0.3.0) | [`devnet-dvpn-mac-build`](https://github.com/Sentinel-Bluebuilder/devnet-dvpn-mac-build) @ `a9242bb975f3` (export of `235d113ff`) | `npm ci`, then `npm run release:mac` on a Mac | Electron (versions: the source's `package.json`) | no | as above |
| `Devnet-dVPN-0.3.0-rc.4-x64.dmg` (macOS Intel: the newest Intel build) | `5441414959e639b7be6931334a3540031f3f88be03215de3967f4f709901c977` | [v0.3.0-rc4](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-macos/releases/tag/v0.3.0-rc4) | not published for this build | not published for this build | Electron (not published for this build) | no | 2026-11-16: release smoke test by the app team; the agent path is not run on it ([`PROOF.md`](PROOF.md)) |
| `Devnet-dVPN-0.3.0-rc.4-x64-mac.zip` | `5e73736763bdf5ae2fec72d033e9ec0c4699ad6bf5d9225f06a341ad5247bb0d` | [v0.3.0-rc4](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-macos/releases/tag/v0.3.0-rc4) | not published for this build | not published for this build | Electron (not published for this build) | no | as above |

## Path B, release `direct-v2`: the standalone bundles (download)

The one-line install takes one bundle per system and checks every file. What is inside:

| File | SHA-256 | Where it comes from |
|---|---|---|
| `sentinel-dvpnd`, Linux x64 | `36d8c6d7976a3d55225b84140c188553544848fc100cf36f39e8c7446dc67852` | the same file as in the v0.3.0 app's Linux package: our patched build; the patch source is not published |
| `sentinel-dvpnd.exe`, Windows x64 | `49560b200c5ac1d0d39f06eb56d2507216d242ac8a8662f3016654357c7d5197` | the same, from the v0.3.0 Windows installer |
| `sentinel-dvpnd`, macOS arm64 | `a56f8a95a7e06e782fad4b8aa85dca4186442cb0c8d16035434ca7668d9c0843` | the same, from the v0.3.0 macOS app |
| `pipe-bridge.exe`, Windows x64 | `f9b75e5849764edbc7ee32c64d26d9eb4f84c86d05c69ab7744d663b3d05c517` | the same, from the v0.3.0 Windows installer |
| `sentinel-dvpn`, Linux x64 | `7131e22a37a945063b8e6758ef4702f081cbfd0b580cbef55ddc9d086dbc7095` | Sentinel's public source at `26de5240`; a build from source gives the same hash |
| `sentinel-dvpn.exe`, Windows x64 | `e132cf0892e33372efbf360aeaf1dedb0ad5e5e2e21d4e4d492d88ec03e0f3e5` | as above |
| `sentinel-dvpn`, macOS arm64 | `06fbdf29c820266a2aced9604abc10e4ece9b22f691ccf62a1883bb199f005de` | as above |
| the protocol programs | in the bundle's `SHA256SUMS` | their public projects: versions, licenses and sources in [`direct/licenses/`](../direct/licenses/README.md) |

Want only public source? Use the next section (Linux).

## Path B, release `direct-v1`: Sentinel's own tools (download or build)

Built from Sentinel's public source, [`sentinel-official/sentinel-solana`](https://github.com/sentinel-official/sentinel-solana),
with the devnet ids passed at link time. The release `direct-v1` holds the same bytes as a build from source
with the same Go version: build it yourself and the hashes match.

| File | SHA-256 | Release | Source @ commit | Build command | Toolchain | Reproducible? | Last verified |
|---|---|---|---|---|---|---|---|
| `sentinel-dvpnd-linux-amd64` | `7040b5740f89fa05c419ba74b9bd692310b494dbc48e49a0a91a69636c18faf1` | [direct-v1](https://github.com/Sentinel-Bluebuilder/agentic-privacy-solana-devnet/releases/tag/direct-v1) | [sentinel-solana @ 26de52407c5b722cfecad1772dcbeefd984ef6d0](https://github.com/sentinel-official/sentinel-solana/tree/26de52407c5b722cfecad1772dcbeefd984ef6d0) | `sh direct/build.sh` | Go 1.27.3, `CGO_ENABLED=0`, `-trimpath` | yes: two separate builds, identical hashes | 2026-11-20: full session and refund, fresh Ubuntu 24.04 x86_64 (Azure), `direct/selftest.sh` |
| `sentinel-dvpn-linux-amd64` | `7131e22a37a945063b8e6758ef4702f081cbfd0b580cbef55ddc9d086dbc7095` | [direct-v1](https://github.com/Sentinel-Bluebuilder/agentic-privacy-solana-devnet/releases/tag/direct-v1) | as above | `sh direct/build.sh` | as above | yes | as above |
| `sentinel-dvpnd-linux-arm64` | `62fd806b1c59ea9cffa76bf22cb9a09d20af44f0580e02cd98f4163c7f657f8b` | [direct-v1](https://github.com/Sentinel-Bluebuilder/agentic-privacy-solana-devnet/releases/tag/direct-v1) | as above | `sh direct/build.sh` (builds amd64 and arm64) | as above | yes | 2026-11-20: built twice, same hash; not run on an arm64 machine |
| `sentinel-dvpn-linux-arm64` | `01858093aea92693eed2cb2e82bb767349567e20edad5e28d14a3bf5a67755f7` | [direct-v1](https://github.com/Sentinel-Bluebuilder/agentic-privacy-solana-devnet/releases/tag/direct-v1) | as above | `sh direct/build.sh` (builds amd64 and arm64) | as above | yes | as above |

The exact `git` and `make` lines `build.sh` runs, and the expected `sentinel-dvpn version` output, are in
[`DIRECT-REFERENCE.md`](DIRECT-REFERENCE.md), "1. Get the tools". The same four lines are in this repository's
[`direct/SHA256SUMS`](../direct/SHA256SUMS), which the build is compared with.

## Program and mint (both paths)

| What | Id on devnet | Source | Check |
|---|---|---|---|
| dVPN program (`programId`) | `J52dyXW3a6mkatvrQct3fo6dA9vqUtcsdBt5gGqrTBXs` | IDL: [`sentinel-programs/idl/dvpn.json` @ 26de5240](https://github.com/sentinel-official/sentinel-solana/blob/26de52407c5b722cfecad1772dcbeefd984ef6d0/sentinel-programs/idl/dvpn.json) (its `address` is a placeholder; the devnet id is set at link time) | Path A: `devnet-dvpn version --json` → `programId` (v0.3.0-rc7 and later; the Intel Mac build, rc4, does not print it). Path B: `sentinel-dvpn version` → `program_id` |
| tDVPN token (`mint`) | `Hen2LVP6KooGaXEvdSyCHWghsEY4gLLn7wix8z6zHFSa` | the program's settings account holds it ([`GLOSSARY.md`](../GLOSSARY.md), **Config PDA**) | Path A: `version --json` → `mint`. Path B: `sentinel-dvpn version` → `mint` |

Any other `programId` or `mint`: you have the wrong build. Pay nothing.

## Scripts in this repository

`install.sh`, `install.ps1`, `direct/*.sh` and `direct/*.ps1` are plain text in this repository; read them before you run
them. Their provenance is the commit you cloned or downloaded:

| File | Source @ commit | Check |
|---|---|---|
| [`install.sh`](../install.sh) (Linux, macOS app installer) | [this repository's commits](https://github.com/Sentinel-Bluebuilder/agentic-privacy-solana-devnet/commits/main/install.sh) | `git log -1 --format=%H -- install.sh` names the commit; `sha256sum install.sh` |
| [`install.ps1`](../install.ps1) (Windows app installer) | [commits](https://github.com/Sentinel-Bluebuilder/agentic-privacy-solana-devnet/commits/main/install.ps1) | `git log -1 --format=%H -- install.ps1`; `Get-FileHash install.ps1` |
| [`direct/`](../direct) (the standalone scripts, `.sh` and `.ps1`) | [commits](https://github.com/Sentinel-Bluebuilder/agentic-privacy-solana-devnet/commits/main/direct) | `git log -1 --format=%H -- direct`; `sha256sum direct/*.sh`; in the release download: its `SHA256SUMS` |

Fetched with `curl … | sh` instead of `git clone`, a script comes from `main` at that moment: to pin it,
replace `main` in the URL with a commit id from the commit list above.
