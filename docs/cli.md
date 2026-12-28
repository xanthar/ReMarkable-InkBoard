# Commands and settings

Every command of inkboard with its options, the two health addresses, and every setting. How a script or an agent uses
`inkboard snapshot` is in [driving-inkboard.md](driving-inkboard.md).

## Commands

Run them from the repository folder, because `.env` is read from the folder you start inkboard in.

| Command | What it does |
|---|---|
| `uv run inkboard serve` | serves the live page on `http://127.0.0.1:8000` |
| `uv run inkboard serve --source replay --replay FILE` | plays a recording instead of the tablet. Screen shows a synthetic test card |
| `uv run inkboard snapshot --out FILE` | saves the tablet's screen as a PNG, from a running `serve` |
| `uv run inkboard record` | saves the raw pen stream, for a test or a bug report |
| `uv run inkboard probe` | finds the pen device, the size of its records and the orientation |
| `uv run inkboard demo --out FILE` | writes a synthetic pen recording |
| `uv run python scripts/tablet_backup.py DEST` | backs up the whole tablet to the folder `DEST` and verifies it |
| `uv run python scripts/tablet_backup.py DEST --restore-test MEMBER` | restores one file from the backup to `/tmp/restore-test` on the tablet, to prove the backup |

**Which link they use.** Only `serve` chooses between USB and Wi-Fi. `probe`, `record` and `scripts/tablet_backup.py` use the
host entry in `~/.ssh/config` as it is written, which is the USB cable. `snapshot` talks to `serve` and not to the tablet.

### Options

| Command | Option | Default | Meaning |
|---|---|---|---|
| `serve` | `--port` | `INKBOARD_PORT` | the port of the page |
| `serve` | `--event-size` | `INKBOARD_EVENT_SIZE` | the size of one input record, 16 or 24 bytes |
| `serve` | `--source` | `ssh` | `ssh` for the tablet, `replay` for a recording |
| `serve` | `--replay` | none | the recording to play. `--source replay` needs it |
| `serve` | `--speed` | `1` | the speed of a replay. `0` is as fast as possible |
| `serve` | `--loop` | off | plays the recording again and again |
| `snapshot` | `--out` | required | the PNG file to write. See [driving-inkboard.md](driving-inkboard.md) |
| `snapshot` | `--port` | `INKBOARD_PORT` | the port that `serve` runs on |
| `snapshot` | `--timeout` | `30` | how many seconds to wait for a picture |
| `snapshot` | `--turn` | `auto` | `auto`, `none` or `cw` |
| `record` | `--seconds` | `15` | how long to record |
| `record` | `--out` | `recordings/<time>.bin` | the file to write, from the folder you start it in. A recording is handwriting. Git ignores `recordings/` in this repository, and in no other |
| `probe` | `--wait` | `20` | how many seconds to wait for pen data when the record size is measured |
| `probe` | `--tap-timeout` | `30` | how many seconds to wait for each tap on a corner |
| `demo` | `--out` | required | the file to write |
| `demo` | `--event-size` | `16` | the size of one input record, 16 or 24 bytes |

## Is it running

While `serve` runs, a script or an agent can ask two addresses:

| Address | Answers |
|---|---|
| `http://127.0.0.1:<port>/api/v1/health/live` | 200 while the server runs |
| `http://127.0.0.1:<port>/api/v1/health/ready` | 200 and the link in use while the pen stream is connected. Otherwise 503 and the reason |

## Settings

All settings are optional. The defaults for the pen are the values measured on a reMarkable 2.

Put the ones you need in a file named `.env` in the folder you start inkboard in, which is normally the repository folder. Copy
[`.env.example`](../.env.example), which lists them all, and remove the `#` in front of each line you set: a line that starts with
`#` is ignored. Real environment variables win over the file. Git ignores `.env`.

| Variable | Default | Meaning |
|---|---|---|
| `INKBOARD_SSH_HOST` | `remarkable` | the host entry in `~/.ssh/config`: its user, key and known-hosts name. `serve` supplies the address, USB or Wi-Fi, itself |
| `INKBOARD_SSH_BIN` | `C:\Windows\System32\OpenSSH\ssh.exe` on Windows, `ssh` elsewhere | the SSH client |
| `INKBOARD_PEN_DEVICE` | `/dev/input/event1` | the pen's input device on the tablet |
| `INKBOARD_EVENT_SIZE` | `16` | the size of one input record in bytes, 16 or 24 |
| `INKBOARD_ORIENTATION` | `swap_xy,flip_y` | how the raw pen axes map onto the portrait page |
| `INKBOARD_BATCH_MS` | `16` | how many milliseconds points are gathered before they are sent to the page, 4 to 100 |
| `INKBOARD_PORT` | `8000` | the port of the page, 1024 to 65535. The server always binds to `127.0.0.1` |
| `INKBOARD_WIFI_ADDRESSES` | empty | Wi-Fi addresses to try, separated by commas. Private IPv4 addresses on the LAN only, at most 16 |
| `INKBOARD_TABLET_MAC` | none | the address of your tablet's Wi-Fi network card. Without it, inkboard never searches your network |

A value that is not allowed stops `serve`, `probe`, `record` and `scripts/tablet_backup.py` with a long Python error and exit code 1. Its last lines name the setting and what is wrong with it. Hide your values before you share it:
it can show what you wrote. `inkboard snapshot` names only the setting, in one line.

`uv run inkboard probe` measures the three pen settings on your tablet.
