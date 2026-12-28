# ADR 0001: The pen is read over the system's OpenSSH client, in threads

- **Status:** accepted
- **Date:** 25-10-2026
- **Decided by:** the owner

## Context

inkboard must stream the pen events of the reMarkable 2 (`/dev/input/event1`, `input_event` records of 16 bytes) to a Python service on a
Windows PC, with low latency. The tablet offers root SSH over USB (`10.11.99.1`) and, depending on the firmware, over Wi-Fi.

## Decision

1. `SshSource` starts the system's OpenSSH client with `subprocess.Popen`, as
   `C:\Windows\System32\OpenSSH\ssh.exe -T -n -o BatchMode=yes … remarkable "echo inkboard-ready >&2; exec dd bs=<size> if=<device> 2>/dev/null"`.
2. One thread reads stdout unbuffered, and another drains stderr. What they read reaches the asyncio loop through `call_soon_threadsafe`.

The reasons:

- There is no cryptography to depend on. Keys, `known_hosts` and `~/.ssh/config` work exactly as in the user's own terminal.
- It does not depend on the type of the asyncio loop. A Selector loop on Windows cannot start subprocesses, and uvicorn may choose one.
- The marker on stderr says precisely when the stream is connected, and ssh's own error lines become the status on the page.

## Options considered

- **paramiko, as remarkable_mouse uses it.** Rejected: it adds a dependency for cryptography.
- **asyncssh, or a subprocess started by asyncio.** Rejected: asyncssh adds a dependency for cryptography, and a Selector loop on Windows
  cannot start the subprocess.

## Consequences

- inkboard looks after a child process: it is started again after 1, 2 and then 3 seconds, it has a process group of its own (a new session
  on other systems than Windows) so that Ctrl+C reaches only inkboard, and it is terminated or killed on a stop.
- A Windows PC often has two ssh clients on PATH, Git's and the system's. So the client is a setting, `INKBOARD_SSH_BIN`, and the one in
  System32 is the default on Windows.
- The `dd` on the tablet ends only when it next writes to a closed pipe. A reader can therefore stay on the tablet until the pen moves
  again, and longer when the connection broke while the tablet slept. It only reads the pen device, which several readers can
  share.
- Login with a key must work without a question (`BatchMode=yes`). That takes a key without a passphrase that belongs to the
  tablet's host entry alone, or a key with a passphrase that is loaded in the SSH agent.
