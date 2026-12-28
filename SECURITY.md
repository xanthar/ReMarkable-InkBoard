# Security

inkboard handles two sensitive things: your handwriting, with whatever else is open on the tablet, and root access over SSH to your reMarkable 2. Both are kept on your own PC. They are
protected against other websites in your browser, other devices on your network, and mistakes such as a picture that is committed to Git.

## What is protected, and how

Each protection was taken out of a copy of the code, on 28-12-2026, to see whether a test notices. `Proven by` names the tests that failed then. The most important of what no test noticed is said, too: it is in the code today, but a change could
remove it without a red test.

- **The page stays on your PC.** The server binds to `127.0.0.1`, because the page carries handwriting and has no login. Proven by `tests/test_cli_device.py`. There is no option to bind anywhere else. No test shows that.
- **Another website in the same browser can neither read your strokes nor start a read of the screen.** The WebSocket accepts only the page's own origins, `http://127.0.0.1:<port>` and
  `http://localhost:<port>`, and a missing origin is refused. A request with any other `Host` header is refused, against DNS rebinding. Proven by `tests/test_app.py` and
  `tests/test_live_server.py`. No test shows that the `Host` is checked for the WebSocket too, that the origin `null` and the page's own addresses with `https://` are refused, or that the origins are fixed at the start and never taken from the request.
- **The page runs under a strict Content Security Policy, and cannot be put in a frame on another site.** Proven by `tests/test_live_server.py`, for the policy being there and for the framing. No test shows how strict the rest of it is. Some refusals and errors, such as for a
  malformed path, do not carry these headers. They hold a fixed text and nothing of yours.
- **The frame of the screen is given only to inkboard's own page or command.** `GET /api/v1/screen/frame` refuses a browser request that comes from another site or is not a fetch, is never
  cached, tells the browser to keep it from other origins (`Cross-Origin-Resource-Policy: same-origin`), and has no side effect: a read of the tablet starts only from the WebSocket. A request without the browser's headers,
  such as one from `curl` or `inkboard snapshot`, is let through, because only this PC can reach the port. Proven by `tests/test_app.py`.
- **Handwriting is not logged.** No code passes it to the log. As a second guard, `src/inkboard/core/logging.py` drops the fields that could hold coordinates, pressure or a frame from every log line, by their names (`HANDWRITING_KEYS`), so it does not
  catch handwriting under another name, inside another value or in a text. An error is logged without the values of local variables. Proven by `tests/test_logging.py`, `tests/test_screen.py` and `tests/test_pull.py`, apart from the names `u`, `v`, `p`, `pressure` and `point`. No test shows that `inkboard` switches this on when it starts.
  The logs do carry counts, IDs, network addresses and what ssh says.
- **The page and `inkboard snapshot` do not log at all,** and show at most the name of an unexpected error. Proven by `tests/test_pull.py` for the error of the command. No test shows the rest.
- **The server writes no frame to disk.** No test shows it. It holds a frame in memory only while a page or `inkboard snapshot` shows the Screen view. Proven by `tests/test_screen.py`.
- **A picture is not committed by accident.** `inkboard snapshot` refuses a path inside a git work tree. Proven by `tests/test_pull.py`. A linked work tree is refused too, and no test shows that. It looks for `.git` in the folders above the file, so it does not see a work tree whose git folder lies elsewhere
  (`core.worktree`), as some keep their dotfiles. The command writes nowhere else than the path that you name, and prints nothing of the picture. No test shows that.
- **Nothing is installed on the tablet for the pen or the screen, and both are only read.** Every command that runs there is fixed text that the code builds from checked settings, and never a setting that can hold any
  command. Proven by `tests/test_config.py`, `tests/test_sources.py` and `tests/test_cli_device.py` for the settings, the pen and `probe`. No test shows that the command for the screen only reads, or that a host name that begins with `-` is refused.
- **Programs on the PC are started with a list of arguments, without a shell.** `bandit` in CI refuses the other way. Besides the ssh client that `INKBOARD_SSH_BIN` names, `serve` starts only two fixed reads of Windows, for the search on Wi-Fi: `arp.exe -a`, and one
  `Get-NetAdapter` query, a fixed text that `powershell.exe` runs. Proven by `tests/test_discovery.py` for the two reads.
- **Over Wi-Fi, the tablet proves who it is before your key is offered.** Each connection of `serve` checks the host key that is stored for the tablet, with `StrictHostKeyChecking=yes`, and never writes to `known_hosts`. An address that fails is
  skipped for ten minutes. Proven by `tests/test_sources.py`, `tests/test_screen.py` and `tests/test_link.py`, apart from two things that no test notices: that the pen stream of `serve` uses these options, and the length of the ten minutes. A device with another key ends ssh before
  the login: that was seen with the ssh client of Windows, and no test shows it. The strokes and the screen cross the network inside SSH.
