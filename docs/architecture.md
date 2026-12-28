# Architecture

inkboard is a small Python service (FastAPI, run by uvicorn) and one static page, on the user's own PC. It reads the pen of a reMarkable 2 over SSH, turns the raw records into strokes and sends them to the page. When asked, it also reads one frame of the tablet's screen,
for the page or for the command `inkboard snapshot`. It calls the PC's own SSH client and nothing on the internet. The user's browser calls it, and so does an agent through the command.

## The whole

Every arrow points the way the data goes. Notice that all contact with the tablet goes through the PC's ssh, over one link that the service chooses, and that the command gets its picture from the service and never from the tablet.

```mermaid
flowchart LR
    accTitle: inkboard between the tablet, the browser and an agent
    accDescr: The tablet's pen and screen reach the service on the PC through ssh. The service gives strokes and frames to the page in the browser, and frames to the snapshot command, which writes a PNG file.

    subgraph tablet["reMarkable 2"]
        direction TB
        pen["Pen device"]
        xochitl["Screen in the memory of xochitl"]
    end
    subgraph pc["The user's PC"]
        direction LR
        ssh["ssh, over USB or Wi-Fi"]
        subgraph serve["inkboard serve"]
            direction TB
            source["Pen source"]
            hub["Hub"]
            screen["Screen reader"]
        end
        page["Page in the browser"]
        command["inkboard snapshot"]
        file[("PNG file")]
    end

    pen --> ssh
    xochitl --> ssh
    ssh --> source
    ssh --> screen
    source --> hub
    hub --> page
    screen --> page
    screen --> command
    command --> file
```

The link between them, USB or Wi-Fi, is chosen by a part of `serve` that is not in the picture.

## Parts

### The service

- **Commands** (`src/inkboard/cli.py`): `serve`, `snapshot`, `record`, `probe` and `demo`. `serve` always binds to `127.0.0.1`.
- **Web app** (`src/inkboard/app.py`): the WebSocket, the route for a frame, the health addresses and the static files, with the checks of `Host`, `Origin` and Fetch Metadata and the security headers in front of them.
- **Pen source** (`src/inkboard/services/sources.py`): keeps one ssh process running that streams the pen device, and starts it again when it ends. It also builds every ssh command line. A replay of a recording takes its place without a tablet.
- **Link** (`src/inkboard/services/link.py`): chooses USB or Wi-Fi before every connection, watches the cable, remembers the tablet's address in `link.json`, and decides when the network may be searched. It only offers a place to try: ssh proves that it is the
  tablet.
- **Search** (`src/inkboard/services/discovery.py`): finds the tablet by its MAC on the PC's own networks, on Windows only.
- **Strokes** (`src/inkboard/services/events.py`, `src/inkboard/services/strokes.py`, `src/inkboard/services/geometry.py`): decode the raw records, make strokes of them, and turn the digitizer's units into those of an upright page. Hovering is ignored. When the tablet says that it dropped events (`SYN_DROPPED`), or the connection was replaced, the open stroke ends and the pressure decides whether the pen is down, because the
  touch that began may have ended unseen. Otherwise a hovering pen would draw.
- **Hub** (`src/inkboard/services/hub.py`): holds the strokes of the page, defines the messages of the WebSocket, and sends each one to every client. It tells the screen reader when the pen goes down and up.
- **Screen reader** (`src/inkboard/services/screen.py`): decides when to read, reads one frame over ssh, checks it, and recognises the tablet's menu by its icons. It keeps the newest frame in memory only while somebody shows Screen. In a replay, a synthetic test card
  takes the place of the tablet.

### Around it

- **Page** (`src/inkboard/static/`): draws the strokes and the frame, and makes the exported picture. Sketch has one drawing path for the page and the export, so that the lines are the same. Only the colours differ. It loads nothing from the internet.
- **Snapshot** (`src/inkboard/services/pull.py`): a client of a running `serve`. It asks for a new frame the way the page does, and turns it into a PNG file itself, with the standard library.
- **Probe** (`src/inkboard/services/probe.py`): finds the pen device, the size of a record and the orientation, for the setup.
- **Backup** (`scripts/tablet_backup.py`): copies the tablet's whole storage and verifies it. It is not part of the package, and uses the user's own host entry as it is written, like `probe` and `record`.
- **Unit file for the tablet** (`contrib/`): turns passwords off for SSH over Wi-Fi. A person installs it.

