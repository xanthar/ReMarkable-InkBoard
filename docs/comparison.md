# How inkboard compares with similar tools

Several good tools show a reMarkable on a computer, and inkboard builds on what their authors found. This document says which one
to pick for what. Each row about another project is taken from that project's own README.

- **inkboard** is the one to pick when you want to hand a sketch to an AI chat from Windows without installing anything on the tablet.
- **goMarkableStream or reStream** suit you better when you want smooth live video of the screen.
- **pipes and paper enhanced** is tested on Linux and macOS, for live strokes there.

| Project | What you see | On the tablet | Getting a picture out |
|---|---|---|---|
| **inkboard** | live pen strokes, and the tablet's own screen after the pen lifts | nothing installed | Copy image to the clipboard, Save PNG, `inkboard snapshot` to a file |
| [pipes and paper enhanced](https://github.com/Pyrrhu5/pipes-and-paper-enhanced) | live pen strokes in a browser, on Linux and macOS | nothing installed | not described |
| [goMarkableStream](https://github.com/owulveryck/goMarkableStream) | a live stream of the screen in a browser | a server binary that runs on the tablet | not described |
| [reStream](https://github.com/rien/reStream) | live video of the screen in a window, recording, a virtual webcam | a small `restream` binary | video recording |
| [reSnap](https://github.com/cloudsftp/reSnap) | a screenshot on demand | nothing required. An `lz4` binary is optional | a file, or the clipboard |

The place in memory where inkboard reads the screen was first found by the communities around
[goMarkableStream](https://github.com/owulveryck/goMarkableStream/issues/140) and [reSnap](https://github.com/cloudsftp/reSnap/pull/27).
inkboard measured it on its own and shares no code with either project. Why it reads the screen that way is in
[ADR 0002](adr/0002-read-the-screen-from-xochitl-memory.md).
