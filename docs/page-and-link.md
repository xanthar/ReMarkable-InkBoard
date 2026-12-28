# The page and the link

What each part of inkboard's page does, what an exported image holds down to the pixel, and how inkboard chooses between the USB cable
and Wi-Fi.

## The page

The page shows one of two boards, **Sketch** or **Screen**:

- **Sketch** draws your pen strokes the moment they happen, and the line width follows the pressure of the pen. It shows only what the
  pen does. Erasing with the toolbar, selections, moved content, text and page turns are not part of it.
- **Screen** shows the tablet's own screen a second or two after you lift the pen, exactly as the tablet shows it: erasing,
  selections, typed text and the menus included. By itself, the page waits until the pen rests, so the tablet's own ink stays
  smooth. Refresh, choosing Screen and switching the view ask at once, also while the pen is down.

| On the page | Does |
|---|---|
| **Sketch \| Screen** | chooses the board. The browser remembers the choice |
| **Vertical / Horizontal** | matches the page to the tablet: Vertical for portrait, Horizontal for the tablet's landscape mode. The pen does not report how the tablet is held, so you set this yourself. In Screen, switching it also fetches a new picture. The browser remembers the choice |
| **Copy image** | puts what is showing on the clipboard as a PNG. It needs the page focused, and opened as `127.0.0.1` or `localhost` |
| **Save PNG** | downloads the same image |
| the status chip | says how the page is connected, such as `Connected · USB` or `Connected · Wi-Fi 192.168.1.42`, and otherwise what was tried and why it failed. What each text means is in [the runbook](operations/device-setup.md#start-here) |

Copy image and Save PNG are greyed out while there is nothing to export.

On the tablet, landscape is set for each document: open it, tap **Document settings** in the toolbar, and then **Set to landscape**.

When the tablet goes to sleep, the chip turns to **Down** and says why: first `connection lost`, then `no answer (tablet asleep?)`. The
server keeps trying by itself. The strokes come back a few seconds after the tablet wakes, and Screen then fetches a new picture too.

### In Sketch

- **Clear** empties the page after you have confirmed it. Nothing changes on the tablet, and there is no undo.
- The counter shows the number of strokes on the page.
- **Erasing shows as ink.** With the standard Marker you erase by choosing the Eraser in the toolbar and using the tip of the pen, and the pen
  reports that as an ordinary stroke. Switch to Screen to see what is erased, or press Clear and draw again. The eraser end of the Marker
  Plus is reported as an eraser and is not drawn.
- **A tap on the toolbar with the pen draws a dot,** because it is a short stroke. What is done from the menus, such as erasing a selection,
  never reaches Sketch.
- **You can draw on the page only.** Choose the selection tool on the tablet first. The pen still reports its movements, so Sketch draws them,
  and the tablet leaves no ink in the notebook. Screen shows the tablet as it is, so there you see the selection lasso instead.

### In Screen

- **Refresh** fetches a picture now. You need it after a page turn, a menu, or anything else that is done with a finger, because fingers
  are not part of the pen stream.
- The text beside the chip says `Updating…`, the time of the picture, or the error. After an error, the last picture stays and is dimmed.
- **Copy menu** is off by default. Copy image and Save PNG then paint the tablet's toolbar white, so that an AI sees only your page.
  When you tick it, the toolbar is part of every later picture until you untick it, because the browser remembers the choice. inkboard knows the toolbar by its icons, open or closed, in portrait and landscape, for the right-handed layout. When it cannot tell
  where the menu is, it keeps the menu, and the notice says `menu kept`. That happens with a pop-up, in the file library, and with the
  left-handed layout.
- A hidden browser tab stops asking for pictures, and asks again when it is shown.
- When `inkboard snapshot` runs, the page shows the picture that the command fetched. The command reads the screen at once, also while the
  pen is down.
- **It is not live video.** Each picture takes about 0.8 to 1 second, because each is a new SSH connection: the SSH client of Windows cannot
  share one between runs. Why there is no video is under "Not planned" in [ROADMAP.md](../ROADMAP.md#not-planned).

## Image export

Copy image and Save PNG export the board that is showing, in the view that is chosen.

### Sketch

The page draws the strokes again on a canvas that is not on the screen. The numbers are set in `src/inkboard/static/app.js`
(`EXPORT_SHORT`, `EXPORT_LONG`, `PEN_WIDTH`, `MIN_FACTOR`) and `src/inkboard/static/styles.css` (`--export-ink`, `--export-paper`).

| Item | Value |
|---|---|
| Size | 1404 × 1872 pixels in Vertical and 1872 × 1404 in Horizontal, the size of the tablet's screen |
| Colours | ink `#111111` on opaque `#ffffff`. The paper is painted behind the ink last, so what an eraser would wipe stays white |
| Line width | `max(0.6, short side × 0.0035 × (0.25 + 0.75 × pressure))` pixels, with round caps and joins. The first point of a stroke is a dot |
| Horizontal | the portrait page turned a quarter turn clockwise (`HORIZONTAL_CLOCKWISE`) |
| Area | the full sheet, with no margin and no crop |
| Eraser strokes | not drawn |
| File name | `inkboard-YYYY-MM-DD-HHMMSS.png`, in local time |

### Screen

The frame as the tablet shows it. The numbers are set in `src/inkboard/services/screen.py` (`FRAME_*`, `FRAME_OFFSET`,
`SUPPORTED_FIRMWARE`, `LAYOUTS`, `MASKS`) and `src/inkboard/static/app.js` (`FRAME_W`, `FRAME_H`).

| Item | Value |
|---|---|
| Source | 1404 × 1872 BGRA from the memory of `xochitl`, the tablet's app: the map after `/dev/fb0` in `/proc/<pid>/maps`, plus 2,629,640 bytes. Measured on firmware 3.24.0.149 and 3.29.0.153 |
| Firmware | checked on the tablet before anything is read: `update.conf` must say 3.24.x or 3.29.x, otherwise the read stops with exit code 5 |
| Check | exactly 10,513,152 bytes, and alpha 255 on every pixel. Otherwise nothing reaches the page |
| Size | 1404 × 1872 pixels in Vertical and 1872 × 1404 in Horizontal, turned clockwise like Sketch |
| Colours | the tablet's own pixels, opaque. In colour on firmware 3.29 |
| Menu | with Copy menu off, the menu areas of the recognised layout are painted white before the picture is turned. A layout that is not recognised keeps its menu |
| Layouts | `portrait-open`, `portrait-closed`, `landscape-open` and `landscape-closed`, told apart by 40 × 40 masks of the icons (the round toolbar button and the close X) at fixed places. For the right-handed toolbar |
| File name | `inkboard-screen-YYYY-MM-DD-HHMMSS.png`, in local time |

### `inkboard snapshot`

The command writes the same pixels as the page's Screen export, with two differences. The menu is always painted white when the layout is
recognised, because there is no Copy menu to tick. And the picture is turned by the layout of the tablet, not by the view of the page:
`--turn auto` turns a `landscape-*` layout clockwise and leaves an `unknown` one, and `--turn none` or `--turn cw` decides it.

The file is an 8-bit RGB PNG without alpha, because every pixel of a frame is opaque, and it holds only the parts IHDR, IDAT and IEND.
`tests/test_pull.py` holds the SHA-256 of the page's own Save PNG of the test card, so that a change in the command that alters the
pixels is seen. A change in the page is not, and is [checked by hand](operations/maintenance.md#check-or-renew-the-hash-of-the-screen-export).

## USB and Wi-Fi

Before every connection, inkboard tries these in order:

1. **The USB cable** (`10.11.99.1`), when the PC has the cable network and the tablet answers.
2. **The tablet's last Wi-Fi addresses:** the one that the tablet reported for itself while it was connected, and then the last one that
   worked. Both are kept in a small file, `link.json`, and only private LAN addresses are accepted.
3. **The addresses in `INKBOARD_WIFI_ADDRESSES`,** in order.
4. **A search** of your PC's own network for the tablet's network card, only when you have set `INKBOARD_TABLET_MAC`. It takes several
   seconds on a typical home network. When Windows already knows the tablet and it is awake, the answer comes at once.

**On a new network, plug the cable in once.** The tablet then reports its Wi-Fi address, and inkboard uses it the next time the cable
is out.

**It switches by itself.** When you pull the cable, inkboard moves to Wi-Fi within about two seconds. When you plug it in again, inkboard moves
back as soon as Windows has the cable network up, which can take up to half a minute. A stroke that you are drawing during a switch
ends, and nothing joins it to the next one.

**When it cannot reach the tablet, the chip lists what it tried,** for example
`USB: cable not connected; 192.168.1.42: no answer (tablet asleep?); next Wi-Fi search in 5 min`. A network that is too large to search,
one that a VPN carries, and a search that found nothing are named there too.

### The search

- It is off until you set your tablet's MAC, and then it runs only on Windows. Set it only on networks that you own or may scan.
- It covers the private networks of your PC's physical adapters, up to 1,022 addresses in each (a `/22`). It leaves out a network that
  your VPN carries, and does not run while the cable is in.
- It first reads which network cards Windows already knows, which sends nothing. Only when the tablet is not among them, or does not answer there, for instance because it sleeps, does it send one
  empty UDP packet to each address, so that Windows learns their network cards.
- It contacts the SSH port only on a device whose network card is your tablet's.
- It runs once when the tablet is lost, then after 5 and 15 minutes, and then once an hour until the tablet is back. A sleeping tablet
  causes at most one search an hour after that.

### Where the address is kept

| System | `link.json` is in |
|---|---|
| Windows | `%LOCALAPPDATA%\inkboard\` |
| any other | `$XDG_STATE_HOME/inkboard/`, or `~/.local/state/inkboard/` when that is not set |

It holds up to two addresses, with a time for each. To make inkboard forget them, stop `serve` and delete the file. It is
written again the next time the tablet is connected, over USB too, while it is on Wi-Fi.
