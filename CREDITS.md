# Credits

## What this repository builds on

- **Sentinel**, the decentralised VPN protocol: <https://sentinel.co>, and its program on Solana,
  [sentinel-official/sentinel-solana](https://github.com/sentinel-official/sentinel-solana).
- **The Sentinel dVPN apps**, whose `devnet-dvpn` command line this guide drives:
  [Linux](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-linux) ·
  [Windows](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-windows) ·
  [macOS](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-macos) ·
  [Android](https://github.com/Sentinel-Bluebuilder/sentinel-solana-dvpn-android).
  Each app's release package carries its own third-party notices.

## Third-party material

The standalone downloads (release `direct-v2`) carry third-party programs: V2Ray, Xray, Hysteria 2, WireGuard,
AmneziaWG, OpenVPN and others. The list, with versions, licenses and sources: [`direct/licenses/`](direct/licenses/README.md).

The agent guide, the documents in `docs/`, the scripts and the MCP server in `mcp/` were written for this
repository. The MCP server has no dependencies: it uses only Node.js built-ins.

`docs/AGENT-COMMANDS.md` is a copy of the same file in the Sentinel dVPN app source, under the
same license as this repository (see [`LICENSE`](LICENSE)).
