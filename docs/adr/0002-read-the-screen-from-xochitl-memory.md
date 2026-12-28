# ADR 0002: The tablet's screen is read from xochitl's memory over SSH, read-only

- **Status:** accepted, point 5, and when a frame is held and who is given it (under Consequences), replaced by [ADR 0004](0004-a-command-pulls-the-screen.md)
- **Date:** 26-10-2026
- **Decided by:** the owner
- **Builds on:** [ADR 0001](0001-pen-events-over-system-ssh.md)

## Context

inkboard's live view rebuilds the drawing from pen events. Much of what a user does on the tablet never reaches the pen stream: the
toolbar Eraser used with the tip, which arrives as an ordinary stroke, selections, moved or deleted content, text, page turns and menus.
With the standard Marker, there is no eraser end that the stream could report. To hand an agent what is really on the tablet, the page needs
the tablet's own screen image, without giving up the view that shows strokes at once.

The reMarkable 2 has no public way to read its screen, and `/dev/fb0` reads empty. reMarkable's app, `xochitl`, keeps the image in its own
memory. Since firmware 3.23 and 3.24 it is a frame of 1404 × 1872 in ABGR32 (the bytes B, G, R, A in memory), in the anonymous map that
follows the map of `/dev/fb0`, at a fixed offset. The community found where it is
([goMarkableStream issue 140](https://github.com/owulveryck/goMarkableStream/issues/140),
[reSnap pull request 27](https://github.com/cloudsftp/reSnap/pull/27)). inkboard measured the offset on its own, two pixels later than
reSnap's, and shares no code with either project.

## Decision

1. The frame is read over the SSH login that is already there: `dd` from `/proc/<xochitl pid>/mem` at the measured offset, compressed with
   the tablet's own busybox `gzip`, in one SSH run for each picture.
2. It is a second view, **Screen**, beside the view of the strokes, **Sketch**. The page receives raw RGBA over loopback.
3. The command that runs on the tablet is fixed text and two integers. It first checks the firmware version on the tablet
   (`/usr/share/remarkable/update.conf`), and ends before it reads any memory on a version that was never measured.
4. Every frame must have the exact size, and alpha 255 on every pixel, before it is used. An offset that has moved breaks that, unless it has
   moved by whole pixels and all the memory it then reads is opaque. A read that breaks it never reaches the page.
5. The screen is read only while a page shows Screen: after the pen rests, on Refresh, when the view is switched and after a new connection,
   one read at a time.

The reasons:

- Nothing is installed or changed on the tablet. The login, `known_hosts` and the care for the child process are those of the pen stream.
- The picture is exactly what the tablet shows, so the agent sees erasing, selections and text as the user does.
- It is fast enough for pictures: about 0.85 seconds for each over USB with `gzip -1`. Half a second of that is the SSH connection, which the
  Windows client cannot share between runs.

## Options considered

- **A streaming helper on the tablet,** goMarkableStream, or reStream with its binaries. Rejected: it installs something on the tablet.
- **The rm2fb framebuffer shim.** Rejected: it needs an older firmware and changes the tablet.
- **A PNG made on the server with an image library.** Rejected: a new dependency, and nothing gained over loopback.

## Consequences

- The offset and the list of firmware versions are measurements, and nobody has promised them. A firmware update can move the offset, as
  3.23 and 3.24 did. Screen refuses a version that was not measured. Within a measured one, it reports a bad frame, apart from the exception in point 4. Sketch goes on, and section D7 of
  [the runbook](../operations/device-setup.md) says how to measure again. Versions 3.24.0.149 and 3.29.0.153 share the offset 2,629,640.
- It is not live video. A picture comes a second or two after the pen lifts, and what is done with a finger needs Refresh. Live video would
  need a helper on the tablet, which is a change to it.
- A frame is as private as handwriting, shows whatever is open on the tablet, and is read as root. So it is never logged and never written to
  disk by the server, it is held only while a page shows Screen, and it is served only to the page's own request from the same origin, with
  no caching and no side effect.
- The tablet's menu is known by its own icons (masks of 40 × 40, for the right-handed toolbar), so that Copy menu can paint it white. A layout that
  is not recognised keeps the menu, and the page says so.
