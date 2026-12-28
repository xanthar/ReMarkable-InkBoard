# ADR 0004: A command saves the Screen view as a PNG, as a client of `serve`

- **Status:** accepted
- **Date:** 26-11-2026
- **Decided by:** the owner
- **Replaces:** [ADR 0002](0002-read-the-screen-from-xochitl-memory.md), point 5, and when a frame is held and who is given it, under its Consequences
- **Builds on:** [ADR 0003](0003-usb-or-wifi-link.md)

## Context

inkboard is for handing a page that is drawn by hand to an AI agent. Until 0.1.0, that meant Copy image or Save PNG on the page, and pasting the image
into the agent's chat. An agent that can run a command should be able to fetch the current page itself, as often as the user redraws,
without the page open and without copy and paste. The image must be the one that the page exports from the Screen view: the tablet's
own screen, with the menu painted white and a landscape page turned upright.

The code kept these rules until then: the screen is read only when the WebSocket, whose Origin is checked, asks for it. A frame is served only to the
page's own request from the same origin. And the server never writes a frame to disk.

## Decision

1. **`inkboard snapshot --out FILE` is a local client of a running `serve`.** It connects to `ws://127.0.0.1:<port>/api/v1/ws` with
   `Origin: http://127.0.0.1:<port>` and sends `screen on`. It takes a frame only after an `updating` that reached it, so the frame was
   grabbed after it connected. A `ready` from a grab that was already running is answered with one `refresh`.
2. It fetches the frame once from `GET /api/v1/screen/frame`, checks its size, its number and its headers, sends `screen off`, and closes the
   connection before it encodes anything.
3. It paints the menu white, turns a `landscape-*` frame a quarter turn clockwise, as the page's Horizontal view does, and writes an 8-bit RGB PNG with only
   IHDR, IDAT and IEND, through a temporary file beside the target and one rename. The encoder is `zlib` from the standard library.
4. It prints one line on success, and one line that starts with `snapshot:` and an exit code on failure. The error message for the screen gets a
   field `kind`, so that the command can tell a tablet that is not connected from a read that failed.
5. It refuses an `--out` inside a git work tree.
6. The screen is read only while a page shows Screen or a command runs, and only when the WebSocket asks for it: after the pen rests, on Refresh, when Screen is chosen or the view is switched,
   after a new connection, and when the command asks, one read at a time. The server holds a frame in memory only while a page shows Screen or a command runs, and serves it
   to inkboard's own page or command. It writes it to no disk. It reaches one only when the user saves it on the
   page, or through the command, at the path that the user names. How the screen is read stays as ADR 0002 says.

The reason is that this adds no route and no new way into the server. The WebSocket and the frame route were there, and the command
uses them exactly as the page does. `serve` stays the only owner of the link to the tablet, the host keys and `link.json`.

## Options considered

- **A new route that reads the screen and returns a PNG in one request.** Rejected: a request would then have a side effect, a read on the
  tablet, and the server would need an image encoder, which ADR 0002 rejected for the same reason. The frame route keeps its rule of no side
  effect.
- **A command that asks an open page to export its image.** Rejected: it needs an open page, and a way from the server to the export code of that
  page.
- **A command that reads the tablet over SSH by itself, without `serve`.** Rejected: it repeats the choice of link, the handling of host keys and
  `link.json`, which would then have two writers.

## Consequences

- **Nothing new can be reached.** The check of the `Origin` is a defence against other websites in the browser, and not a login. Since 0.1.0,
  any program on the PC could send that header, start a read and fetch the frame. What is new is that a command that comes with inkboard uses that way.
- **The command writes a frame to the disk,** at the path that the user names and nowhere else. The server still writes nothing. The temporary file is
  made for its owner only on Linux and macOS, has the rights of its folder on Windows, and is removed when anything fails.
- **Every open page sees the frame of the command.** Messages about the screen go to every client, so a page in the Screen view shows the frame that the command
  asked for, and any page fetches it once.
- **The command reads at once,** also while the pen is down. What the page reads by itself waits until the pen rests, and its Refresh reads at once too. A picture that is taken in the
  middle of a stroke shows the stroke so far.
- **An error line can carry ssh's own last line,** which may name the tablet's address, into whatever runs the command, such as an agent's
  history.
- **The name of the source** (`usb`, `wifi`, `test-card`) is the last link that any status named during the run. While the link switches, it can name
  the one that the read did not use. `test-card` appears only when no link was seen, which is a replay.
- **An older `serve`** sends no `kind`, and the command then gives exit code 5 for every read that fails. `serve` is started again after inkboard is updated.
