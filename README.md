# inkboard

**Draw on your reMarkable 2, watch every stroke appear on your PC as you write, and paste the drawing into an AI chat with one click.**

[![CI](https://github.com/xanthar/ReMarkable-InkBoard/actions/workflows/ci.yml/badge.svg)](https://github.com/xanthar/ReMarkable-InkBoard/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python 3.13](https://img.shields.io/badge/python-3.13-blue.svg)
![reMarkable 2, firmware 3.24 and 3.29](https://img.shields.io/badge/reMarkable%202-firmware%203.24%20%7C%203.29-555.svg)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-0078D6.svg)

![The inkboard page in the Sketch view, connected over USB, showing a diagram drawn live on the tablet: tablet, inkboard, AI chat and Mermaid joined by arrows](docs/images/inkboard.png)

inkboard is a live drawing board for the reMarkable 2. What you draw appears in a browser page on your PC while you write, and the page can also show the tablet's own screen a moment after you lift the pen. One click copies the drawing as a PNG, ready to paste into Claude, ChatGPT or any
other chat that takes images, where the AI can review your sketch or turn it into Mermaid, text or code. It installs nothing on the tablet to do this, and uses the USB cable or the tablet's Wi-Fi.

## Why you might want it

Drawing an idea is often quicker than describing it, and inkboard removes the steps between the tablet and the chat.

- **Sketch an idea and hand it to an AI.** Draw a flow, a rough architecture or a screen layout, and ask for a review, a Mermaid diagram, a description or code.
- **A whiteboard for calls.** The page is an ordinary browser tab. Share it in a video call, and the others see each stroke as you make it.
- **The tablet on a bigger screen.** Show a page to somebody at your desk, with erasing, typed text and the menus.
- **A clean picture of a page,** at the tablet's own resolution, with or without its toolbar.

## What it does

- **Sketch** draws your pen strokes the moment they happen, and the line follows the pressure of the pen. It shows only what the pen does, so erasing, selections, text and page turns are not part of it.
- **Screen** shows the tablet's own screen a second or two after you lift the pen, with everything on it.
- **Copy image** and **Save PNG** give you what is showing, at the size of the tablet's screen.
- **`inkboard snapshot`** lets an agent that runs commands fetch the picture itself, as often as you redraw, without the page open.
- **USB or Wi-Fi:** it follows the tablet from the cable to the Wi-Fi and back by itself. Wi-Fi is an optional step in the setup.

## Status

inkboard is used on Windows with a reMarkable 2 on firmware 3.24 and 3.29, and can be used now.

- **Other systems have not been tried.** The code is plain Python, and its tests run on Linux and Windows. Nobody has used it live on Linux or macOS, and the search for the tablet on Wi-Fi works on Windows only.
- **Other tablets have not been tried:** the reMarkable 1 and the reMarkable Paper Pro.
- **Screen needs a firmware version that was measured,** 3.24 or 3.29. A firmware update can stop it until [the new version is measured](ROADMAP.md#r-9-screen-works-on-more-firmware-versions). Sketch needs only root SSH, so it is likely to work on nearby versions.
- **Screen is not live video.** It shows a picture when the pen rests, and each takes about a second.
- **The toolbar is left out of a picture only in [the right-handed layout](ROADMAP.md#r-8-copy-menu-knows-the-left-handed-toolbar).** With any other, it stays, and the page says so.
- **One user, one PC.** There is no login, because the page never leaves `127.0.0.1`.
- **After an update of inkboard, start `serve` again.** On Windows, [`uv run` can fail beside a `serve` from before the update](ROADMAP.md#r-1-uv-run-works-beside-a-running-serve-after-an-update).

inkboard is an independent project. It is not made, endorsed or supported by reMarkable AS, and "reMarkable" is their trademark.

## Quick start

You can try it without a tablet, with the pen recording that comes with the tests. You need [uv](https://docs.astral.sh/uv/), which fetches Python 3.13 by itself, and Git. These commands work in PowerShell and in a shell on Linux or macOS:

```shell
git clone https://github.com/xanthar/ReMarkable-InkBoard.git
cd ReMarkable-InkBoard
uv sync --locked
uv run inkboard serve --source replay --replay tests/fixtures/rm2-sample.bin --loop
```

Open <http://127.0.0.1:8000>. Sketch draws a circle, a square and the word "inkboard", and Screen shows a synthetic test card. Stop it with Ctrl+C.

## Setup

To use your own tablet, you need:

- a **reMarkable 2** and its USB cable. The version of its firmware is under **Menu → Settings → Software → Version**
- **Windows 10 or later** with its OpenSSH client. If it is missing, add **OpenSSH Client** under **Settings → Optional features**
- **PowerShell 7.3 or later** for the commands (`winget install Microsoft.PowerShell`), and uv (`winget install astral-sh.uv`)
- **a current Chrome or Edge** for Copy image. Any modern browser can show the page and save a PNG

The setup is done once, over the cable. Read [Security and privacy](#security-and-privacy) first, because it uses root access to your tablet. Each step is a section of [the runbook](docs/operations/device-setup.md):

1. [Log in once](docs/operations/device-setup.md#d2-log-in-for-the-first-time) with the password that the tablet shows, and accept its host key.
2. [Make a key](docs/operations/device-setup.md#d3-log-in-with-a-key) for the tablet alone, install it there, and add one host entry to your SSH configuration.
3. [Measure the pen](docs/operations/device-setup.md#d4-measure-the-pen) with `uv run inkboard probe`.

That is all for the cable. To use Wi-Fi as well, [back up the tablet](docs/operations/device-setup.md#d8-back-up-the-whole-tablet) and then [turn on SSH over Wi-Fi](docs/operations/device-setup.md#d3b-turn-on-ssh-over-wi-fi). That is a change to the tablet, and optional.

## Usage

Wake the tablet, run `uv run inkboard serve` in the repository folder, and open <http://127.0.0.1:8000>. The status chip says **Connected · USB** or **Connected · Wi-Fi**.

| You want to | Do this |
|---|---|
| See your strokes at once | pick **Sketch** |
| See the tablet as it is, with what was erased, typed or moved | pick **Screen**. Press **Refresh** after a page turn |
| Draw with the tablet in landscape | set the document to landscape on the tablet, and switch the page to **Horizontal** |
| Hand the drawing to an AI chat | press **Copy image** and paste it. In Claude Code in a Windows terminal, paste with **Alt+V** |
| Let an agent fetch it | `uv run inkboard snapshot --out FILE`, while `serve` runs. See [the guide for agents](docs/driving-inkboard.md) |
| Draw on the page without ink in the notebook | choose the selection tool on the tablet first |
| Use another port | `uv run inkboard serve --port 8010` |
| Update inkboard | stop `serve`, run `git pull --ff-only` and `uv sync --locked`, start `serve` again, and load the page with Ctrl+Shift+R |
| Find out what is wrong | look the text of the chip up in [the runbook](docs/operations/device-setup.md#start-here) |
| Go on after a firmware update of the tablet | [follow the checks](docs/operations/device-setup.md#after-a-tablet-firmware-update). With SSH over Wi-Fi on, do it at once: the update lets passwords in again |
| Stop using it | [remove it](docs/operations/device-setup.md#remove-inkboard) from the PC and the tablet |

## How it works

1. inkboard starts the SSH client of your PC and reads the raw data of the tablet's pen as it is written.
2. It turns the data into strokes, turns them upright, and sends them to the page in your browser.
3. When you show Screen and the pen rests, a second, short SSH command reads one picture of the screen from the memory of the tablet's own app. Its size and pixels are checked before it is shown. That stops a read of the wrong size or with a pixel that is not opaque, but [not every wrong one](SECURITY.md#known-limits).
4. Before every connection, it chooses the way to the tablet: the cable when it is in, and otherwise Wi-Fi.

The parts and how they fit together are in [docs/architecture.md](docs/architecture.md).

## Security and privacy

- **The page stays on your PC.** It is served on `127.0.0.1` only, and another website in your browser cannot read it. Any program on the same PC can.
- **Your handwriting is never logged,** and leaves the page only when you copy it, save it, or run `inkboard snapshot`.
- **A picture of the screen shows whatever is open on the tablet,** also another notebook. Look before you paste it. If clipboard history is on, copied pictures stay there.
- **It uses root access to your tablet, and only reads.** The key for it has no passphrase, unless you use an SSH agent.
- **SSH over Wi-Fi is your choice.** It opens a port on every network that the tablet joins, and the setup turns passwords off for it. inkboard searches your network for the tablet only when you have told it the tablet's MAC.

The rest is in [SECURITY.md](SECURITY.md).

## Documentation

| Looking for | Read |
|---|---|
| Setting up the tablet, faults, firmware updates, backup and removal | [docs/operations/device-setup.md](docs/operations/device-setup.md) |
| What each button does, the exact picture, and how USB or Wi-Fi is chosen | [docs/page-and-link.md](docs/page-and-link.md) |
| Commands, options and settings | [docs/cli.md](docs/cli.md) |
| Using inkboard from a script or an agent | [docs/driving-inkboard.md](docs/driving-inkboard.md) |
| How it compares with other tools | [docs/comparison.md](docs/comparison.md) |
| How it is built, and why | [docs/architecture.md](docs/architecture.md) and [docs/adr/](docs/adr/) |
| What changed | [CHANGELOG.md](CHANGELOG.md) |
| What is open, and where it leads | [ROADMAP.md](ROADMAP.md) |

## Development

How to set up, which checks to run and what to follow is in [AGENTS.md](AGENTS.md), for people and agents alike.
How to send a change is in [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE).
