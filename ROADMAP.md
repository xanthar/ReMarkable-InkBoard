# Roadmap

- **Next free ID:** R-27

inkboard is for sketching ideas and rough diagrams by hand and handing them to an AI agent, which reviews them or turns them into Mermaid, text or
code. Drawing an idea is often quicker than describing it. Open work only. What a user notices of finished work stands in
[CHANGELOG.md](CHANGELOG.md), and the rest in Git.

## Where it stands

inkboard is in use and is kept running: faults and dependencies are looked after, and no new feature is being built. It draws live, shows the
tablet's screen, works over USB and Wi-Fi, and an agent can fetch the picture itself. The fault that a user is most likely to meet is
[R-1](#r-1-uv-run-works-beside-a-running-serve-after-an-update). Nothing here is decided to be next.

## Overview

Made from the items below by the owner's skill `doc-standards`. Change the items first. Without the skill, do the same here by hand:
add, change or remove the item's row, and correct the three lines above the table. A column that no item uses is left out, and when
nothing is open, the overview is the one word `none`. When more than one item is open and the "Waits for" of each begins with
`the owner`, the second line says `every item below`. A new item takes the next free ID, which then goes up by one, and has the same
lines as the others in its section. A new fault stands under Later and waits for the owner. An item under Later moves to Next when the
owner says yes to it. An item leaves the file when it is done. Work that the owner asks for needs no item when it is finished before
it is put down. Work that is left unfinished gets one under Now first, with the lines "Why", "Done when" and "Started".

<!-- BEGIN:gen:overview -->
- **Ready to start:** none
- **Waits for the owner:** R-1, R-19, R-20, R-21, R-22, R-23, R-2, R-3, R-24, R-25, R-26, R-5, R-6, R-7
- **Due:** none

| ID | What | Where | Waits for |
|---|---|---|---|
| [R-1](#r-1-uv-run-works-beside-a-running-serve-after-an-update) | uv run works beside a running serve after an update | Later | the owner: shall it be corrected now? |
| [R-19](#r-19-probe-record-and-the-backup-check-the-host-key-as-serve-does) | probe, record and the backup check the host key as serve does | Later | the owner: shall it be corrected now? |
| [R-20](#r-20-a-picture-or-a-recording-stays-out-of-every-git-work-tree) | A picture or a recording stays out of every Git work tree | Later | the owner: shall it be corrected now? |
| [R-21](#r-21-a-test-fails-when-an-important-protection-is-gone) | A test fails when an important protection is gone | Later | the owner: shall the tests be written now? |
| [R-22](#r-22-a-wrong-read-of-the-screen-is-recognised) | A wrong read of the screen is recognised | Later | the owner: shall it be corrected before the next firmware is measured? |
| [R-23](#r-23-a-malformed-request-gets-an-ordinary-answer) | A malformed request gets an ordinary answer | Later | the owner: shall it be corrected now? |
| [R-2](#r-2-a-disk-image-can-be-written-back-to-the-tablet) | A disk image can be written back to the tablet | Later | the owner: shall it be tried on a tablet, or is the copy of the files enough? |
| [R-3](#r-3-the-way-out-of-the-setup-has-been-followed-once) | The way out of the setup has been followed once | Later | the owner: shall it be run on the tablet, and set up again afterwards? |
| [R-24](#r-24-a-wrong-setting-is-told-in-one-line) | A wrong setting is told in one line | Later | the owner: shall it be corrected now? |
| [R-25](#r-25-an-unexpected-error-in-a-read-of-the-screen-is-told) | An unexpected error in a read of the screen is told | Later | the owner: shall it be corrected now? |
| [R-26](#r-26-linkjson-has-the-right-time-for-each-address) | link.json has the right time for each address | Later | the owner: shall it be corrected now? |
| [R-4](#r-4-an-agent-sees-what-changed-between-two-pictures) | An agent sees what changed between two pictures | Later | a real change that an agent misses by eye |
| [R-5](#r-5-the-page-shows-where-the-pen-hovers) | The page shows where the pen hovers | Later | the owner: shall it be built? |
| [R-6](#r-6-a-tablet-on-another-network-is-found) | A tablet on another network is found | Later | the owner: shall it be built? |
| [R-7](#r-7-the-page-leads-through-a-changed-host-key) | The page leads through a changed host key | Later | the owner: shall it be built? |
| [R-8](#r-8-copy-menu-knows-the-left-handed-toolbar) | Copy menu knows the left-handed toolbar | Later | a measurement on a tablet with the left-handed toolbar |
| [R-9](#r-9-screen-works-on-more-firmware-versions) | Screen works on more firmware versions | Later | a measurement on a tablet with that firmware |
<!-- END:gen:overview -->

## Now

none

## Next

none

## Later

### R-1 uv run works beside a running serve after an update
- **Why:** on Windows, `uv run inkboard snapshot` fails when the project's files have changed since `serve` was started. uv wants to install inkboard again, and
  `serve` holds `inkboard.exe` open. uv then ends with exit code 2, which `snapshot` itself uses for wrong use, so an agent is led to correct a command that is
  right.
- **Waits for:** the owner: shall it be corrected now?
- **Known so far:**
  - tried on 28-12-2026 with uv 0.13.6 and a replay. It fails after a change of `pyproject.toml`, and works when nothing has changed
  - until then, start `serve` again after an update, or run the command as `uv run --no-sync inkboard snapshot`

### R-19 probe, record and the backup check the host key as serve does
- **Why:** `serve` never accepts an unknown host key and never changes `known_hosts`. The other three run ssh with the user's own configuration alone, so ssh can add a key to `known_hosts`, and a configuration that accepts unknown keys accepts them here too.
- **Waits for:** the owner: shall it be corrected now?
- **Known so far:**
  - with ssh's own defaults, a wrong or unknown key is still refused
  - that a key is added was seen with the ssh client of Windows and a test server on the PC. Whether the tablet offers keys to add is `not known`
- **See:** [SECURITY.md](SECURITY.md#known-limits)

### R-20 A picture or a recording stays out of every Git work tree
- **Why:** both are handwriting. `inkboard snapshot` and the backup refuse a place inside a work tree, but look only for `.git` in the folders above it, so a work tree whose git folder lies elsewhere (`core.worktree`) is not seen.
  `record` refuses no place at all.
- **Waits for:** the owner: shall it be corrected now?
- **Known so far:**
  - the folder `recordings/` is ignored by Git only in this repository
  - `record` writes the file with ordinary rights, so others on a shared Linux PC may be able to read it. A snapshot is made for its owner only there. Read in the code, not tried

### R-21 A test fails when an important protection is gone
- **Why:** each protection was taken out of a copy of the code, and for some of them no test failed. A later change could remove one unseen.
- **Waits for:** the owner: shall the tests be written now?
- **Known so far:**
  - the most important: the host key options of the pen stream in `serve`, whether the firmware check on the tablet works, that the command for the screen only reads, that the search contacts the SSH port only on the tablet, and
    the check of `Host` for the WebSocket
  - no test runs the script of the page, so its export is checked by hand
  - the guard of the tests against the network, `tests/netguard.py`, does not see `connect_ex`, `os.system` or `os.spawnl`, and no test notices when it is emptied
  - no test shows that `inkboard` switches the filter of the log on when it starts
  - `SECURITY.md` and the rules in the architecture document say the most important of what no test shows

### R-22 A wrong read of the screen is recognised
- **Why:** the check of a frame looks at its size and at whether every pixel is opaque. When a firmware update within 3.24 or 3.29 moves the screen in memory, other memory of the tablet's app could be shown as a picture.
- **Waits for:** the owner: shall it be corrected before the next firmware is measured?
- **Known so far:** tried with made-up data: a picture that is moved by whole pixels, and opaque noise, both pass

### R-23 A malformed request gets an ordinary answer
- **Why:** on Windows, a path such as `/a%22b` or a very long name gives an error 500 without the page's security headers, and puts a traceback in the console.
- **Waits for:** the owner: shall it be corrected now?
- **Known so far:**
  - the answer holds a fixed text and nothing of the user's
  - the refusal of a WebSocket with a foreign `Host` or `Origin`, and the web server's own error 400, lack the headers too

### R-2 A disk image can be written back to the tablet
- **Why:** the backup holds raw images of the whole storage as the last resort, and nobody has written one back. Whoever needs it has no steps to follow.
- **Waits for:** the owner: shall it be tried on a tablet, or is the copy of the files enough?
- **Known so far:**
  - it needs the USB recovery mode of the tablet
  - one file has been restored from the copy of `/home` and `/etc`, on 27-10-2026
- **See:** [the runbook](docs/operations/device-setup.md#d8-back-up-the-whole-tablet)

### R-3 The way out of the setup has been followed once
- **Why:** nothing shows that the steps that turn off SSH over Wi-Fi, remove the key and remove inkboard have been run. One of them has no command.
- **Waits for:** the owner: shall it be run on the tablet, and set up again afterwards?
- **Known so far:** a command that removes the key's line from `authorized_keys` on the tablet is `not known`
- **See:** [the runbook](docs/operations/device-setup.md#remove-the-key-login)

### R-24 A wrong setting is told in one line
- **Why:** `serve`, `probe`, `record` and `scripts/tablet_backup.py` answer a setting that is not allowed with a long Python error, which also shows the value, such as the tablet's MAC. `inkboard snapshot` names only the setting, in one line.
- **Waits for:** the owner: shall it be corrected now?

### R-25 An unexpected error in a read of the screen is told
- **Why:** the reader of the screen handles only the errors it knows. Any other would end the read, and the page would go on saying `Updating…`.
- **Waits for:** the owner: shall it be corrected now?
- **Known so far:** read in the code (`_grab_once` in `src/inkboard/services/screen.py`), and never seen

### R-26 link.json has the right time for each address
- **Why:** when one of the two addresses is saved, both get the time of that moment, so the time of the other one is wrong.
- **Waits for:** the owner: shall it be corrected now?
- **Known so far:** inkboard does not use the times

### R-4 An agent sees what changed between two pictures
- **Why:** an agent that fetches the page again compares the new picture with the last one by eye. A difference of the pixels, what was added and what was
  erased, would make that exact.
- **Waits for:** a real change that an agent misses by eye

### R-5 The page shows where the pen hovers
- **Why:** the Screen view is a second or two behind the tablet, so nobody can see on the page where the pen is.
- **Waits for:** the owner: shall it be built?
- **Known so far:**
  - the digitizer reports the pen's position while it hovers just above the glass
  - it would be a dot on the page that can be turned on and off. The drawing and the exported image do not change

### R-6 A tablet on another network is found
- **Why:** the Wi-Fi search reads the PC's neighbour cache (ARP), which only holds devices on the PC's own subnets. A tablet on a separate network behind the router, such as a VLAN for
  devices, is never found.
- **Waits for:** the owner: shall it be built?
- **Known so far:**
  - until then, plug the tablet in once, so that it reports its new address, or list the address in `INKBOARD_WIFI_ADDRESSES`
  - an option: a subnet that the user configures, searched with a limited check of port 22. The host key is the proof, as today
  - the search must stay opt-in and limited
- **See:** [ADR 0003](docs/adr/0003-usb-or-wifi-link.md)

### R-7 The page leads through a changed host key
- **Why:** a firmware update or a reset gives the tablet a new SSH host key. inkboard refuses it, which is right, and the user must then replace it by hand with
  `ssh-keygen`.
- **Waits for:** the owner: shall it be built?
- **Known so far:** the page could show the new fingerprint, compare it with the one that is read over the USB cable, and lead through trusting it. The check must not become
  weaker
- **See:** [the runbook](docs/operations/device-setup.md#replace-the-stored-host-key)

### R-8 Copy menu knows the left-handed toolbar
- **Why:** only the right-handed toolbar was measured. With any other layout, the menu stays in the picture, and the page says so.
- **Waits for:** a measurement on a tablet with the left-handed toolbar

### R-9 Screen works on more firmware versions
- **Why:** Screen reads a place in memory that was measured on 3.24 and 3.29, and refuses every other version.
- **Waits for:** a measurement on a tablet with that firmware
- **Known so far:**
  - a pull request with one is welcome
  - the code has one place in memory for all versions. When the place has moved in a new version, it first needs one for each
- **See:** [the runbook, D7](docs/operations/device-setup.md#d7-measure-the-screen-offset-and-the-menu)

## Not planned

### R-10 Sketch shows what is erased
- **Why not:** it needs the Marker Plus, whose eraser end the pen stream reports as `rubber`. inkboard receives those strokes already, and could paint them white. With the
  standard Marker, the toolbar's Eraser is used with the tip and arrives as an ordinary stroke, so the page cannot tell erasing from drawing. The Screen view shows erasing as the tablet
  does. Decided by the owner, 26-10-2026

### R-11 Rough shapes are made clean
- **Why not:** the agent that reads the picture turns rough shapes into a clean diagram. It comes back only if that falls short. Decided by the owner, 28-12-2026

### R-12 Handwriting is made into text
- **Why not:** the agent reads handwriting from the picture. It comes back only if that falls short. Decided by the owner, 28-12-2026

### R-13 A drawing can be saved as SVG
- **Why not:** a PNG is enough for an agent. It comes back when something needs vectors. Decided by the owner, 28-12-2026

### R-14 The picture is cropped to the drawing
- **Why not:** the picture is the full sheet, like the tablet. It comes back if an agent misreads small sketches. Decided by the owner, 28-12-2026

### R-15 The screen is shown as live video
- **Why not:** smooth video needs a helper that is installed on the tablet, such as goMarkableStream, and inkboard avoids such a change to the tablet. Screen takes a picture when the
  pen rests, in about 0.85 seconds. Decided by the owner, 28-12-2026

### R-16 serve opens the browser
- **Why not:** opening the browser is one click. Decided by the owner, 28-12-2026

### R-17 inkboard starts with Windows, or sits in the tray
- **Why not:** it is started when it is used. Decided by the owner, 28-12-2026

### R-18 The delay from pen to page is measured
- **Why not:** no lag was seen at the default of 16 ms. Decided by the owner, 28-12-2026