Settings (`src/inkboard/core/config.py`) are special in one way: the host and the pen device end up in an ssh command line, so both are held to strict patterns.

## What it needs from where it runs

- An OpenSSH client, and a host entry with a key that works without a question. [The runbook](operations/device-setup.md) sets both up.
- A reMarkable 2 with root SSH. Screen also needs a firmware version that was measured.
- A folder for `link.json`, in the user's own profile. There is no database and no other state: the strokes live in memory, and are gone when `serve` stops.

## How the main flows run

### A stroke is drawn

1. `serve` starts the pen source, which asks the link for a route before every connection: [USB first, then the known Wi-Fi addresses, then the search](page-and-link.md#usb-and-wi-fi).
2. ssh runs a fixed command on the tablet. It writes a marker to stderr, then the tablet's own Wi-Fi address, and then becomes `dd` on the pen device. The marker means "connected", the address goes to `link.json`, and the last other line on stderr becomes the status on the page when the connection never came up. When it did, the page says `connection lost`, and the line goes to the log.
3. One thread reads the raw records and decodes them, and hands them over to the asyncio loop.
4. The hub makes strokes of them, turns them upright, gathers points for `INKBOARD_BATCH_MS` and sends them over the WebSocket. The page draws only what is new.
5. When the connection ends, the hub ends the open stroke, so that nothing joins it to the next one. The pen source waits 1, 2 and then 3 seconds and tries again. When the cable goes in or out, the link's watcher ends the connection on purpose, and there is no
   wait.
6. A browser tab that falls more than 1,000 messages behind is closed with code 1013. It connects again and gets the whole page.

### The screen is shown

1. A client sends `screen on` over the WebSocket. The reader takes a frame at once, half a second after each time the pen lifts, on Refresh, and when the pen stream connects again. It never begins because the pen went up while the pen is down again, and takes one frame at a time.
2. One ssh run, on the link that the pen stream uses, checks the firmware on the tablet, copies one frame out of the app's memory, and compresses it.
3. The frame is accepted only with the exact size and full opacity on every pixel. Its colours are put in order, and the layout of the menu is recognised.
4. Every client gets `screen updating`, and then `screen ready` with the number of the frame, or `screen error` with a text and a `kind`: `no_link`, `timeout`, `ssh`, `ssh_missing`, `firmware`, `no_xochitl`, `no_map`, `read`, `size` or `not_image`.
5. The page fetches the frame from `GET /api/v1/screen/frame` and draws it. When the last client leaves Screen, the frame is dropped.

### A command saves the screen

1. `inkboard snapshot` connects to the WebSocket with the page's origin and sends `screen on`.
2. It waits for a `screen updating` and then a `screen ready`, so that the frame was read after it asked. A `ready` without an `updating` before it is from an older read, and is answered with one `refresh`.
3. It fetches the frame once, sends `screen off` and closes the connection.
4. It paints the menu white, turns a landscape page clockwise, and writes a PNG through a temporary file. [The contract](driving-inkboard.md) has its line and exit codes.

## Rules that always hold

A change that must break one of these is a design decision with an ADR of its own. `Proven by` names a test that was seen to fail, on 28-12-2026, when the rule was broken in a copy of the code.

- **Pen sources run in threads, and never as subprocesses of asyncio.** A Selector loop on Windows cannot start them. They hand over with `call_soon_threadsafe`, through `Hub.callbacks`. No test shows it.
- **Both loops of a WebSocket, for sending and receiving, run in one anyio task group.** Plain asyncio tasks take no part in how Starlette cancels, and broke the shutdown. No test shows it.
- **The types of the static files are set in `src/inkboard/app.py`.** It looks superfluous. Windows can say that `.js` is `text/plain`, and with `nosniff` the browser then refuses the script. Proven by `tests/test_app.py` for `.js`, but only on a PC where Windows says the wrong type. On others, the test may pass without the rule.
- **ssh never gets a terminal (`-t`).** One would change bytes in the stream. Proven by `tests/test_sources.py`.
- **The text of the screen command has no `"`, `\`, `%` or line break.** Windows would change it on the way to ssh. Proven by `tests/test_screen.py`.
- **The firmware is checked on the tablet before any memory is read,** because the place in memory is a measurement for each version. Proven by `tests/test_screen.py` for the check being there, its place before the read, and its versions. The test only reads the text of the command, so it does not notice a check
  that is there and does not work. Try a change of it in a shell.
- **A frame that fails its checks never reaches the page.** The place in memory can move, and the page would then show, or an agent get, something that is not the screen. Proven by `tests/test_screen.py` for a frame that is too short or not opaque. The checks do not recognise every wrong read: a place that has moved by whole pixels, with opaque memory around it, passes.
- **The Sketch export is made in the page, and the Screen export in the page or in the command,** never in the server, which has no image library. `tests/test_pull.py` ties the pixels of the command to a stored hash of the page's. Proven by that file for a change in the command. No test
  notices a change in the page, so both exports are checked by hand: [Sketch](operations/maintenance.md#prove-that-the-sketch-export-is-unchanged) and [Screen](operations/maintenance.md#check-or-renew-the-hash-of-the-screen-export).
- **The page and `src/inkboard/services/pull.py` never log,** and show only the name of an unexpected error, never its text, because the text could hold a part of the picture. Proven by `tests/test_pull.py` for the error of the command. No test shows the rest.
- **An error is logged without local variables.** `rich` comes in with the development tools, and structlog then prints every local variable of an error, also a frame or a list of points. So `src/inkboard/core/logging.py` sets `plain_traceback`. Proven by
  `tests/test_logging.py`.
- **A search that stops at a limit says so on the page.** Otherwise the user would believe that the tablet is not there. Proven by `tests/test_discovery.py`.
- **`tests/fixtures/demo.bin` is generated and never edited.** Proven by `tests/test_cli.py`.

What protects against people or programs that should not get in is in [SECURITY.md](../SECURITY.md).

## Good to know

- **A tablet that sleeps does not answer,** over USB or Wi-Fi. While it sleeps on the cable, the PC keeps its cable address, so the watcher cannot see that it sleeps. The pen stream's own connection does.
- **With the cable out, Windows sends traffic for `10.11.99.1` to the LAN.** A TCP check of the USB address would then leave the PC, so the watcher asks only the PC's routing table, and sends nothing.
- **Windows tells of a refused connection only after about 2 seconds,** because it tries twice more. The check of a port therefore waits 3. A shorter wait would make "SSH is off" look like "no answer".
- **A `dd` can live on the tablet after its connection.** It sees a closed pipe only when it writes, so it ends when the pen next moves, and later when the connection broke while the tablet slept. Several readers can read the pen device at once, so it does no harm.
- **The SSH client of Windows cannot share a connection,** so each read of the screen opens a new one. That is about 0.5 of the 0.85 seconds that it takes.
- **The place of the screen in memory belongs to a firmware version.** It moved from 3.23 to 3.24.
- **What is special for Windows is tried there:** the ssh client in System32, the process group of the ssh processes, the text of the screen command, the types of the static files, the reads of the search, and the slow refusal. CI runs the tests on Windows and Linux, and
  on Linux they meet fakes. They have also run with a real tablet on Windows.

## Documentation

| Looking for | Read |
|---|---|
| Why it is built this way | [docs/adr/](adr/) |
| What the page does, the exact export, and the order of the links | [page-and-link.md](page-and-link.md) |
| Commands, options and settings | [cli.md](cli.md) |
| The contract of `inkboard snapshot` | [driving-inkboard.md](driving-inkboard.md) |
| Setup, faults, backup and measuring a firmware | [operations/device-setup.md](operations/device-setup.md) |
| Checks of the export, and a release | [operations/maintenance.md](operations/maintenance.md) |
