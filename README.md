# realstuffie

Linux security compliance contributor and author of ProxMon.

## ProxMon

<a href="https://github.com/realstuffie/ProxMon">
  <img src="https://raw.githubusercontent.com/realstuffie/ProxMon/main/screenshots/widget-expanded-v0.8.4.png" alt="ProxMon widget listing Proxmox nodes, VMs and containers" width="330">
</a>

[ProxMon](https://github.com/realstuffie/ProxMon) monitors Proxmox VE from the KDE Plasma 6 panel. It shows node, VM and container stats and Proxmox Backup Server status, and opens VNC and terminal consoles. Written in C++ and QML.

On Ubuntu 26.04:

```bash
sudo add-apt-repository ppa:realstuffie/proxmon
sudo apt install proxmon
```

## Merged upstream

I added the draft CIS Level 1 server and workstation profiles for Ubuntu 26.04 to ComplianceAsCode/content in [PR #15097](https://github.com/ComplianceAsCode/content/pull/15097), merged in November 2026. The profiles leave draft after more review from Canonical and once the Level 2 mappings are done, which I'm working on.

I also fixed an OpenSCAP packaging bug that broke SCE checks on a `noexec` `/tmp` when only the scanner was installed. I wrote the fix as a debdiff, Debian took it in openscap 1.4.5+dfsg-1, and I reported the bug upstream in [#2414](https://github.com/OpenSCAP/openscap/issues/2414).

| Project | Commits | Work |
| --- | --- | --- |
| [ComplianceAsCode/content](https://github.com/ComplianceAsCode/content/commits?author=realstuffie) | 66 | Ubuntu 26.04 CIS profiles and rule fixes, Debian 12 and 13 rule fixes, CI test jobs for Debian, Fedora and SLE |
| [QtKeychain](https://github.com/frankosterfeld/qtkeychain/commits?author=realstuffie) | 5 | Map mode, KWallet probing and libsecret deletion fixes |
| [sos](https://github.com/sosreport/sos/commits?author=realstuffie) | 1 | Fixed a leak of the Landscape registration key in collected reports |

Commit counts as of December 2026. See [all 21 merged pull requests](CONTRIBUTIONS.md).

## Other projects

| Project | What it does |
| --- | --- |
| [content-mcp](https://github.com/realstuffie/content-mcp) (fork) | Fixes an MCP server so it reads current ComplianceAsCode content correctly. Python. |
| [M3uHandler](https://github.com/realstuffie/M3uHandler) | Turns IPTV M3U playlists into `.strm` libraries for Jellyfin, Emby, Plex and Kodi. Go. |
| [CF_Transforms_Cache_Warmer](https://github.com/realstuffie/CF_Transforms_Cache_Warmer) | Warms Cloudflare image transforms in AVIF and WebP before visitors request them. Go. |
| [Fly-Brain](https://github.com/realstuffie/Fly-Brain) (fork) | AMD ROCm support and faster stepping for [Enrique Rojas Aliaga's](https://github.com/erojasoficial-byte/fly-brain) fruit fly brain simulation. Python. |
