# Working here: inkboard

- **Visibility:** public
- **Changes reach `main` by:** local merge when the owner says so, for the owner's own work. Pull request for everybody else and for Dependabot
- **Goes live:** none after `main`. Users run it from a clone, and a version is released by hand
- **Related repositories:** a skill in a private repository of the owner runs `inkboard snapshot`, reads its line and its exit codes, and points to the runbook. Both are a contract
- **Sensitive data:** handwriting (strokes, coordinates, pressure, frames of the screen), and what belongs to one tablet: its MAC, its addresses, its keys

inkboard is a live drawing board for the reMarkable 2. It reads the pen over SSH and draws every stroke in a browser page on the user's PC (**Sketch**), and shows the tablet's own screen a moment after the pen lifts
(**Screen**). It has one user, on one PC. What it does and how to use it is in [README.md](README.md). This file is for changing it. An agent that shall use it reads
[docs/driving-inkboard.md](docs/driving-inkboard.md).

## Rules

**Always**

- Read the module, its tests and the rule it touches before you change it. Never act on an assumption about the code or the tablet.
- Keep the [rules that always hold](docs/architecture.md#rules-that-always-hold) and the protections in [SECURITY.md](SECURITY.md). A change that must break one is a design decision, and gets an ADR.
- Give every test of a refusal its control: it also shows that the closest legitimate case is accepted. Otherwise a refusal can pass by refusing everything.
- Use only example values in tests and documents: MAC addresses from `00:00:5E:00:53:xx` (RFC 7042), and addresses from `192.168.1.0/24`. The repository is public.
- Keep your own values in `.env`, your own instructions in `CLAUDE.local.md`, and planning notes and reviews in `docs/analysis/`. Claude Code reads `CLAUDE.local.md` right after `CLAUDE.md`. Git ignores all three, and CI refuses a tracked `CLAUDE.local.md`, `*.local.md`, or `.env` in the root folder. The code never has
  such a value as a default.
- Record a change that a user would notice in [CHANGELOG.md](CHANGELOG.md), in the same commit.
- Write the documents in the format of the owner's skill `doc-standards`, and run its check after a change. Without the skill,
  keep the form that each document has, so that they can still be read and checked as one set. The roadmap says how its overview is then
  kept.

**Ask first**

- Before you start on an item in [ROADMAP.md](ROADMAP.md) that waits for the owner, also when it is a fault. The answer can change what is
  built.
- Before you change the output line, the exit codes or the options of `inkboard snapshot`. Programs that we do not see read them.
- Before you add a dependency. The server has no image library on purpose, for instance: see [ADR 0004](docs/adr/0004-a-command-pulls-the-screen.md).

**Never**

- Change a user's tablet from code or a test. A person runs the steps of the runbook, on purpose, and after a backup.
- Log a stroke, a coordinate, a pressure or a frame, or let the server write a frame to disk. It is handwriting, and it shows whatever is open on the tablet.
- Commit a real device, address, path or drawing. Raw captures go to `recordings/`, which Git ignores. The one exception is `tests/fixtures/rm2-sample.bin`, a real recording that holds nothing personal.
- Change a test so that it fits changed code, unless the new behaviour was intended and you say so.
- Lower the coverage floor of 98%. It only goes up.

## Read first

| Working on | Read first |
|---|---|
| anything in the code | [docs/architecture.md](docs/architecture.md) |
| the pen stream or ssh | [ADR 0001](docs/adr/0001-pen-events-over-system-ssh.md) |
| the Screen view | [ADR 0002](docs/adr/0002-read-the-screen-from-xochitl-memory.md), and [ADR 0004](docs/adr/0004-a-command-pulls-the-screen.md), which changed who gets a frame |
| USB, Wi-Fi or the search | [ADR 0003](docs/adr/0003-usb-or-wifi-link.md) |
| `inkboard snapshot` | [ADR 0004](docs/adr/0004-a-command-pulls-the-screen.md), and [the contract](docs/driving-inkboard.md) |
| the page, or anything that touches an exported picture | [the image export](docs/page-and-link.md#image-export), and the checks of its pixels, for [Sketch](docs/operations/maintenance.md#prove-that-the-sketch-export-is-unchanged) and for [Screen](docs/operations/maintenance.md#check-or-renew-the-hash-of-the-screen-export) |
| a message that the user sees | [Start here in the runbook](docs/operations/device-setup.md#start-here), which quotes it |
| a new firmware version | [D7 in the runbook](docs/operations/device-setup.md#d7-measure-the-screen-offset-and-the-menu) |
| the sample recordings | `tests/fixtures/README.md`, and [D5 in the runbook](docs/operations/device-setup.md#d5-record-the-sample-for-the-tests) |
| a command, an option or a setting | [docs/cli.md](docs/cli.md), and `.env.example` |
| screenshots, or a release | [docs/operations/maintenance.md](docs/operations/maintenance.md) |

## Commands

Set up a clone. It needs [uv](https://docs.astral.sh/uv/) and Git:

```powershell
git clone https://github.com/xanthar/ReMarkable-InkBoard.git
Set-Location ReMarkable-InkBoard
uv sync --locked
```

The last one makes a virtual environment in `.venv` with exactly the versions in `uv.lock`.

Run it without a tablet:

```powershell
uv run inkboard serve --source replay --replay tests\fixtures\rm2-sample.bin --loop
```

Run every check before a commit. The first needs Node.js, and the last [gitleaks](https://github.com/gitleaks/gitleaks):

```powershell
node --check src\inkboard\static\app.js
uv run ruff format --check .
uv run ruff check .
uv run mypy src/ scripts/
uv run pytest -q --maxfail=1 --cov=inkboard --cov-fail-under=98
uv run bandit -c pyproject.toml -r src/ scripts/ -ll -ii
uv run pip-audit
uv export --locked --format requirements-txt --no-emit-project -q -o $env:TEMP\inkboard-lock-export.txt
uv run pip-audit -r $env:TEMP\inkboard-lock-export.txt --require-hashes --disable-pip
Remove-Item $env:TEMP\inkboard-lock-export.txt
gitleaks git . --config .gitleaks.toml --redact --no-banner
```

- The tests need no tablet and no network. `tests/fake_device.py` stands in for ssh, a real recording fixes the decoder and the orientation, and `tests/netguard.py` fails a test of the link or the search that reaches the network
  with `connect` or `sendto`, or starts a process with `subprocess`. It does not see other ways ([R-21](ROADMAP.md#r-21-a-test-fails-when-an-important-protection-is-gone)). The tests never read your `.env`: `tests/conftest.py` clears every `INKBOARD_*` variable.
- `ruff format --check .` also reads the Python blocks in Markdown files, such as the script in the runbook, so a change to a document alone can fail it. `uv run ruff format .` corrects them.
- mypy runs in strict mode, set in `pyproject.toml`.
- CI also runs the tests on Windows, osv-scanner on `uv.lock`, and CodeQL on `main` and pull requests.
- `.public-audit-allow` lists the exceptions for the owner's check for private values, such as the tablet's USB address. Add a line only for a value that is the same for everybody. The owner's public contact address is the one exception.

**Version numbers:** `pyproject.toml` holds the version, and `uv.lock` repeats it. Only a release raises it. `uv sync --locked` fails when the two differ, and no check sees that a release was forgotten.

**How a change reaches `main`:**

1. Commit on a branch, with a message in the form of [Conventional Commits](https://www.conventionalcommits.org/) (`feat`, `fix`, `docs`, `test`, `refactor`, `build`, `chore`) that says why. All checks pass.
2. The owner says yes to the push of the branch, and CI runs on it: `gh run list --branch <branch>`. CodeQL runs only after the merge, or on a pull request.
3. The owner says yes to the merge. It is a fast-forward: `git merge --ff-only <branch>` on `main`, and then `git push origin main`.
4. Watch CI on `main` until it is green, and delete the branch.

A pull request, also one from Dependabot, is merged on GitHub by the owner when its CI is green.

## Conventions and deliberate deviations

- **`snapshot` has two meanings.** The WebSocket message `snapshot` is the whole state of the page, sent when a page connects. The command `inkboard snapshot` saves the screen. Its code is `src/inkboard/services/pull.py`, so that the two never
  share a name in the code.
- **A board, a view and a frame.** The page shows one of two boards, Sketch or Screen. The documents say "the Screen view", and the code says `board`. Vertical and Horizontal are the views, and portrait and landscape are the tablet's own words. The picture of the tablet's screen
  is a `frame`, and `screen` in `src/inkboard/static/app.js` is what Sketch draws on.
- **The page keeps three choices in the browser's local storage:** `inkboard.board`, `inkboard.view` and `inkboard.copyMenu`. Another name would make every user's choice disappear.
- **The sections of the runbook have numbers, D0 to D8.** Messages in the code, `contrib/` and `scripts/` name them, so they are never given to another section.

## Gotchas

- **Windows often has two ssh clients on PATH.** Git's comes first in Git Bash. inkboard uses `C:\Windows\System32\OpenSSH\ssh.exe`. Use that one in the runbook's steps too.
- **`python.exe` in `.venv` starts a second Python process.** Stop a server in the background by what it runs, and never every Python process:

  ```powershell
  Get-CimInstance Win32_Process -Filter "Name='python.exe'" | Where-Object CommandLine -like '*inkboard*serve*' | ForEach-Object { Stop-Process -Id $_.ProcessId -ErrorAction SilentlyContinue }
  ```

- **`serve` must be started again after a change.** It holds `inkboard.exe` open, so `uv run` can fail beside it: see
  [R-1](ROADMAP.md#r-1-uv-run-works-beside-a-running-serve-after-an-update).
- **A browser that has cached a bad answer keeps it after the fix,** because a 304 keeps the old headers. Load the page again with Ctrl+Shift+R.
- **A scripted `click()` on Copy image never finishes,** because it is not a click by a user. The button also needs the page focused, and opened as `127.0.0.1` or `localhost`, because the browser gives the clipboard only to a page in a secure context.
- **A screenshot from Chrome can time out while the mouse rests on something with a tooltip.** Move the mouse away first.
- **`#board { display: block }` wins over the browser's rule for `[hidden]`.** `src/inkboard/static/styles.css` states `[hidden]` again for both canvases.
- **A page that connects while a replay runs can get a few points twice.** Take the hash of an export only when the replay has finished.
- **Starlette's test client uses `httpx2`.** With plain `httpx`, it warns.
- **Importing `src/inkboard/services/screen.py` takes about 0.8 seconds.** `tests/fake_device.py` imports it only when it plays the screen, because the test of `read_raw` gives its child one second to start.
