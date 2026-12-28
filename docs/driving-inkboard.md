# Driving inkboard from a script or an agent

How a program that can run commands gets a picture of the tablet's screen with `inkboard snapshot`, as often as the user redraws.
The page need not be open, and nothing is copied or pasted.

## Take a picture

1. See that `serve` runs: `http://127.0.0.1:8000/api/v1/health/live` answers 200. If it does not, the user starts it with
   `uv run inkboard serve` in the repository folder.
2. Run the command from the repository folder, so that `.env` and its `INKBOARD_PORT` apply. `--port` wins over it.

   ```powershell
   uv run inkboard snapshot --out $env:TEMP\page.png
   ```

3. Read the exit code. On 0, open the file that the line on stdout names. On any other, read the line on stderr and the table under
   [When it fails](#when-it-fails).
4. Look at `source` in the line. **`test-card` means that a replay is running, and not the tablet.** Do not describe that
   picture as the user's drawing.
5. Delete the file when it is no longer needed. It shows handwriting, and it stays until somebody deletes it.

The picture shows whatever is open on the tablet, which can be another notebook or the file library with its thumbnails. An agent
that reads the file may keep a copy in its own history.

## The picture

- **It is grabbed after the command started,** and at once, also while the pen is down. A picture taken in the middle of a stroke
  shows the stroke so far.
- **It is what the page's Screen view saves with Copy menu off:** the tablet's own pixels at 1404 × 1872, with the menu painted white, as
  an 8-bit RGB PNG with no metadata.
- **A landscape page is turned** a quarter turn clockwise, to 1872 × 1404. That is `--turn auto`, the default. `--turn none` never
  turns, and `--turn cw` always does.
- **When the layout is not recognised,** the menu stays in the picture and `--turn auto` turns nothing. That happens with a pop-up, in
  the file library, and with the left-handed toolbar.
- **Every open page fetches the same frame,** and a page in the Screen view shows it.

## The file

- It is written to a temporary file beside `FILE`, which is then renamed. A reader never sees half a picture.
- A folder in the path that does not exist is created. A `FILE` that exists is replaced.
- A `FILE` inside a git work tree is refused, because the picture is handwriting and must not be committed. A work tree whose git folder lies elsewhere (`core.worktree`) is not recognised: name another place yourself.

## The line on success

One line on stdout, in UTF-8, with the file last:

```
saved n=12 at=2026-11-26T21:49:05+01:00 layout=landscape-open turn=cw source=wifi file=C:\path\to\page.png
```

It matches this regular expression:

```
^saved n=(\d+) at=(\S+) layout=(\S+) turn=(none|cw) source=(usb|wifi|test-card) file=(.+)$
```

| Field | Holds |
|---|---|
| `n` | the number of the frame in this run of `serve` |
| `at` | the local time when it was grabbed |
| `layout` | `portrait-open`, `portrait-closed`, `landscape-open`, `landscape-closed` or `unknown` |
| `turn` | what was done: `none` or `cw` |
| `source` | `usb`, `wifi` or `test-card`. It is the last link that `serve` named during the run, so while the link is switching it can name the one that the grab did not use |
| `file` | the full path of the file |

## When it fails

One line that starts with `snapshot:` on stderr, nothing on stdout, and one of these exit codes. A wrong option is told by the command
line parser in its own words, also with exit code 2. The line can hold the last line that ssh wrote, which can name the tablet's
address.

| Exit | Meaning | Do this |
|---|---|---|
| 0 | saved | |
| 1 | the file could not be written, or an unexpected error, of which only the type is told | check the path |
| 2 | wrong use: a bad option or setting, a `--timeout` that is not above 0, `FILE` is a folder, or `FILE` is inside a git work tree | correct the command. When the line is not from inkboard but says `failed to remove file … inkboard.exe`, see below |
| 3 | `serve` does not run on that port, or it closed the connection | start `uv run inkboard serve`, or run `snapshot` again |
| 4 | the tablet is not connected or does not answer, or ssh failed, also because of a changed host key | wake the tablet, and check the cable or the Wi-Fi. When the line names the host key, the user follows [the runbook](operations/device-setup.md#replace-the-stored-host-key) |
| 5 | the screen could not be read, for instance because of the firmware, a frame that does not check out, or an ssh client that could not be started | the line says why. See [the runbook](operations/device-setup.md#start-here) |
| 6 | no picture within `--timeout` seconds, 30 by default | wake the tablet and run it again |

**Restart `serve` after inkboard is updated.** A `serve` from before 0.2.0 does not say why a screen could not be read, and the command
then gives exit code 5 for a sleeping tablet too.

**On Windows, `uv run` can fail beside a running `serve`** when the project's files have changed since `serve` was started, as after an update. uv then wants to replace `inkboard.exe`, which `serve` holds open, and ends with
exit code 2 and `failed to remove file`. The user starts `serve` again, or you run `uv run --no-sync inkboard snapshot --out FILE`. See
[R-1](../ROADMAP.md#r-1-uv-run-works-beside-a-running-serve-after-an-update).
