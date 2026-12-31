<div align="center">

<a href="https://asimaos.pages.dev/">
  <img src="https://asimaos.pages.dev/og.png" alt="Asima OS — Walk together to the Penguin Era.." width="100%" />
</a>

# Asima OS

**Walk together to the Penguin Era..**

A free, open-source, immutable Linux operating system for everyday use, gaming and software development.

[![Website](https://img.shields.io/badge/Website-asimaos.pages.dev-0A6CD6?style=for-the-badge\&logo=cloudflare\&logoColor=white)](https://asimaos.pages.dev/)
[![License](https://img.shields.io/badge/License-GPL--3.0--or--later-0A6CD6?style=for-the-badge)](https://github.com/asimaos/asimaos-kde/blob/main/LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-asimaos-0E1015?style=for-the-badge\&logo=github\&logoColor=white)](https://github.com/asimaos)
[![Discord](https://img.shields.io/badge/Discord-join-0A6CD6?style=for-the-badge\&logo=discord\&logoColor=white)](https://discord.gg/CC78snXd7w)
[![GitHub stars](https://img.shields.io/github/stars/asimaos/asimaos-kde?style=for-the-badge\&color=0A6CD6\&logo=github\&logoColor=white)](https://github.com/asimaos/asimaos-kde/stargazers)

[Website](https://asimaos.pages.dev/) · [Download & Important Updates](https://asimaos.pages.dev/download/) · [Documentation](https://asimaos.pages.dev/guides/) · [News](https://asimaos.pages.dev/news/) · [Discord](https://discord.gg/CC78snXd7w) · [Roadmap](https://github.com/asimaos/asimaos-kde/blob/main/docs/roadmap.md)

</div>

---

## What is Asima OS?

Asima OS is an independent, community-built Linux distribution designed around a simple idea: **install it once, and stop worrying about maintaining it**.

The system is a read-only, self-checking image. Updates are complete, signed system versions installed safely alongside the current one; if a new version does not start correctly, the computer returns to the previous version automatically. Your files, apps, accounts and settings remain separate from the system.

It is built from Arch Linux packages pinned to a tested snapshot, with a modern desktop, an encrypted disk by default, offline full-system updates, and the tools needed for gaming and development already in the base image.

### Why people use it

- **Immutable, verified system** — the `/usr` image is read-only and checked while it runs with EROFS and dm-verity.
- **Safe updates** — one signed `.aosupd` file carries the whole system; updates work offline, resume after interruption and keep the previous version available as a backup.
- **Self-recovering** — a failed start falls back to the previous version automatically, and Asima Rescue runs in memory from the start menu for repair and recovery.
- **Encrypted by default** — LUKS2 disk encryption, a recovery key at install and optional TPM 2.0 unlock.
- **Secure Boot and signed start-up** — shim, signed boot images and a locked-down kernel; signed drivers load only with the build's key.
- **Ready for real work** — KDE Plasma or COSMIC, native development tools, gaming support, containers, virtual machines, controllers, handhelds and hardware drivers.
- **Every kind of app** — Flatpak, Snap, AppImage, Android and Windows apps and developer toolchains through Asima App Center, outside the read-only system.
- **Private by default** — no telemetry, no accounts and no vendor lock-in. Updates and your data stay under your control.

## Two editions, one vision

| Edition | Desktop | Direction |
| --- | --- | --- |
| **Asima OS (KDE)** | KDE Plasma | The fullest experience: newest kernel and drivers first, extensive desktop customisation and the KDE application ecosystem. |
| **Asima OS Cosmic** | COSMIC | A calm, consistent desktop on the same kernel and base as Asima OS, built Rust-first as its own product tree. |
| **Asima Hub** | Optional companion | Download an edition, write and verify the USB stick, and fetch updates — for this computer or another one. |

Both editions share the same foundation: the immutable system, signed offline updates, automatic fallback, encryption, Secure Boot, Rescue and the Asima OS apps. Each is its own repository with its own builder and test tree: [`asimaos-kde`](https://github.com/asimaos/asimaos-kde) and [`asimaos-cosmic`](https://github.com/asimaos/asimaos-cosmic).

## Explore the project

| Repository | What it is |
| --- | --- |
| [**asimaos/asimaos-kde**](https://github.com/asimaos/asimaos-kde) | Asima OS (KDE): its apps, services, builder, test tree, system files, documentation and project decisions. |
| [**asimaos/asimaos-cosmic**](https://github.com/asimaos/asimaos-cosmic) | Asima OS Cosmic: its Rust-first apps and services, its own builder and test tree, system files and documentation. |
| [**asimaos/asimaos-hub**](https://github.com/asimaos/asimaos-hub) | Asima Hub: the optional companion app for downloads, USB writing and updates, available for Linux and Windows. |
| [**asimaos/asimaos-website**](https://github.com/asimaos/asimaos-website) | The Asima OS website, guides, news, release facts and signed Hub feed. |

## Get Asima OS

> **Important update:** users on any build before `2027.01.02` must update to `2027.01.02` first. `YYYY.MM.N` updates from `2027.01.03` onward are supported only by the updater in `2027.01.02` or later.

- **[Download & Important Updates](https://asimaos.pages.dev/download/)** — current update files, verification keys and upcoming releases.
- **[SourceForge](https://sourceforge.net/projects/asima-os/files/)** — primary release files.
- **[Internet Archive](https://archive.org/details/asimaos)** — release mirror and file history.
- **[Asima Hub releases](https://github.com/asimaos/asimaos-hub/releases)** — Linux and Windows builds.

Every release is signed. Always verify downloads against the published release key and SHA-256 checksums before installing.

## Open source, built in the open

Asima OS is free software under the **GPL-3.0-or-later**. The source code, architecture, design decisions, roadmap and test records are public, so anyone can inspect how it works, build it or contribute.

| Read | Link |
| --- | --- |
| Architecture | [docs/architecture.md](https://github.com/asimaos/asimaos-kde/blob/main/docs/architecture.md) |
| Goals & decisions | [docs/decisions.md](https://github.com/asimaos/asimaos-kde/blob/main/docs/decisions.md) |
| Roadmap | [docs/roadmap.md](https://github.com/asimaos/asimaos-kde/blob/main/docs/roadmap.md) |
| What works today (KDE) | [docs/status.md](https://github.com/asimaos/asimaos-kde/blob/main/docs/status.md) |
| What works today (Cosmic) | [docs/status.md](https://github.com/asimaos/asimaos-cosmic/blob/main/docs/status.md) |
| Build instructions | [KDE](https://github.com/asimaos/asimaos-kde/blob/main/docs/building.md) · [Cosmic](https://github.com/asimaos/asimaos-cosmic/blob/main/docs/building.md) |
| Governance | [GOVERNANCE.md](https://github.com/asimaos/asimaos-kde/blob/main/GOVERNANCE.md) |
| Contributing | [CONTRIBUTING.md](https://github.com/asimaos/asimaos-kde/blob/main/CONTRIBUTING.md) |
| Code of conduct | [CODE_OF_CONDUCT.md](https://github.com/asimaos/asimaos-kde/blob/main/CODE_OF_CONDUCT.md) |
| Security policy | [SECURITY.md](https://github.com/asimaos/asimaos-kde/blob/main/SECURITY.md) |
| Credits | [CREDITS.md](https://github.com/asimaos/asimaos-kde/blob/main/CREDITS.md) |

## Contributing

Contributions are welcome: bug reports, hardware test results, documentation, design feedback, translations, and code.

- Ask quick questions on the [Asima OS Discord server](https://discord.gg/CC78snXd7w) or discuss in [GitHub Discussions](https://github.com/asimaos/asimaos-kde/discussions).
- Report bugs with [GitHub Issues](https://github.com/asimaos/asimaos-kde/issues).
- Report security problems privately through the [security policy](https://github.com/asimaos/asimaos-kde/blob/main/SECURITY.md).
- Read [CONTRIBUTING.md](https://github.com/asimaos/asimaos-kde/blob/main/CONTRIBUTING.md) before making a change.
- Everyone is expected to follow the [Code of Conduct](https://github.com/asimaos/asimaos-kde/blob/main/CODE_OF_CONDUCT.md).

## Sponsorship & partnerships

Asima OS is free and open source, built without advertising, tracking or accounts. The project currently does not accept donations, and does not ask for them. Please do not send money to anyone claiming to collect donations for Asima OS.

For sponsorship, partnership, media or commercial enquiries, contact **official.asimaos@gmail.com**. Public sponsorship options will be announced on the website when available.

## Stay connected

- **Website:** [asimaos.pages.dev](https://asimaos.pages.dev/)
- **News:** [asimaos.pages.dev/news](https://asimaos.pages.dev/news/)
- **RSS:** [asimaos.pages.dev/news/rss.xml](https://asimaos.pages.dev/news/rss.xml)
- **Asima Hub:** [github.com/asimaos/asimaos-hub](https://github.com/asimaos/asimaos-hub)
- **GitHub organisation:** [github.com/asimaos](https://github.com/asimaos)
- **Discord community:** [discord.gg/CC78snXd7w](https://discord.gg/CC78snXd7w)

<div align="center">

**Asima OS — Walk together to the Penguin Era..**

Maintained by the Asima OS team and contributors.

</div>
