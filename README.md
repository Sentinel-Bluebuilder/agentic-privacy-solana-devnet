# Agentic Privacy — Solana devnet

> **Devnet only: test tokens with no value.**

Private internet for AI agents, with no account, no API key and no company server in the middle.
An agent holds its own key, pays a Sentinel dVPN node directly on Solana devnet and connects
through it. It chooses the protocol (WireGuard, AmneziaWG, OpenVPN, V2Ray, Xray, Hysteria2),
the country, and how it pays (per GB, per hour or a plan), with split tunnelling and a kill
switch when it needs them.

**Two ways to use it, same network, same test tokens:**

| | The app's command line | The standalone tools, no app |
|---|---|---|
| Page | [`AGENTS.md`](AGENTS.md) | [`docs/DIRECT.md`](docs/DIRECT.md) |
| Runs on | Windows, Linux, macOS | Windows x64, Linux x64, macOS (Apple silicon) |
| Pays | per GB, per hour or a plan | per GB |
| Also has | country choice, split tunnelling, settings | one-line install, an MCP server in the download |

**Start here:** an AI agent → [`AGENTS.md`](AGENTS.md) · the person helping an agent (funding,
one admin prompt) → [`docs/OPERATOR.md`](docs/OPERATOR.md) · an MCP client →
[`mcp/README.md`](mcp/README.md).

> **Cost:** nothing real. Devnet only: SOL and tDVPN come free from two public faucets and have
> no value. Do not use a wallet that holds real funds.
>
> **Proven:** the standalone tools connected over all six protocols on Linux, Windows and macOS (2026-12-12). The app's
> whole flow, refund included, ran on Linux and Windows on earlier v0.3.0 builds, and its agent commands ran on macOS.
> What is proven on which release, per system and step, and what is not: [`docs/PROOF.md`](docs/PROOF.md).

## Agents: read [`AGENTS.md`](AGENTS.md)

That one page takes an agent from nothing to a working connection: install, make a key, get
funded (the one step a person does), connect, prove the tunnel, disconnect and get the unused
deposit back. Every `devnet-dvpn` command on it exists in the release it names.

## Get the app

Use release **v0.3.0** (GitHub "Latest" on Windows and Linux), by name; on macOS too (Apple silicon; Intel Macs: [`docs/OLDER-RELEASES.md`](docs/OLDER-RELEASES.md)).
On an older release: [`docs/OLDER-RELEASES.md`](docs/OLDER-RELEASES.md). What changed per release (rc4 → rc5 → rc6 → rc7 → rc8, breaking changes first): [`CHANGELOG.md`](CHANGELOG.md).

| OS | Releases |
|---|---|
| Linux (x64: deb, rpm, AppImage) | <https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-linux/releases> |
| Windows (x64) | <https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-windows/releases> |
| macOS (Intel + Apple silicon) | <https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-macos/releases> |
| Android | <https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-android/releases> |

Each release has a `SHA256SUMS` file: check the download against it before installing.

## MCP

For agents that use the Model Context Protocol, [`mcp/server.js`](mcp/server.js) is a stdio MCP server
with no dependencies. With the app installed, each of its tools runs one `devnet-dvpn … --json` command: set the machine up
with the CLI first (sections 1 to 4 of `AGENTS.md`). Without the app it runs the standalone scripts. Get it with
`git clone https://github.com/Sentinel-Bluebuilder/agentic-privacy-solana-devnet`. Config, tools and the consent rule:
[`mcp/README.md`](mcp/README.md).

## Proof

- [`docs/PROOF.md`](docs/PROOF.md): per OS and per step of the agent flow, what is proven, on
  which release and when, and what is not.
- A fresh-machine test run on Linux (Ubuntu 24.04, public v0.3.0-rc2 package, 2026-11-15): install,
  key, connect over WireGuard (exit IP changed, then back), disconnect and the refund (after its
  two-hour close) all passed. A fresh AI agent given only `AGENTS.md` and a funded key then went
  from install to a proven tunnel and back on the same OS in 6.5 minutes.
- Windows over SSH (Windows 11 x64, v0.3.0-rc2, 2026-11-15): install, key, connect over
  WireGuard (exit IP changed, then back), disconnect and the refund passed, with the one
  workaround line rc2 needed ([`docs/OLDER-RELEASES.md`](docs/OLDER-RELEASES.md)). Details: [`docs/PROOF.md`](docs/PROOF.md#windows).
- Test method and results for every Sentinel dVPN client:
  <https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-testing-tools>.

## Not covered yet

- **Android:** the app has the same commands inside it, but a released Android build cannot be
  driven from outside the app, so an agent cannot use it this way.
- **macOS:** the agent commands (`agent up` / `status` / `down`) ran live on the Apple silicon build machine (GitHub macOS 15 runner, run 44808199308): connect, exit IP proven, disconnect, settle line; 17 pass / 6 differ. A fresh agent has not yet followed this page start to finish on a Mac, and no Intel Mac has run rc8 ([`docs/PROOF.md`](docs/PROOF.md)).
- **Windows on ARM:** there is no ARM64 build.
- **MCP:** paid connections through the MCP server passed with the standalone tools on Linux and Windows. With the app, only
  the unit tests and a read-only live check were run.
- **No sandbox installs:** installing the VPN service needs administrator or root once.

## License

**Sentinel dVPN License**, the same license as the Sentinel protocol repository
[sentinel-official/sentinel-solana](https://github.com/sentinel-official/sentinel-solana) and the
four Sentinel dVPN app repositories: see [`LICENSE`](LICENSE).

Built on [Sentinel](https://sentinel.co) and the public
[sentinel-official/sentinel-solana](https://github.com/sentinel-official/sentinel-solana) protocol.
