# ADR 0003: USB or Wi-Fi is chosen for each connection, and the host key proves the tablet

- **Status:** accepted
- **Date:** 27-10-2026
- **Decided by:** the owner
- **Builds on:** [ADR 0001](0001-pen-events-over-system-ssh.md) and [ADR 0002](0002-read-the-screen-from-xochitl-memory.md)

## Context

At first, inkboard reached the tablet only over the USB cable (`10.11.99.1`), through the host entry `remarkable` in `~/.ssh/config`. The
cable should be optional: inkboard should use it when it is in and the tablet's Wi-Fi when it is not, switch by itself, say on the status chip
which link is in use, and work on any Wi-Fi. The pen stream of Sketch and the reading of Screen must both follow the link.

On Wi-Fi, the tablet's address is not fixed, and a device that is not the tablet can have the address that inkboard last saw. The login key has no
passphrase, so it must never be offered to such a device, and the pen stream must never be read from it.

## Decision

1. **There is one pen source, and it asks a link object for a route before every connection.** A thread that watches the link ends the running
   ssh when a better link appears, and the loop that already restarts ssh then connects over the new one.
2. **The order** (`TabletLink.resolve` in `src/inkboard/services/link.py`) is tried before every connection:
   1. USB `10.11.99.1`, only when the PC routes that address over the USB adapter and port 22 answers
   2. the Wi-Fi address that the tablet reported for itself, and then the last one that a stream ran on. Both are kept in a local
      `link.json`, which takes private LAN addresses only
   3. `INKBOARD_WIFI_ADDRESSES`, in order
   4. a search of the PC's own networks for the tablet's MAC, only when the user has set it in `INKBOARD_TABLET_MAC`. No MAC is a
      default, so a new installation sends nothing on the network
3. **Every connection proves that the address is the tablet.** inkboard connects to the entry `remarkable` with
   `-o HostName=<address> -o HostKeyAlias=remarkable -o StrictHostKeyChecking=yes -o CheckHostIP=no -o UpdateHostKeys=no` in its own
   command line. A wrong host key ends ssh before the user is authenticated, so the key is never offered. That was seen with `-v`. Such a
   Wi-Fi address is skipped for ten minutes. The connection of the pen stream is itself the check, and only the move back to USB runs one
   `echo inkboard-ok` first.
4. **Watching the cable is local.** Every second, the PC is asked with a UDP socket (`connect` and `getsockname`) whether `10.11.99.1`
   goes over the USB adapter. Nothing is sent. When the cable goes out while USB is in use, inkboard switches at once. When it comes in while
   Wi-Fi is in use, inkboard switches after two checks in a row and the check of the host key.
5. **The search is quiet and has limits.** It covers only private subnets of the PC's physical adapters, up to a `/22`. It skips a subnet
   that is routed into a VPN, and never runs while the USB route is up. It sends one UDP datagram to the discard port of each address, so that Windows
   learns the MAC addresses, reads the neighbour cache, and contacts port 22 only on the tablet's MAC. It runs once when the tablet is lost,
   then after 5 and 15 minutes, and then hourly, and begins again after a connection. A larger network, a VPN or a search that found nothing is named on the
   chip, and never cut short in silence.
6. **On the tablet, SSH over Wi-Fi is turned on with the firmware's own switch** (`rm-ssh-over-wlan on`). Login with a password is turned
   off for the Wi-Fi listener alone, by a unit file that takes the place of the alias `dropbear-wlan@`
   (`contrib/dropbear-wlan@.service`). A full and verified backup comes first.

The reasons:

- One source keeps one model of the strokes and one status. A switch is only a new connection, and the hub ends an open stroke on it
  (`StrokeBuilder.lost`), so a pen that is lifted in the gap never draws the path it hovered.
- The options for the host key stand in inkboard's own command line, so the check does not depend on `~/.ssh/config`, and inkboard does not
  write to `known_hosts`.
- A check of the route sees the cable within a second and costs the tablet nothing. A TCP check would leave over the LAN when the cable
  is out, because Windows then routes `10.11.99.1` there.
- The quiet search finds the tablet on a new network without scanning ports, and its pauses keep a sleeping tablet down to one search an hour after the first three.

## Options considered

- **Two sources, one for each link, with the hub choosing between them.** Rejected: one source keeps one model of the strokes and one
  status.
- **A second host entry, `remarkable-wifi`, in `~/.ssh/config`, and a setting to choose it.** Rejected: two entries can drift apart.

## Consequences

- Port 22 on the tablet now answers on every Wi-Fi that it joins, for login with a key only. The key has no passphrase and is now used over the
  LAN as well as the cable. The check of the host key protects it.
- A firmware update replaces `/etc`, so the unit file is gone while the marker in `/home` stays. SSH over Wi-Fi then comes back **with
  login by password**, until the unit file is installed again. [The runbook](../operations/device-setup.md) has the steps after an
  update.
- Windows reports a refused TCP connection only after about 2 seconds, so the check of the port waits 3. A dead address in the list costs
  that long.
- After the cable is plugged in again, Windows can take up to about 30 seconds to bring the USB network back. inkboard stays on Wi-Fi until then.
- The search uses reads that only Windows has (`Get-NetAdapter` through PowerShell, and `arp.exe -a`). Elsewhere it says that it is not available,
  and when one of the two fails, it says which. CI covers it with fakes on Linux and Windows.
- `probe`, `record` and the steps of the runbook still use the host entry as it is written, which is USB.
- Reading the screen takes 0.87 to 1.04 seconds over Wi-Fi, and about 0.85 over USB.