- **Only private LAN addresses are used for Wi-Fi.** A public address is refused, so that a typing error cannot send the pen stream elsewhere. Proven by `tests/test_config.py` and `tests/test_link.py`. `link.json` holds up to two such addresses and a
  time for each, and nothing else. No test shows that.
- **The network is searched only when you ask for it.** The search runs when you have set your tablet's MAC, never while the cable is in, and never over a VPN. Proven by `tests/test_link.py` and `tests/test_discovery.py`. It contacts the SSH port only on the device with that
  MAC, and searches only the networks of physical adapters. No test shows that.

## Known limits

- **Any program on the same PC can read the strokes and the screen.** The page has no login, because it never leaves `127.0.0.1`. That is right for a personal PC. On a shared one, another user or process can connect to
  the page, start a read and fetch the frame, exactly as `inkboard snapshot` does. The check of the origin keeps other websites out. It is not a login, since a local program can send any origin.
- **There is no protection against forged requests (CSRF) and no limit on their number.** The page has no forms, and its only actions, Clear and turning Screen on, off or refreshing it, are messages behind
  the check of the origin. Serving to other machines would need a login, that protection and a limit, so do not put inkboard behind a proxy.
- **A screen picture shows whatever is open on the tablet,** also another notebook, or the file library with its thumbnails. Look before you copy it into a chat.
- **An open page keeps the last screen picture in its memory,** also after you go back to Sketch. Close the tab to be rid of it.
- **The check of a frame does not recognise every wrong read.** It refuses a frame of the wrong size or with a pixel that is not opaque. When a firmware update moves the screen in memory, other opaque memory of the tablet's app could be shown as a picture on your page, or be saved by `inkboard snapshot`. Look at the first picture after an update before you give one to an agent.
- **A snapshot is a file.** It stays where you put it until you delete it, and an agent that reads it may keep a copy in its history. The line of a snapshot that fails can hold ssh's last line, which may name the
  tablet's address.
- **Copy image uses the clipboard of the system.** With clipboard history on (Win+V on Windows), every copied picture stays there until you clear it. Save PNG writes to your Downloads folder. The page never
  reads the clipboard. No test shows that.
- **`probe`, `record` and the backup use your own SSH configuration as it is.** They check the stored host key the way `ssh remarkable` does. Only `serve` adds the stricter options above. ssh can then add a key to `known_hosts`, and a configuration that accepts unknown keys
  accepts them here too. Run them over the USB cable.
- **The address of the tablet is tried on whatever network the PC is on.** `serve` tries the remembered and the listed addresses there, on the SSH port. The check of the host key applies.
- **The SSH key has no passphrase,** because inkboard runs ssh without anybody to type one. Use a key for the tablet alone, tied to one host entry, or load one with a passphrase in your SSH agent.
  [The runbook](docs/operations/device-setup.md#d3-log-in-with-a-key) has both.
- **SSH over Wi-Fi opens port 22 on every network that the tablet joins.** It is optional, and a change to the tablet. By default it also accepts the root password.
  [The runbook](docs/operations/device-setup.md#d3b-turn-on-ssh-over-wi-fi) turns passwords off for Wi-Fi only.
- **A firmware update turns passwords over Wi-Fi on again,** until the unit file is [installed again](docs/operations/device-setup.md#after-a-tablet-firmware-update).
- **A recording is handwriting too.** `record` writes to `recordings/` in the folder where you start it. Git ignores that folder in this repository, and nowhere else. `record` does not refuse any place.
- **A backup of the tablet holds secrets,** such as Wi-Fi passwords, cloud tokens and SSH host keys, and every notebook. `scripts/tablet_backup.py` makes the folder readable by its owner only on Linux and macOS. On Windows, it
  has the rights of the folder you choose, which is normally in your user profile. The script refuses a place inside a git repository, with the same exception as a snapshot. Keep the backup on your PC.

## Reporting a security problem

Please do not open a public issue. Report it privately on GitHub: <https://github.com/xanthar/ReMarkable-InkBoard/security/advisories/new>.
If you cannot use GitHub, write to moppleit@hotmail.com.

Include what you found, the version or commit, how to repeat it, and what somebody could do with it. We answer as soon as
we can, and a fix follows when the problem is understood. Please wait with publishing it until then. We name you in the
advisory, unless you prefer not to be named.

Fixes go to the latest release.
