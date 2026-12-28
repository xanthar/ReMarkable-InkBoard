# Security

inkboard handles two sensitive things: your handwriting, with whatever else is open on the tablet, and root access over SSH to your reMarkable 2. Both are kept on your own PC. They are
protected against other websites in your browser, other devices on your network, and mistakes such as a picture that is committed to Git.

## What is protected, and how

- **The page stays on your PC.** The server binds to `127.0.0.1`, and there is no option to bind anywhere else, because the page carries handwriting and has no login. Tested by
  `tests/test_cli_device.py`, not seen to fail.
- **Another website in the same browser can neither read your strokes nor start a read of the screen.** The WebSocket accepts only the page's own origins, `http://127.0.0.1:<port>` and
  `http://localhost:<port>`. They are fixed at the start and never taken from the request, and a missing origin is refused. Any other `Host` header is refused, against DNS
  rebinding. Every answer carries a strict Content Security Policy and headers against framing. Tested by `tests/test_app.py` and `tests/test_live_server.py`, not seen to
  fail.
- **The frame of the screen is given only to inkboard's own page or command.** `GET /api/v1/screen/frame` refuses a browser request that comes from another site or is not a fetch, is never
  cached, and has no side effect: a read of the tablet starts only from the WebSocket. A request without the browser's headers, such as one from `curl` or `inkboard snapshot`, is let
  through, because only this PC can reach the port. Tested by `tests/test_app.py`, not seen to fail.
- **Handwriting is never logged.** Coordinates, pressure and frames are removed from every log line, whatever the code passes on, and an error is printed without the values of local variables. The logs do carry
  counts, IDs, network addresses and what ssh says. Tested by `tests/test_logging.py`, not seen to fail.
- **The server never writes a frame to disk.** It is held in memory only while a page or `inkboard snapshot` shows the Screen view. The command writes it as a PNG at the path that you name, never inside a git work
  tree, and prints nothing of the picture. Tested by `tests/test_screen.py` and `tests/test_pull.py`, not seen to fail. No test shows that the server writes nothing.
- **Nothing is installed on the tablet for the pen or the screen, and both are only read.** Every command that runs there is fixed text that the code builds from checked settings, and never a setting that can hold any
  command. Tested by `tests/test_config.py`, `tests/test_sources.py` and `tests/test_screen.py`, not seen to fail.
- **Programs on the PC are started with a list of arguments, and never with text for a shell to read.** Besides ssh, `serve` starts only two fixed reads of Windows, for the search on Wi-Fi: `arp.exe -a`, and one
  `Get-NetAdapter` query through `powershell.exe`. Tested by `tests/test_discovery.py`, not seen to fail.
- **Over Wi-Fi, the tablet proves who it is before your key is offered.** Each connection checks the host key that is stored for the tablet, with `StrictHostKeyChecking=yes`. A device with another key ends ssh
  before the login. inkboard never writes to `known_hosts`, and skips such an address for ten minutes. The strokes and the screen cross the network inside SSH. Tested by `tests/test_sources.py`
  and `tests/test_link.py`, not seen to fail.
- **Only private LAN addresses are used for Wi-Fi.** A public address is refused, so that a typing error cannot send the pen stream elsewhere. `link.json` holds up to two such addresses and their
  times, and nothing else. Tested by `tests/test_config.py` and `tests/test_link.py`, not seen to fail.
- **The network is searched only when you ask for it.** The search runs when you have set your tablet's MAC, never while the cable is in, and never over a VPN. It contacts the SSH port only on the device with that
  MAC. Tested by `tests/test_link.py` and `tests/test_discovery.py`, not seen to fail.

## Known limits

- **Any program on the same PC can read the strokes and the screen.** The page has no login, because it never leaves `127.0.0.1`. That is right for a personal PC. On a shared one, another user or process can connect to
  the page, start a read and fetch the frame, exactly as `inkboard snapshot` does. The check of the origin keeps other websites out. It is not a login, since a local program can send any origin.
- **There is no protection against forged requests (CSRF) and no limit on their number.** The page has no forms, and its only actions, Clear and turning Screen on, off or refreshing it, are messages behind
  the check of the origin. Serving to other machines would need a login, that protection and a limit, so do not put inkboard behind a proxy.
- **A screen picture shows whatever is open on the tablet,** also another notebook, or the file library with its thumbnails. Look before you copy it into a chat.
- **A snapshot is a file.** It stays where you put it until you delete it, and an agent that reads it may keep a copy in its history. The line of a snapshot that fails can hold ssh's last line, which may name the
  tablet's address.
- **Copy image uses the clipboard of the system.** With clipboard history on (Win+V on Windows), every copied picture stays there until you clear it. Save PNG writes to your Downloads folder. The page never
  reads the clipboard.
- **The SSH key has no passphrase,** because inkboard runs ssh without anybody to type one. Use a key for the tablet alone, tied to one host entry, or load one with a passphrase in your SSH agent.
  [The runbook](docs/operations/device-setup.md#d3-log-in-with-a-key) has both.
- **SSH over Wi-Fi opens port 22 on every network that the tablet joins.** It is optional, and a change to the tablet. By default it also accepts the root password.
  [The runbook](docs/operations/device-setup.md#d3b-turn-on-ssh-over-wi-fi) turns passwords off for Wi-Fi only.
- **A firmware update turns passwords over Wi-Fi on again,** until the unit file is [installed again](docs/operations/device-setup.md#after-a-tablet-firmware-update).
- **A backup of the tablet holds secrets,** such as Wi-Fi passwords, cloud tokens and SSH host keys, and every notebook. `scripts/tablet_backup.py` makes the folder readable by its owner only on Linux and macOS. On Windows, it
  has the rights of the folder you choose. The script refuses a place inside a git repository. Keep the backup on your own storage.

## Reporting a security problem

Please do not open a public issue. Report it privately on GitHub: <https://github.com/xanthar/ReMarkable-InkBoard/security/advisories/new>.
If you cannot use GitHub, write to moppleit@hotmail.com.

Include what you found, the version or commit, how to repeat it, and what somebody could do with it. We answer as soon as
we can, and a fix follows when the problem is understood. Please wait with publishing it until then. We name you in the
advisory if you want.

Fixes go to the latest release.
