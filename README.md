# Qoopia

[![Latest stable release](https://img.shields.io/github/v/release/qoopia/qoopia-downloads)](https://github.com/qoopia/qoopia-downloads/releases/latest)

Memory and mail for AI agents, on your own Mac or server.

**[Download the latest Qoopia](https://github.com/qoopia/qoopia-downloads/releases/latest)** · [Website](https://qoopia.ai) · [Documentation](https://qoopia.ai/docs) · [Open-source code](https://github.com/qoopia/qoopia-source)

- **Mac:** Apple silicon, macOS 15 or newer. Signed with Developer ID and notarized by Apple.
- **Linux:** x64, glibc 2.34 or newer. Publisher-signed package.
- Intel Macs and Windows are not supported.

**Mac.** Open the DMG, drag Qoopia to Applications and open it from there. The first start sets Qoopia up, or moves your Qoopia 5.0 with all its memory; the 5.0 file stays untouched beside it. Qoopia keeps working for your agents with the window closed. The Q in the menu bar opens the dashboard, connects an iPhone with a QR code and turns on a public address for ChatGPT and claude.ai. Updates arrive by themselves.

**Linux.** Extract the archive and run `./qoopia setup`. It moves a Qoopia 5.0 installation of your account (the 5.0 updater does not take 6.x) or starts a new one, and installs the service. Then `./qoopia open` for the dashboard and `./qoopia hook install` for Claude Code or Codex; `START-HERE.txt` in the archive lists every command.

There is no account: an installation is its own, and nobody else's memory is reachable from it. Back to 5.0 within 30 days: `qoopia rollback5`. What changed in 6.0, the old tool names that keep working and the ones that are gone: [release notes](https://qoopia.ai/releases).

Verify the packages against `SHA256SUMS.txt`. Each release includes signed manifests and `publisher-public-key.pem` (SHA-256 `542bd3715cfbc89fbb2df47b8c40f4964e340993f316f0c32866a2972965e33b`).

This repository distributes installers and public release metadata. The source is open under MIT in [qoopia-source](https://github.com/qoopia/qoopia-source). No private data is distributed here.

## Current delivery

The badge and the download link follow the latest stable release. [RELEASE.json](RELEASE.json) records its version, schema and package source; it changes with every release, and the release monitor checks it.
