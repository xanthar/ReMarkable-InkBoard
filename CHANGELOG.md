# Changelog

What changed for those who use inkboard, newest first. Open work is in [ROADMAP.md](ROADMAP.md).
The format is [Keep a Changelog](https://keepachangelog.com/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- The README is now the front door, and the manual that it held stands in documents of its own:
  - every command, option and setting, and the health addresses: [docs/cli.md](docs/cli.md)
  - the output line and the exit codes of `inkboard snapshot`: [docs/driving-inkboard.md](docs/driving-inkboard.md)
  - the page, the exact export, and how USB or Wi-Fi is chosen: [docs/page-and-link.md](docs/page-and-link.md)
  - setup, firmware updates, faults and removal: [the runbook](docs/operations/device-setup.md)
  - other tools: [docs/comparison.md](docs/comparison.md)
- How to set up a clone, the checks and the rules for a change moved from `CONTRIBUTING.md` and `CLAUDE.md` to [AGENTS.md](AGENTS.md).

## [0.2.0] - 2026-11-26

### Added

- `inkboard snapshot --out FILE` saves the tablet's screen as a PNG from a running `serve`, so that an AI agent that runs commands can fetch the page itself, as often as
  you redraw. The picture is always grabbed after the command started, the menu is painted white, and a landscape page is turned upright (`--turn auto|none|cw`). It
  prints one line on success, and one line and an exit code from 1 to 6 on failure. ([ADR 0004](docs/adr/0004-a-command-pulls-the-screen.md))
- The error message for the screen on the WebSocket has a field `kind`, such as `no_link`, `ssh` or `firmware`, beside its text. Start `serve` again after the update:
  an older one does not send it, and `snapshot` then gives exit code 5 for a sleeping tablet too.

### Changed

- The picture of the tablet's screen is given to `inkboard snapshot` as well as to the page. The server still never writes it to disk. The command does, at the path that you name.
- Firmware 3.29.1.0 changes the tablet's SSH host key. Replace the stored one, and install the Wi-Fi unit file again, unchanged. Screen and Copy menu looked right on it.

### Security

- `inkboard snapshot` refuses to write inside a git work tree, and Git now ignores every PNG outside `docs/images/` and the command's temporary file, so that a picture of
  your tablet is not committed by accident.
- `opentelemetry-api`, which FastAPI brings in, had a weakness: somebody could keep the server busy with a long `traceparent` header. It is locked at 1.45.2, which closes
  it. (GHSA-mf5v-w3w3-f6cg)

## [0.1.0] - 2026-10-27

The first public release.

### Added

- **Sketch:** the pen of the reMarkable 2, read over SSH and drawn live in a browser page on `127.0.0.1`. The line width follows the pressure. There is a Vertical and a
  Horizontal view for portrait and landscape, a counter of strokes, and Clear. It connects again by itself after the tablet has slept.
- **Screen:** the tablet's own screen a moment after the pen lifts, only read, over the same SSH login. It works on firmware 3.24 and 3.29 and refuses any other. Refresh
  fetches a picture at once, and Copy menu decides whether the toolbar is in the exported picture.
- **Image export:** Copy image puts a PNG on the clipboard for an AI chat, and Save PNG downloads it, at the size of the tablet's screen and in either view.
- **USB or Wi-Fi:** the cable when it is in, the tablet's Wi-Fi when it is not, with a change in seconds and by itself. The Wi-Fi address is remembered from the tablet's own
  report, listed in `INKBOARD_WIFI_ADDRESSES`, or found by an opt-in search for the tablet's MAC. Every connection over Wi-Fi checks the tablet's host key before
  the login key is offered.
- **Commands:** `serve`, which can also replay a recording, `record`, `probe`, which finds the pen device, the record size and the orientation, and `demo`.
- **Settings** from `INKBOARD_*` environment variables or a local `.env`, with `.env.example` as the list.
- **Backup of the tablet:** `scripts/tablet_backup.py` copies and verifies the whole storage and the files of `/home` and `/etc`, and can restore one file as a test.
- **A unit file for the tablet** in `contrib/`, which turns login by password off for SSH over Wi-Fi alone, and a runbook for the setup.

[Unreleased]: https://github.com/xanthar/ReMarkable-InkBoard/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/xanthar/ReMarkable-InkBoard/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/xanthar/ReMarkable-InkBoard/releases/tag/v0.1.0
