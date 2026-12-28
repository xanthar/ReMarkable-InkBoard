# Runbook: the tablet and its link to the PC

- **Status:** draft
- **Last verified:** never
- **Runs on:** a reMarkable 2 and the Windows PC that runs inkboard
- **See:** [architecture](../architecture.md), [the page and the link](../page-and-link.md), [ADR 0002](../adr/0002-read-the-screen-from-xochitl-memory.md), [ADR 0003](../adr/0003-usb-or-wifi-link.md), and [maintenance.md](maintenance.md) for work on inkboard itself

This runbook sets up a reMarkable 2 and a Windows PC for inkboard, finds and repairs faults, and says what to do after a firmware
update, a factory reset, on a new PC and with a new tablet. The one thing to know first: **take a full, verified backup
([D8](#d8-back-up-the-whole-tablet)) before any change on the tablet after D3.** The setup sections have the numbers D0 to D8, because the
messages of inkboard name them.

## Roles

| Role | Does |
|---|---|
| Owner of the tablet | says yes to every change on the tablet, confirms that a changed host key belongs to the tablet, types the root password, and draws and taps where a step asks for it |
| Operator, a person or an agent | runs what only reads the tablet. Runs a step that is marked as a change on the tablet only after the owner has said yes to that step |
| Maintainer of inkboard | keeps this runbook true |

Every change on the tablet is a step that somebody takes on purpose. No script of inkboard makes one by itself.

## Start here

`Chip` is the status text at the top of the page. `Screen:` is the text beside it in the Screen view.

### The connection

| You see, or want to | It means | Do this |
|---|---|---|
| The tablet has got new firmware | the host key, the screen offset and the login by password over Wi-Fi may have changed | [After a tablet firmware update](#after-a-tablet-firmware-update) |
| Chip `Down - Host key verification failed. (retrying)`, `REMOTE HOST IDENTIFICATION HAS CHANGED`, or `probe` says `ssh failed: Host key verification failed.` | the tablet's SSH host key has changed, after a firmware update or a factory reset. inkboard checks the key over USB too | [Replace the stored host key](#replace-the-stored-host-key) |
| Chip `<address>: different SSH host key - not the tablet, or the tablet after a firmware update` | another device has the tablet's old address, or an update changed the key. The address is skipped for 10 minutes, and the login key was never offered | plug the cable in. If USB refuses the key too, [replace the stored host key](#replace-the-stored-host-key) |
| Chip `Down - connection lost (retrying)` | a running stream ended: the cable is out, the tablet sleeps, or the Wi-Fi is gone. What ssh said is in the server's log, at `source.down` | nothing: inkboard tries USB and then Wi-Fi by itself. Wake the tablet if it sleeps |
| Chip `USB: no answer (tablet asleep?)` or `<address>: no answer (tablet asleep?)` | the tablet sleeps. The PC keeps its cable address while the tablet sleeps on the cable | wake it |
| Chip `USB: cable not connected` | the PC has no network over the cable. inkboard goes on to Wi-Fi | nothing, if you use Wi-Fi. Otherwise plug the cable in, and see [D1](#d1-check-that-the-tablet-answers-over-usb) |
| Chip `USB: SSH refused` | the tablet answers over the cable, but nothing listens on its SSH port | not known. Restart the tablet, and see [D1](#d1-check-that-the-tablet-answers-over-usb) |
| Chip `Down - ssh exited with code …` | ssh ended without saying why | run `C:\Windows\System32\OpenSSH\ssh.exe remarkable "echo ok"` by hand, which shows more |
| Chip `Down - could not start ssh: …`, and it does not try again | Windows could not start the program in `INKBOARD_SSH_BIN` | the text says why. Correct the setting, and start `serve` again |
| Chip `Down - cannot replay …` | the recording is not there, or its record size is another | give the right file, or `--event-size` |
| `Connection timed out` or `No route to host` | the tablet sleeps, is not plugged in, or the PC has no USB network adapter for it | wake it. A running server connects again by itself. Otherwise [D1](#d1-check-that-the-tablet-answers-over-usb) |
| Chip `Down - ssh client not found: …`, and it does not try again | the OpenSSH Client of Windows is not installed, or `INKBOARD_SSH_BIN` names a file that is not there | add **OpenSSH Client** under **Settings → Optional features**, or run `Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0` in an elevated PowerShell. Then start `serve` again |
| Chip `Down - replay finished` | a replay without `--loop` reached the end of its recording | nothing. Add `--loop` to play it again and again |
| Chip `Disconnected from inkboard - reconnecting…` | the page lost the server: `serve` was stopped or started again | start `uv run inkboard serve`. The page connects again by itself |
| Chip `… no Wi-Fi search while the USB cable is in` | the cable is in, so inkboard does not search the network | wake the tablet. It connects over USB |
| Chip `… Wi-Fi search off - set INKBOARD_TABLET_MAC` | the tablet's MAC is not set, so inkboard never searches | set it, as the last step of [D3b](#d3b-turn-on-ssh-over-wi-fi) says, list the address in `INKBOARD_WIFI_ADDRESSES`, or plug the cable in once |
| Chip `… next Wi-Fi search in N min` | the search runs once when the tablet is lost, then after 5 and 15 minutes, and then hourly, to keep the network quiet | wake the tablet: the remembered address is tried every few seconds. Or plug the cable in once |
| Chip `… searched <network> - tablet not found` | the tablet sleeps on this network, or it has moved to another one since its address was remembered, such as another Wi-Fi or a separate VLAN behind the router. The search sees only the PC's own networks | wake it. If it has moved, plug the cable in once, so that the tablet reports its new address, or list that address in `INKBOARD_WIFI_ADDRESSES` |
| Chip `… tablet not found (guest or company Wi-Fi may block devices from reaching each other)` | the Wi-Fi keeps its devices apart, the tablet is on another network, or it sleeps on a network where inkboard has not seen it | plug the cable in once, or keep using it. On a guest network, use another network |
| Chip `… too large to search (over /22) - plug in once or set INKBOARD_WIFI_ADDRESSES` | the PC's network has more than 1,022 addresses | plug the cable in once, or set `INKBOARD_WIFI_ADDRESSES` to the tablet's address |
| Chip `… routed through a VPN, not searched` | the VPN carries the traffic of the local network, so a search would leave the PC | turn the VPN off, or plug the cable in |
| Chip `Wi-Fi search unavailable (… failed)` | PowerShell or `arp` could not run, for instance because of a policy | list the address in `INKBOARD_WIFI_ADDRESSES`, or plug the cable in once |
| Chip `… Wi-Fi search not available on this OS` | the search uses reads that only Windows has | list the address in `INKBOARD_WIFI_ADDRESSES`, or plug the cable in once |
| Chip `… no Wi-Fi or Ethernet network to search` | the PC has no physical adapter with a private address: only the USB cable, or no network at all | connect the PC to the tablet's network, or plug the cable in |
| Chip `<address>: SSH refused - SSH over Wi-Fi may be off on the tablet`, or `tablet found at <address> but SSH over Wi-Fi is off` | the marker file is gone, after `rm-ssh-over-wlan off` or a reset | [D3b](#d3b-turn-on-ssh-over-wi-fi) |
| `ssh root@10.11.99.1` asks for a password | the key belongs to the entry `remarkable` | use `ssh remarkable` |
| `Permission denied (publickey,password)` over USB, or `Permission denied (publickey)` over Wi-Fi | the key is not in `authorized_keys` on the tablet, or another key is used | `ssh -G remarkable` shows which key is used. Then do [D3](#d3-log-in-with-a-key) again |
| `no matching host key type found. Their offer: ssh-rsa` | an old SSH server on an older firmware | add the two `ssh-rsa` settings, to the entry `remarkable` only. See [D2](#d2-log-in-for-the-first-time) |
| `[Errno 10048]`, address in use | another program on the PC uses port 8000 | `Get-NetTCPConnection -LocalPort 8000 -State Listen` shows which. Or run `uv run inkboard serve --port 8010` |

### Drawing in Sketch

| You see, or want to | It means | Do this |
|---|---|---|
| Connected, but nothing draws | inkboard reads the wrong input device | [D4](#d4-measure-the-pen), then set `INKBOARD_PEN_DEVICE` |
| Chip `frame misalignment` | the record size or the device is wrong | [D4](#d4-measure-the-pen), then set `INKBOARD_EVENT_SIZE` |
| Strokes turned or mirrored | the view of the page does not match the tablet, or the orientation is wrong | switch Vertical / Horizontal. If that does not help, [D4](#d4-measure-the-pen), then set `INKBOARD_ORIENTATION` |
| `probe` says `the taps match no orientation` | a tap was off its corner, or the tablet was not in portrait | run `probe` again, and tap each corner after its prompt |
| Erasing on the tablet draws a line | with the standard Marker, the toolbar's Eraser is used with the tip, which the pen reports as an ordinary stroke | switch to **Screen**, which shows what is erased. Or press **Clear** and draw again |

### The Screen view

| You see, or want to | It means | Do this |
|---|---|---|
| `Screen: Screen view supports firmware 3.24 and 3.29; the tablet has …` | that firmware was never measured. Nothing was read | [D7](#d7-measure-the-screen-offset-and-the-menu) |
| `Screen: the frame does not look like a screen image - re-measure (see docs/operations/device-setup.md, D7)` | the place in memory has moved inside a known version | [D7](#d7-measure-the-screen-offset-and-the-menu) |
| `Screen: screen memory not found`, `screen memory could not be read` or `unexpected frame size` | the memory layout of xochitl has changed | [D7](#d7-measure-the-screen-offset-and-the-menu) |
| `Screen: the tablet app is not running (restarting?)` | xochitl is starting again, after an update or a crash | wait, then **Refresh** |
| `Screen: the tablet did not answer within 10 s` | the tablet sleeps or is busy | wake it, then **Refresh** |
| `Screen: the tablet is not connected` | the pen stream is down, so there is no link to read the screen over | wake the tablet or plug it in. Screen fetches a picture when it is connected again |
| `Screen: could not start ssh: …` | the SSH client could not be started | the row `ssh client not found` under [The connection](#the-connection) |
| `Screen: ` and a line from ssh, or `Screen: ssh failed` | the SSH connection of the screen read failed: the tablet went to sleep, or the host key changed | the row for that text under [The connection](#the-connection), then **Refresh** |
| `Screen: the frame could not be loaded` | the page could not fetch the picture: `serve` was stopped, or the browser blocked the request | see that `serve` runs, load the page again, then **Refresh** |
| An old picture after a page turn or a menu | what is done with a finger is not in the pen stream, so it starts no read | **Refresh** |
| The last picture stays, and the chip says Down | the tablet sleeps or is not plugged in | wake it or plug it in. Screen fetches a new picture when the pen stream is back |
| The picture is turned the wrong way, on the page or where it was pasted | the view of the page did not match the tablet | switch Vertical / Horizontal, which also fetches a new picture, and copy again |

### The page and the clipboard

| You see, or want to | It means | Do this |
|---|---|---|
| The page stays on `Starting…`, or Copy image and Save PNG are missing after an update | the browser kept an old script | load the page again with Ctrl+Shift+R |
| The page loads, but the WebSocket is refused | the page was opened from another address | use `http://127.0.0.1:8000` or `http://localhost:8000` |
| Copy image and Save PNG are greyed out, with `Nothing to export yet` | Sketch has no pen strokes. Eraser strokes do not count | draw first |
| Copy image and Save PNG are greyed out, with `No screen frame yet` | no picture has arrived in Screen | wait about 2 seconds, or press **Refresh** |
| Copy image is greyed out, with `This browser cannot copy images` | the browser cannot put images on the clipboard | use Save PNG, or a current Chrome or Edge |
| `Copy failed - use Save PNG`. Hold the mouse over it to see the name of the error | the page was not focused, or was opened from another address than `127.0.0.1` or `localhost` | click on the page and press Copy image again, open `http://127.0.0.1:8000`, or use Save PNG |
| `Save failed`. Hold the mouse over it to see the name of the error | the browser could not make or download the picture | load the page again and try once more, or use Copy image |
| `Copied - menu kept` or `Saved - menu kept`, and `menu layout not recognised` when the mouse is held over it | Copy menu is off, but no known toolbar was found: a pop-up lies over it, or it is the file library or the left-handed layout | close the pop-up and copy again, or keep the menu in the picture |
| Pasting into Claude Code in a terminal does nothing | on Windows, Ctrl+V pastes text only | press **Alt+V** |

### Planned work

| You see, or want to | It means | Do this |
|---|---|---|
| Set up a tablet, a new PC, or a tablet after a factory reset, for the cable only | | [D0](#d0-prepare-the-tablet), [D1](#d1-check-that-the-tablet-answers-over-usb), [D2](#d2-log-in-for-the-first-time), [D2b](#d2b-keep-a-raw-capture), [D3](#d3-log-in-with-a-key), [D4](#d4-measure-the-pen) and [D6](#d6-check-it-live), in that order |
| Use inkboard without the cable | | after that, [D8](#d8-back-up-the-whole-tablet), [D3b](#d3b-turn-on-ssh-over-wi-fi), and row (f) of [D6](#d6-check-it-live) |
| Change something on the tablet | | [D8](#d8-back-up-the-whole-tablet) first |
| Know that an old backup is still good | | [Check a backup](#check-a-backup) |
| Get one file back from a backup | | [Restore one file](#restore-one-file) |
| Write a whole disk image back to the tablet | it needs the USB recovery mode of the tablet, which this project has not tested. It is the last resort | none yet: [R-2](../../ROADMAP.md#r-2-a-disk-image-can-be-written-back-to-the-tablet) |
| Record a new sample for the tests | | [D5](#d5-record-the-sample-for-the-tests) |
| Stop using Wi-Fi | | [Turn off SSH over Wi-Fi](#turn-off-ssh-over-wi-fi) |
| Take the key off the tablet and the PC | | [Remove the key login](#remove-the-key-login) |
| Stop using inkboard | | [Remove inkboard](#remove-inkboard) |

## Before any procedure

- **Every command is for PowerShell 7.3 or later,** on the PC, and is run in the repository folder.
- **Use the OpenSSH client of Windows for every step** (`C:\Windows\System32\OpenSSH\…`). Git's ssh is often on PATH too, and behaves
  differently.
- **`<tablet address>` is the tablet's address on the Wi-Fi.** Your router shows it, and
  [D3b](#d3b-turn-on-ssh-over-wi-fi) has a command that asks the tablet over the cable.

### Reference values

Measured on a reMarkable 2. Yours should show the same, and [D4](#d4-measure-the-pen) checks the pen's. They are the defaults in
`src/inkboard/core/config.py`, `src/inkboard/services/screen.py` (`FRAME_OFFSET`, `SUPPORTED_FIRMWARE`, `LAYOUTS`),
`src/inkboard/services/demo.py`, which takes its orientation from the settings, and `src/inkboard/static/app.js`.

| Item | Value |
|---|---|
| Firmware | measured on 3.24.0.149 and 3.29.0.153. On 3.29.1.0, Screen and Copy menu were looked at, and not measured again. The version is `REMARKABLE_RELEASE_VERSION` in `/usr/share/remarkable/update.conf`. `VERSION_ID` in `/etc/os-release` is the version of the system image, and not of the firmware |
| USB link | the tablet is `10.11.99.1`, and the PC gets `10.11.99.2`. The network `10.11.99.0/29` is the same on every tablet |
| Pen device | `/dev/input/event1`, "Wacom I2C Digitizer", for the tip and the eraser end |
| Input record | 16 bytes |
| Ranges | X 0 to 20967, Y 0 to 15725, pressure 0 to 4095 |
| Orientation | `swap_xy,flip_y`. The error of the fit to four corners was 0.064 to 0.095, and the next best orientation scores above 3 |
| Horizontal view | the tablet's landscape mode is the portrait page turned a quarter turn clockwise (`HORIZONTAL_CLOCKWISE = true` in `src/inkboard/static/app.js`) |
| Lag | none that can be seen at `INKBOARD_BATCH_MS=16` |
| Screen memory | xochitl keeps the screen in the anonymous map right after `/dev/fb0` in `/proc/<pid>/maps`. The frame starts **2,629,640** bytes in, on 3.24.0.149 and 3.29.0.153 |
| Screen frame | 1404 × 1872 BGRA, portrait, alpha 255 on every pixel. In colour on 3.29. In landscape mode, the menus are drawn turned inside the same portrait frame |
| Screen read | the SSH connection takes 0.44 to 0.60 seconds. One frame with `gzip -1` takes about 0.8 to 1.0 seconds over USB and 0.87 to 1.04 over Wi-Fi. A blank page is 11 to 16 KB on the wire |
| Screen layouts | the right-handed toolbar, in pixels of the frame: the round button at (36, 36) in portrait and (36, 1796) in landscape, the close X at (1328, 36) and (36, 36), the strip x 0 to 112 and y 1760 to 1872. Copy menu paints x 0 to 116 and y 1756 to 1872 |
| Change of link | from cable to Wi-Fi in about 2 seconds. Back to USB within a second after Windows has the cable network up, which can take up to about 30 seconds. A ping over Wi-Fi takes about 16 ms on average, and now and then a few hundred |
| Storage | `mmcblk2`, 7.65 GB: p1 is vfat, p2 and p3 are the two root file systems, one running and one not, which an update swaps, and p4 is `/home`. Then `mmcblk2boot0` and `mmcblk2boot1`, 2 MB each |
| busybox | `pidof` has no `-s`. The shell counts with 64 bits. `gzip` is there |

## After a tablet firmware update

- **Severity:** p2
- **Duration:** not known. The backup in it takes about ten minutes
- **Needs:** the USB cable, and the tablet in front of you
- **Last run:** never run as written. Last done 26-11-2026

### When to use it

- The tablet has got new firmware. With automatic updates on, which is the tablet's default, that can happen overnight.
- **If you use SSH over Wi-Fi, do it at once.** An update replaces `/etc`, which removes the unit file that keeps passwords out, while the
  switch itself survives in `/home`. **SSH over Wi-Fi then comes back with login by password,** on every Wi-Fi that the tablet joins.

### Steps

1. Plug the cable in, and see whether the host key has changed:

   ```powershell
   C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable "echo ok"
   ```

   **Check:** it prints `ok`. If it says `REMOTE HOST IDENTIFICATION HAS CHANGED` or `Host key verification failed`,
   [replace the stored host key](#replace-the-stored-host-key) and come back. Even a small update can change it: 3.29.0.153 to 3.29.1.0 did.
2. If you use SSH over Wi-Fi, turn it off until step 6. This changes the tablet, and is done before the backup because it closes a way in:

   ```powershell
   C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable 'rm-ssh-over-wlan off'
   ```

   **Check:** `Test-NetConnection <tablet address> -Port 22` fails.
3. Measure the pen with [D4](#d4-measure-the-pen).
   **Check:** its three lines are those of your settings.
4. Try the Screen view. If it refuses the version or the frame, follow [D7](#d7-measure-the-screen-offset-and-the-menu).
   **Check:** the picture is right, and Copy menu leaves the toolbar out.
5. If you use SSH over Wi-Fi, take a new backup with [D8](#d8-back-up-the-whole-tablet).
6. If you use SSH over Wi-Fi, follow [D3b](#d3b-turn-on-ssh-over-wi-fi) from its first step to its proof. The MAC in `.env` is still right.

### Verify

- The page shows **Connected · USB**, a stroke draws upright in Sketch, and Screen shows the tablet.
- With SSH over Wi-Fi, the proof in D3b shows that a password is refused over Wi-Fi.

### If it fails

| You see | Do this |
|---|---|
| a text on the page | find it under [Start here](#start-here) |
| the login with the key fails, also after the host key is replaced | [D3](#d3-log-in-with-a-key) again |
| anything else | open an issue, without addresses and other private values |

### The way back

none for the update itself. This procedure adapts the PC and the tablet to it. SSH over Wi-Fi may stay off: inkboard then uses the cable.

## Replace the stored host key

- **Severity:** p1
- **Duration:** a few minutes. inkboard cannot connect meanwhile
- **Needs:** the USB cable, and the tablet in front of you
- **Last run:** never run as written. Last done 26-11-2026

### When to use it

- The chip says `Down - Host key verification failed. (retrying)`, or ssh says `REMOTE HOST IDENTIFICATION HAS CHANGED`, after a firmware
  update or a factory reset. The updates 3.24 to 3.29 and 3.29.0.153 to 3.29.1.0 both changed the key.
- Not when only a Wi-Fi address is refused and USB works. Then another device has the tablet's old address.

### Steps

1. Take the PC off any doubt about which device answers: plug the tablet in with the USB cable, and use only `10.11.99.1`.
   **Check:** `Test-NetConnection 10.11.99.1 -Port 22` succeeds, and fails when you pull the cable out. Plug it in again.
2. **Stop:** the key is what proves that a device is your tablet, and the next command throws the old one away. Go on only when you know that this
   is your tablet, on your cable, and why its key has changed.

   ```powershell
   C:\Windows\System32\OpenSSH\ssh-keygen.exe -R remarkable
   ```

3. Store the new key:

   ```powershell
   C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes -o StrictHostKeyChecking=accept-new remarkable "echo ok"
   ```

   **Check:** it prints `ok`.

### Verify

- The chip shows **Connected · USB** without a restart of `serve`.

### If it fails

| You see | Do this |
|---|---|
| `Permission denied (publickey,password)` | the reset or the update has removed your key from the tablet. Do [D3](#d3-log-in-with-a-key) again |
| anything else | [Start here](#start-here) |

### The way back

`ssh-keygen -R` keeps the old file as `known_hosts.old` beside `known_hosts`, until it is run again.

## D0: Prepare the tablet

- **Severity:** planned
- **Duration:** a few minutes
- **Needs:** the tablet
- **Last run:** not known

### When to use it

- Before the first setup, and after a factory reset.

### Steps

1. Charge and start the tablet, and note its firmware version, under **Menu → Settings → Software → Version**.
   **Check:** the version is one that the Screen view knows, 3.24 or 3.29. On any other, Sketch is likely to work, and Screen needs
   [D7](#d7-measure-the-screen-offset-and-the-menu).
2. Decide how the tablet updates. It updates itself by default, and an update can change the host key, the screen offset and the setting for passwords over
   Wi-Fi. To update only when you have time for [the checks](#after-a-tablet-firmware-update), turn automatic updates off on the same screen.
3. Open a **new, blank notebook.** The tablet's own app records every stroke into the page that is open.

### Verify

- The tablet is awake, and shows a blank page.

### The way back

Turn automatic updates on again, on the same screen.

## D1: Check that the tablet answers over USB

- **Severity:** planned
- **Duration:** a minute
- **Needs:** the USB cable
- **Last run:** not known

```powershell
Test-NetConnection 10.11.99.1 -Port 22
```

**Verify:** `TcpTestSucceeded` is `True`. If it is not, wake the tablet first, because it does not answer over USB while it sleeps. Then see whether
the PC has its USB network adapter, and plug the cable in again:

```powershell
Get-NetAdapter | Where-Object InterfaceDescription -like '*RNDIS*'
```

**The way back:** none. It changes nothing.

## D2: Log in for the first time

- **Severity:** planned
- **Duration:** a few minutes
- **Needs:** the USB cable, and the root password, which the tablet shows near the bottom of **Menu → Settings → Help → Copyrights and licenses**
- **Last run:** not known

If this PC has been used with a tablet before, and the tablet is new or has been reset, forget the old host key first. Otherwise ssh stops with `REMOTE HOST IDENTIFICATION HAS CHANGED`:

```powershell
C:\Windows\System32\OpenSSH\ssh-keygen.exe -R remarkable
```

Then log in, and accept the host key when you are asked. It is stored under the name `remarkable`, and every later connection is checked against it:

```powershell
C:\Windows\System32\OpenSSH\ssh.exe -o HostKeyAlias=remarkable root@10.11.99.1 "uname -a; cat /proc/bus/input/devices"
```

Firmware 3.24 and later offer ed25519, so no settings for `ssh-rsa` are needed. If an older firmware fails with
`no matching host key type found. Their offer: ssh-rsa`, add `-o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa` here, and the same
two settings to the host entry in D3.

**Verify:** the list of input devices has a "Wacom I2C Digitizer".

**The way back:** `C:\Windows\System32\OpenSSH\ssh-keygen.exe -R remarkable` forgets the key.

## D2b: Keep a raw capture

- **Severity:** planned
- **Duration:** a few minutes
- **Needs:** the root password
- **Last run:** not known

Before anything else touches a new tablet, keep some real bytes from its pen on the PC, as an insurance. Draw while the first command runs: 3000 events
are a few seconds of drawing. It writes a file to `/tmp` on the tablet. The last command copies the file back, byte for byte:

```powershell
C:\Windows\System32\OpenSSH\ssh.exe -o HostKeyAlias=remarkable root@10.11.99.1 "dd bs=16 if=/dev/input/event1 of=/tmp/raw.bin count=3000"
New-Item -ItemType Directory -Force recordings | Out-Null
C:\Windows\System32\OpenSSH\scp.exe -o HostKeyAlias=remarkable root@10.11.99.1:/tmp/raw.bin recordings\raw-d2b.bin
```

If `dd` fails with "Invalid argument", the kernel uses records of 24 bytes. Repeat with `bs=24`, and set `INKBOARD_EVENT_SIZE=24` in `.env`.

**Verify:** the file is 48,000 bytes, or 72,000 with `bs=24`. After D4, it is played as a check of the decoder. Git ignores `recordings/`, because a capture is
handwriting.

**The way back:** delete `recordings\raw-d2b.bin`, and `/tmp/raw.bin` on the tablet.

## D3: Log in with a key

- **Severity:** planned
- **Duration:** ten minutes
- **Needs:** D2 done, and the root password
- **Last run:** not known

### When to use it

- At the first setup, after a factory reset, on a new PC, and when the login with the key fails.

### Before you start

- **A key without a passphrase, or an agent.** inkboard runs ssh in batch mode, so nobody can type a passphrase. The steps make a separate key without one, used
  only for the tablet and tied to one host entry, so that no other connection can use it. If you prefer a key with a passphrase, load it in your SSH agent
  before you start inkboard. On Windows, the service of the agent is off by default. Turn it on once, in an elevated PowerShell, with
  `Set-Service ssh-agent -StartupType Automatic; Start-Service ssh-agent`, and then add the key with `ssh-add`.
- The backup of D8 logs in with this key, so it comes after this procedure. All that changes on the tablet here is one more line in
  `authorized_keys`.

### Steps

1. Make the key. `''` is an empty argument in PowerShell 7.3 and later. If the first command asks `Overwrite (y/n)?`, the key is there from before: answer `n`, and use it:

   ```powershell
   C:\Windows\System32\OpenSSH\ssh-keygen.exe -t ed25519 -N '' -f $env:USERPROFILE\.ssh\id_ed25519_remarkable -C inkboard
   C:\Windows\System32\OpenSSH\ssh-keygen.exe -y -P '' -f $env:USERPROFILE\.ssh\id_ed25519_remarkable
   ```

   **Check:** the second command prints the public key. It does that only when the passphrase is empty.
2. Install the key on the tablet. **This changes the tablet.** The file is copied byte for byte, and a Windows line ending is then removed:

   ```powershell
   C:\Windows\System32\OpenSSH\scp.exe -o HostKeyAlias=remarkable $env:USERPROFILE\.ssh\id_ed25519_remarkable.pub root@10.11.99.1:/tmp/inkboard.pub
   C:\Windows\System32\OpenSSH\ssh.exe -o HostKeyAlias=remarkable root@10.11.99.1 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && tr -d '\r' < /tmp/inkboard.pub >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys && rm /tmp/inkboard.pub"
   ```

3. Add the host entry `remarkable` to your SSH configuration, `$env:USERPROFILE\.ssh\config`, a file with no extension. The block keeps a dated copy of a
   file that is there already, and then adds the entry. If the entry is there from before, leave this step out:

   ```powershell
   $config = "$env:USERPROFILE\.ssh\config"
   if (Test-Path $config) { Copy-Item $config "$config.backup-$(Get-Date -Format yyyy-MM-dd)" }
   Add-Content -Path $config -Encoding utf8NoBOM -Value @'

   Host remarkable
       HostName 10.11.99.1
       User root
       HostKeyAlias remarkable
       IdentityFile ~/.ssh/id_ed25519_remarkable
       IdentitiesOnly yes
   '@
   ```

   PowerShell needs the closing `'@` at the very start of its line. If you copied the block with spaces in front, remove them there.

   **Check:** the entry names your key:

   ```powershell
   C:\Windows\System32\OpenSSH\ssh.exe -G remarkable | Select-String "^(hostname|user|identityfile|hostkeyalias) "
   ```

### Verify

- This prints `ok`, and asks for nothing:

  ```powershell
  C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable "echo ok"
  ```

- `ssh root@10.11.99.1` still asks for the password, because the key belongs to the entry `remarkable` alone.

### If it fails

| You see | Do this |
|---|---|
| `Permission denied (publickey,password)` | see with `ssh -G remarkable` which key is used, and repeat step 2 |
| anything else | [Start here](#start-here) |

### The way back

[Remove the key login](#remove-the-key-login).

## D3b: Turn on SSH over Wi-Fi

- **Severity:** planned
- **Duration:** not known
- **Needs:** D3 done, the USB cable, the tablet and the PC on the same Wi-Fi, and a backup from D8 taken in the same sitting
- **Last run:** 27-10-2026, passed

### When to use it

- You want inkboard to work without the cable. With the cable alone, nothing here is needed.
- After a firmware update, when you use SSH over Wi-Fi.

### Before you start

- **A backup from today,** taken with [D8](#d8-back-up-the-whole-tablet).
- **A Wi-Fi that you trust.** The switch opens port 22 on every Wi-Fi that the tablet joins. A network with a sign-in page does not work, and a guest network usually
  keeps its devices apart.
- **A tablet that an organisation does not manage.** The listener has two conditions: the marker file of the switch must exist, and a file named
  `rm_disable_ssh` must not. The second comes from the file `override-mdm.conf`. An organisation can turn SSH off that way, and then this procedure does not work.
  `systemctl cat dropbear-wlan.socket` on the tablet shows both conditions.
- **Why a unit file.** The Wi-Fi listener accepts the root password by default. `dropbear-wlan@`, `dropbear-usb0@` and `dropbear-usb1@` are all names for one
  template, `/usr/lib/systemd/system/dropbear@.service`. A drop-in for the Wi-Fi name would reach USB too, and take away the login by password that you need as a way
  back in. A real unit file named `dropbear-wlan@.service` in `/etc/systemd/system` takes the place of the name for Wi-Fi alone.
- **The file fits the firmware.** [`contrib/dropbear-wlan@.service`](../../contrib/dropbear-wlan@.service) is written for firmware 3.29. On another one, compare it
  first with `systemctl cat dropbear@.service`, and copy that `ExecStart` with `-s` added. If you edit the file, keep its LF line endings, and never paste it into
  an ssh command.
- inkboard needs nothing more in `~/.ssh/config`. It connects to the entry `remarkable` with the address and the options for the host key in its own command
  line.

### Steps

1. Install the unit file. **This changes the tablet:**

   ```powershell
   C:\Windows\System32\OpenSSH\scp.exe contrib\dropbear-wlan@.service remarkable:/etc/systemd/system/dropbear-wlan@.service
   C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable 'systemctl daemon-reload'
   ```

2. Look at the three listeners. This only reads:

   ```powershell
   C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable 'for u in dropbear-wlan@x dropbear-usb0@x dropbear-usb1@x; do echo == $u; systemctl show $u.service -p FragmentPath -p DropInPaths -p ExecStart; done'
   ```

   **Check:** the one for Wi-Fi names the new file and shows `-s`. Both for USB name `/usr/lib/systemd/system/dropbear@.service` and show no `-s`. If one for USB shows
   `-s`, stop: remove the file, run `systemctl daemon-reload`, and find out why before you go on.
3. Put the tablet on the PC's Wi-Fi: **Menu → Settings → Wi-Fi** on the tablet, the network, and its password. Then ask for its address:

   ```powershell
   C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable 'ip -4 addr show wlan0'
   ```

   **Check:** it shows an address on the same network as the PC. That is `<tablet address>`.
4. **Stop:** this opens port 22 on every Wi-Fi that the tablet joins. Go on only when the check of step 2 was right. If it was not, anybody on such a network could try the root password.
   **It changes the tablet:** the command makes the marker file `/home/root/.config/remarkable/rm_enable_ssh_wifi_marker` and starts
   `dropbear-wlan.socket` again, which listens on `wlan0` only (`BindToDevice=wlan0`), and only while the marker is there. The command is `/usr/bin/rm-ssh-over-wlan` on the tablet. Without `on` or `off`, it only prints its help:

   ```powershell
   C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable 'rm-ssh-over-wlan on'
   ```

   **Check:** `Test-NetConnection <tablet address> -Port 22` succeeds.
5. Do the proof under [Verify](#verify-4) now. If a password is offered over Wi-Fi, [turn SSH over Wi-Fi off](#turn-off-ssh-over-wi-fi).
6. Give inkboard the address of the tablet's network card, its MAC, which the search needs. Read it from the tablet:

   ```powershell
   C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable 'cat /sys/class/net/wlan0/address'
   ```

   If you have no `.env`, make one with `Copy-Item .env.example .env`. In it, remove the `#` in front of `INKBOARD_TABLET_MAC`, and put the address after the `=`. A line
   that starts with `#` is ignored. Set it only when the search may run on your networks: see [the search](../page-and-link.md#the-search).

A DHCP reservation in the router keeps the tablet's address the same. inkboard does not need one, because the tablet reports its address while it is connected.

### Verify

- The proof. It only reads:

  ```powershell
  $ssh = 'C:\Windows\System32\OpenSSH\ssh.exe'
  $opts = @('-o','BatchMode=yes','-o','HostKeyAlias=remarkable','-o','StrictHostKeyChecking=yes','-o','CheckHostIP=no','-o','UpdateHostKeys=no')
  $before = (Get-FileHash $env:USERPROFILE\.ssh\known_hosts -Algorithm SHA256).Hash
  & $ssh @opts -o HostName=<tablet address> remarkable 'echo inkboard-ok'
  & $ssh @opts -o PreferredAuthentications=password -o PubkeyAuthentication=no -o HostName=<tablet address> remarkable 'echo x'
  & $ssh @opts -o PreferredAuthentications=password -o PubkeyAuthentication=no -o HostName=10.11.99.1 remarkable 'echo x'
  (Get-FileHash $env:USERPROFILE\.ssh\known_hosts -Algorithm SHA256).Hash -eq $before
  ```

  | Line | Must print | Shows |
  |---|---|---|
  | 1 | `inkboard-ok` | the key works over Wi-Fi |
  | 2 | `Permission denied (publickey).` | a password is not accepted over Wi-Fi |
  | 3 | `Permission denied (publickey,password).` | a password is still accepted over USB, the way back in |
  | 4 | `True` | `known_hosts` is unchanged |

- With an empty `known_hosts`, the first of these connections prints `Host key verification failed.`, and with `-v` there is no line `Offering public key`: a wrong host key stops ssh
  before the login key leaves the PC.
- Pull the cable out while `serve` runs. The chip shows **Connected · Wi-Fi** and the tablet's address.

### If it fails

| You see | Do this |
|---|---|
| `Permission denied (publickey,password).` on line 2 | the unit file is not in use. [Turn SSH over Wi-Fi off](#turn-off-ssh-over-wi-fi), and begin again at step 1 |
| the port does not answer | see that both are on the same Wi-Fi, that the network does not keep devices apart, and that `rm_disable_ssh` does not exist |
| anything else | [turn SSH over Wi-Fi off](#turn-off-ssh-over-wi-fi). The cable still works |

### The way back

[Turn off SSH over Wi-Fi](#turn-off-ssh-over-wi-fi).

## D4: Measure the pen

- **Severity:** planned
- **Duration:** a few minutes
- **Needs:** D3 done, the USB cable, and somebody who taps with the pen
- **Last run:** not known

### When to use it

- At the first setup, after a firmware update, and when nothing draws or the strokes are turned.

### Steps

1. Run `probe`, with the tablet in portrait and the text of the page upright. It only reads:

   ```powershell
   uv run inkboard probe
   ```

2. Move the pen over the screen when it asks, to measure the record size. Hovering is enough. It waits up to 20 seconds (`--wait`), and stops as soon as it has enough.
3. Tap just inside each corner when it asks: top left, top right, bottom right, bottom left.
   **Check:** the fit error is below 0.5. The runs that were measured scored 0.064 and 0.095. A higher one means that a tap was off its corner or that the tablet
   was not in portrait: run `probe` again.
4. Compare its last three lines with your settings:

   ```
   INKBOARD_PEN_DEVICE=/dev/input/event1
   INKBOARD_EVENT_SIZE=16
   INKBOARD_ORIENTATION=swap_xy,flip_y
   ```

   If they differ from the defaults, put them in `.env`. On the tablets that were measured, the defaults were right.

### Verify

- `probe` says that the values are within the known ranges. If it warns about values above them, stop: that is another digitizer, and not a matter of
  settings.
- The capture from D2b draws what you drew then. Add `--event-size 24` if D2b needed `bs=24`:

  ```powershell
  uv run inkboard serve --source replay --replay recordings\raw-d2b.bin
  ```

### The way back

Remove the lines from `.env`. `probe` changes nothing.

### Afterwards

- To change a default for everybody, with measurements from another tablet, change `src/inkboard/core/config.py`. The synthetic recording takes its orientation from there, so make it
  again with `uv run inkboard demo --out tests/fixtures/demo.bin`, and send a pull request.

## D5: Record the sample for the tests

- **Severity:** planned
- **Duration:** a few minutes
- **Needs:** D4 done, and somebody who draws
- **Last run:** never run as written. Last done 26-10-2026

### When to use it

- The sample must be replaced. `tests/fixtures/rm2-sample.bin` holds a circle, a square and the word "inkboard", 11 strokes, drawn with the tablet in portrait.
  `tests/test_rm2_sample.py` checks that it is decoded and drawn upright with the default orientation.

### Before you start

- **Draw only those three things.** The file is committed, and everybody can read it.

### Steps

1. Record it:

   ```powershell
   uv run inkboard record --out tests/fixtures/rm2-sample.bin --seconds 30
   ```

2. If it has another number of strokes than 11, change the number in `tests/test_rm2_sample.py`, in `tests/fixtures/README.md` and in this procedure, in the
   same pull request.
3. Say in the pull request whether the times in the file are shifted. Those in the file of today start at 1000 seconds, so that it does not tell when it was
   drawn. inkboard has no command for that.

### Verify

- `uv run pytest -q tests/test_rm2_sample.py` passes, and a replay of the file shows the three things and nothing else.

### The way back

`git restore tests/fixtures/rm2-sample.bin`, before it is committed.

## D6: Check it live

- **Severity:** planned
- **Duration:** not known
- **Needs:** D4 done. For row (f), D3b done
- **Last run:** 27-10-2026, passed. Rows (a) to (e), (g) and (h) were last run 26-10-2026

Start `uv run inkboard serve` and open `http://127.0.0.1:8000`. Use a blank notebook page.

| From | Do | Expect |
|---|---|---|
| (a) Sketch | draw | strokes appear at once and upright, and their width follows the pressure |
| (b) Sketch | let the tablet sleep, then wake it | the chip goes Down, Connecting, Connected, and strokes are back within seconds |
| (c) the PC | stop the server, move the pen once, then run `C:\Windows\System32\OpenSSH\ssh.exe remarkable "pidof dd"` | no output: no reader is left on the tablet. A read of the screen also runs `dd`, for less than a second, and ends by itself |
| (d) Sketch | write quickly | the page does not trail the pen in a way you can see. If it does, lower `INKBOARD_BATCH_MS` |
| (e) Sketch, Horizontal | set the notebook to landscape with **Document settings** and **Set to landscape** on the tablet, switch the page to Horizontal, and draw | strokes are upright. If they are upside down, change `HORIZONTAL_CLOCKWISE` in `src/inkboard/static/app.js` |
| (f1) the cable in | draw, and switch to Screen | the chip shows **Connected · USB**, and Screen works |
| (f2) the cable in | pull it out, draw, and switch to Screen | Connecting, and then **Connected · Wi-Fi** with the tablet's address within about 2 seconds. Screen works, and there is no lag that you can see |
| (f3) on Wi-Fi | plug the cable in | back to USB without loading the page again, once Windows has the cable network up |
| (f4) the cable in | draw while you pull it out | the stroke ends, and no line joins it to the next |
| (f5) the cable in | pull it out and plug it in three times within 10 seconds, and leave it in | it does not jump back and forth |
| (f6) on Wi-Fi | let the tablet sleep for a minute, then wake it | the chip says `connection lost` and then `no answer (tablet asleep?)`, and it connects again by itself |
| (f7) the search, with `INKBOARD_TABLET_MAC` set | stop `serve`, delete [`link.json`](../page-and-link.md#where-the-address-is-kept), pull the cable out, and start `serve` | the log shows `link.search … found=1`. Windows often still knows the tablet, and the answer then comes without any traffic. To force a real search, which takes several seconds on a home network, first run `Remove-NetNeighbor -IPAddress <tablet address> -Confirm:$false` in an elevated PowerShell, and start `serve` at once, because Windows learns the tablet again within seconds |
| (f8) a dead address, with the cable out | choose an address that is not in use and see that `Test-NetConnection <unused address> -Port 22` fails. Delete `link.json`, set `INKBOARD_WIFI_ADDRESSES=<unused address>,<tablet address>` in `.env`, and start `serve` | the tablet connects after 3 seconds of waiting for the address that is not in use. Remove the setting again |
| (g) the export | draw a small diagram with a few words, press **Copy image**, paste it into an AI chat and ask what it shows. Then press **Save PNG** and open the file | the chat reads it right. The file is 1404 × 1872, or 1872 × 1404 in Horizontal, black ink on white. In Claude Code in a Windows terminal, paste with **Alt+V** |
| (h1) Screen | draw a few shapes, and one long stroke | a new picture about 2 seconds after each lift of the pen, and none during the long stroke. The tablet's own ink stays smooth |
| (h2) Screen | erase with the toolbar's Eraser | what is erased is gone from the picture |
| (h3) Screen and Sketch | Save PNG in both | the drawing stands in the same place, within a few pixels |
| (h4) Screen | turn the notebook to landscape, and switch the page from Vertical to Horizontal | the picture changes by itself |
| (h5) Screen | pull the cable out | with SSH over Wi-Fi, the link moves to Wi-Fi, and Screen fetches a new picture. Without it, the chip says Down and the last picture stays until the cable is in again |
| (h6) Screen | hide the browser tab and draw | no read until the tab is shown again |
| (h7) Screen | Copy image with Copy menu off | the tablet's menu is painted white |

**The way back:** none. It changes nothing but the notebook page, `link.json`, and the setting of (f8), which you remove.

## D7: Measure the screen offset and the menu

- **Severity:** p2
- **Duration:** not known
- **Needs:** D3 done, the USB cable, and a clone of the repository
- **Last run:** 26-10-2026, passed

### When to use it

- Screen says `supports firmware …`: this version was never measured, and nothing is read until it is.
- Screen says `the frame does not look like a screen image`: the place in memory has moved inside a known version.

Everything here only reads the tablet.

### Before you start

- Keep a **blank notebook page** open. The frame shows whatever is on the screen.

### Steps

1. Read the version and the memory map:

   ```powershell
   C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable 'grep RELEASE_VERSION /usr/share/remarkable/update.conf; set -- $(pidof xochitl); grep -A1 /dev/fb0 /proc/$1/maps'
   ```

   **Check:** it shows the version, the map of `/dev/fb0`, and the map after it.
2. Save this script as `$env:TEMP\screen_check.py`. It reads a window that is a little wider than the frame around the known offset, finds where a frame that is opaque
   everywhere begins, and says which layout it knows. It prints only numbers, and keeps the frame in memory:

   ```python
   """Re-measure the Screen view after a firmware update (read-only on the tablet)."""

   import gzip
   import re
   import subprocess
   import sys

   from inkboard.core.config import Settings
   from inkboard.services.screen import FRAME_BYTES, FRAME_OFFSET, FRAME_PIXELS, detect_layout, icon_mask
   from inkboard.services.sources import ssh_base_argv

   base = FRAME_OFFSET - 4096
   remote = (
       "set -- $(pidof xochitl); pid=$1; "
       "a=$(grep -A1 /dev/fb0 /proc/$pid/maps | tail -n1 | cut -d- -f1); "
       f"{{ dd bs=1 skip=$((0x$a + {base})) count=0 && dd bs={FRAME_BYTES + 8192} count=1; }} "
       "< /proc/$pid/mem 2>/dev/null | gzip -1"
   )
   run = subprocess.run([*ssh_base_argv(Settings()), remote], capture_output=True, timeout=30, check=False)
   raw = gzip.decompress(run.stdout)
   alpha = raw[3::4]
   print("ssh exit", run.returncode, "bytes read", len(raw))
   # The frame is the run of opaque pixels (alpha 255) at least one frame long.
   edges = [-1, *(m.start() for m in re.finditer(rb"[^\xff]", alpha)), len(alpha)]
   runs = [(a + 1, b - a - 1) for a, b in zip(edges, edges[1:], strict=False) if b - a - 1 >= FRAME_PIXELS]
   if not runs:
       sys.exit("no all-opaque frame near the old offset: the memory layout changed - stop and investigate")
   start, length = runs[0]
   frame = raw[4 * start : 4 * start + FRAME_BYTES]
   layout = detect_layout(frame)
   print("frame offset", base + 4 * start, "- in code:", FRAME_OFFSET, "- opaque run", length, "of", FRAME_PIXELS)
   print("layout", layout.name if layout else "NOT RECOGNISED")
   for x, y in ((36, 36), (1328, 36), (36, 1796)):
       print("icon box", (x, y), icon_mask(frame, x, y).hex()[:16])
   ```

3. Run it in the repository folder, with the toolbar open and the tablet in portrait:

   ```powershell
   uv run python $env:TEMP\screen_check.py
   ```

   **Check:** the layout is `portrait-open`. The icons fit only at the true offset, which matters when the opaque run is longer than one frame.
4. Run it again with the toolbar closed, and both ways in landscape mode.
   **Check:** the layouts are `portrait-closed`, `landscape-open` and `landscape-closed`.
5. Add the first two parts of the version, such as `3.30`, to `SUPPORTED_FIRMWARE` in `src/inkboard/services/screen.py`. **If the offset has moved,** note that all versions in that list share one `FRAME_OFFSET`, so a new value makes the
   others read the wrong place. For your own use, change it and list only your version. For everybody, the code first needs an offset for each version: open an issue with what you measured. If a layout was not recognised, the icons have changed: take
   the new masks of 40 × 40 from the frame, with `icon_mask(frame, x, y).hex()` in full, into `MASKS`.
6. Bring the tests in `tests/test_screen.py` along, and run [the checks](../../AGENTS.md#commands).

### Verify

- The rows (h1) to (h7) of [D6](#d6-check-it-live) are right on the tablet.

### If it fails

| You see | Do this |
|---|---|
| `ssh exit 255 bytes read 0`, whatever the next line says | ssh failed, for instance because the tablet sleeps. Wake it, see that `ssh remarkable "echo ok"` works, and run the script again |
| `ssh exit 0 bytes read 0` | the tablet answered, but the memory could not be read. See that the tablet shows an open notebook, and run the script once more. If it is still 0, the memory layout has changed: stop, and open an issue with the version |
| `no all-opaque frame near the old offset`, and bytes were read | stop. The memory layout has changed, and this script cannot find the new place. Open an issue with the version |
| `NOT RECOGNISED`, and the offset is the one in the code | the icons have changed, or a pop-up lies over the toolbar. Close it and run the script again, and then take new masks as step 5 says |
| anything else | leave the version out. Screen then refuses it, and Sketch goes on |

### The way back

`git restore src/inkboard/services/screen.py tests/test_screen.py`. The tablet was only read.

### Afterwards

- Delete `$env:TEMP\screen_check.py`.
- A pull request with the new version is welcome. Say in it which tablet and which firmware you measured on.

## D8: Back up the whole tablet

- **Severity:** planned. Before every change on the tablet after D3
- **Duration:** about 9 minutes
- **Needs:** D3 done, the USB cable, and about 13 GB free on the drive: the raw size of the storage, 7.65 GB, and 5 GiB more. The backup itself is about 440 MB
- **Last run:** 26-11-2026, passed

### When to use it

- Before D3b, and before anything is written on the tablet outside `/tmp`. One backup covers the changes of one sitting. A change on a later day gets a new one. The one exception is
  [after a firmware update](#after-a-tablet-firmware-update), where SSH over Wi-Fi is turned off before the backup.

### Before you start

- **A backup holds secrets,** such as Wi-Fi passwords, cloud tokens and SSH host keys, **and every notebook.** Keep it on your PC. Never sync it, share it or commit it.

### Steps

1. Plug the cable in, and keep the tablet awake for about ten minutes, by tapping the blank page now and then.
2. Run the script, with a word of your own for `<label>`. It only reads the tablet:

   ```powershell
   uv run python scripts/tablet_backup.py "$env:USERPROFILE\Backups\remarkable\$(Get-Date -Format yyyy-MM-dd)-<label>"
   ```

   **Check:** the folder has the name you gave, and not `<name>.partial-<time>`. The script works in the second, and renames it only when every check has passed.

The script refuses a folder that is there already, and one inside a git repository. On Linux and macOS, it makes the folder readable by its owner only. What the backup holds is in the text at
the top of the script and in the `README.txt` that it writes: a raw image of `mmcblk2` and of both boot areas, a copy of the files in `/home` and `/etc` with the tablet's own list and SHA-256 sums, and
`SHA256SUMS` for all of it. The security partition `mmcblk2rpmb` is left out, because it is a character device. The partitions that are mounted for writing, p1, p2 and p4, change while the tablet runs, so
their sums are reported and not required. p4 is checked through the copy of its files.

### Verify

- [Check the backup](#check-a-backup), and then try to [restore one file](#restore-one-file) from it.

### If it fails

| You see | Do this |
|---|---|
| the script stops, or the folder keeps `.partial-` in its name | it is not a backup. Wake the tablet, and run it again with a new name |
| anything else | do not change the tablet |

### The way back

none. The tablet is only read.

## Check a backup

- **Severity:** planned
- **Duration:** not known
- **Needs:** Git for Windows, which has `sha256sum`
- **Last run:** 27-10-2026, passed

```powershell
Set-Location "$env:USERPROFILE\Backups\remarkable\<backup folder>"
& 'C:\Program Files\Git\usr\bin\sha256sum.exe' -c SHA256SUMS
```

**Verify:** every line ends in `OK`.

**The way back:** none. It changes nothing.

## Restore one file

- **Severity:** planned
- **Duration:** a few minutes
- **Needs:** a backup from D8, D3 done, and the USB cable
- **Last run:** 27-10-2026, passed

### When to use it

- To prove a backup, with `etc/hostname`, or when a file on the tablet is lost or damaged.

### Steps

1. Copy the file from the backup to `/tmp/restore-test` on the tablet. **This writes to the tablet,** in memory only. For another file, use its name in the list `home-etc.list`:

   ```powershell
   uv run python scripts/tablet_backup.py "$env:USERPROFILE\Backups\remarkable\<backup folder>" --restore-test etc/hostname
   ```

   **Check:** it prints the SHA-256 of the file.
2. Compare it with the file on the tablet:

   ```powershell
   C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable 'sha256sum /tmp/restore-test/etc/hostname /etc/hostname'
   ```

   **Check:** both sums are the same, when you prove a backup.
3. If the file must be put back, move it with an ssh command that you write and run yourself. The script never does that.
   **Stop:** it replaces a file on the tablet. Take a new backup first.

### Verify

- The sum from step 1 is the one in the backup's `home-etc.sha256`.

### The way back

Remove the copy:

```powershell
C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable 'rm -r /tmp/restore-test'
```

## Turn off SSH over Wi-Fi

- **Severity:** planned
- **Duration:** a few minutes
- **Needs:** the USB cable
- **Last run:** not known

### When to use it

- You no longer want port 22 open on Wi-Fi, or the proof in D3b failed. USB keeps working all the time.

### Steps

1. Close the port. **This changes the tablet:**

   ```powershell
   C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable 'rm-ssh-over-wlan off'
   ```

   **Check:** `Test-NetConnection <tablet address> -Port 22` fails.
2. **Stop:** go on only when the port is closed. Without the unit file, Wi-Fi accepts the root password.

   ```powershell
   C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable 'rm /etc/systemd/system/dropbear-wlan@.service'
   ```

3. Let the tablet read its unit files again:

   ```powershell
   C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable 'systemctl daemon-reload'
   ```

4. Make inkboard forget the Wi-Fi: stop `serve`, put a `#` in front of `INKBOARD_TABLET_MAC` and `INKBOARD_WIFI_ADDRESSES` in `.env`, and delete [`link.json`](../page-and-link.md#where-the-address-is-kept).
   inkboard writes the file again when the tablet is on Wi-Fi and connects over the cable, and then tries that address when the cable is out. No setting prevents that. The tablet's port is closed, and the check of
   the host key stops any other device that has the address, before the login.

### Verify

- With the cable in, the chip shows **Connected · USB**. With the cable out, the port on Wi-Fi does not answer.

### The way back

[D3b](#d3b-turn-on-ssh-over-wi-fi).

## Remove the key login

- **Severity:** planned
- **Duration:** a few minutes
- **Needs:** the USB cable, and the root password
- **Last run:** not known

### When to use it

- You stop using inkboard, or the PC no longer needs to reach the tablet. If SSH over Wi-Fi is on, [turn it off](#turn-off-ssh-over-wi-fi) first, because that needs the key.

### Steps

1. On the tablet, remove the line that ends in `inkboard` from `/home/root/.ssh/authorized_keys`. **This changes the tablet.** A command for it is `not known` ([R-3](../../ROADMAP.md#r-3-the-way-out-of-the-setup-has-been-followed-once)): log in with `ssh remarkable`, and
   use an editor there.
   **Check:** `C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes remarkable "echo ok"` says `Permission denied`.
2. On the PC, forget the host key:

   ```powershell
   C:\Windows\System32\OpenSSH\ssh-keygen.exe -R remarkable
   ```

3. Remove the block `Host remarkable` from `~/.ssh/config`, or put your copy from D3 back if nothing else in the file has changed since.
4. **Stop:** the key cannot be made again. Go on only when nothing else uses it.

   ```powershell
   Remove-Item $env:USERPROFILE\.ssh\id_ed25519_remarkable, $env:USERPROFILE\.ssh\id_ed25519_remarkable.pub
   ```

### Verify

- `ssh root@10.11.99.1` asks for the password.

### The way back

[D2](#d2-log-in-for-the-first-time) and [D3](#d3-log-in-with-a-key), with a new key. After step 4, the old one is gone.

## Remove inkboard

- **Severity:** planned
- **Duration:** a few minutes
- **Needs:** the USB cable
- **Last run:** not known

### When to use it

- You stop using inkboard. On the PC, it is the repository folder and, once it has seen the tablet on Wi-Fi, a small `link.json`.

### Steps

1. Stop `serve` with Ctrl+C.
2. If you use SSH over Wi-Fi, [turn it off](#turn-off-ssh-over-wi-fi).
3. [Remove the key login](#remove-the-key-login).
4. **Stop:** the repository folder can hold your own recordings in `recordings/`, and your settings in `.env`. Keep what you want from it. Then delete the folder, and
   [`link.json`](../page-and-link.md#where-the-address-is-kept).

### Verify

- `ssh remarkable` no longer finds the tablet, and no `serve` answers on `http://127.0.0.1:8000`.

### The way back

Clone the repository again, and set the tablet up from [D2](#d2-log-in-for-the-first-time).

### Afterwards

- The backups from D8 stay where you put them. They hold secrets and every notebook, so decide what happens to them.

## Not a fault

- **The cable is in again, but the chip stays on Wi-Fi for up to about 30 seconds.** Windows is bringing the cable network up.
  `Get-NetIPAddress -AddressFamily IPv4 | Where-Object IPAddress -like '10.11.99.*'` shows when it is there.
- **`pidof dd` shows a reader after the server was stopped.** A clean stop leaves one until the pen next moves. One from a connection that broke while the tablet slept stays until the tablet
  gives that connection up. It only reads the pen, and ends the next time the pen moves after its connection is closed.
