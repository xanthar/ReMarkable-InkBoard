# Contributing

Contributions are welcome: reports of faults, measurements from other tablets and firmware versions, corrections to the documents, and code.

## What is welcome

- **Reports from other setups.** Live use on Linux and macOS has not been tried, and neither has a reMarkable 1 or a reMarkable Paper Pro.
- **A new firmware version for the Screen view.** Measure it as [D7 in the runbook](docs/operations/device-setup.md#d7-measure-the-screen-offset-and-the-menu) says, and tell which tablet and firmware you measured on.
- **Corrections,** also to the documents.
- **Ask first:** what waits for the owner in [ROADMAP.md](ROADMAP.md), also a fault.
- **Ask first:** a new feature that the roadmap does not name as ready to start, and a change that breaks one of the
  [rules that always hold](docs/architecture.md#rules-that-always-hold). Open an issue for it.

What we have said no to is under "Not planned" in [ROADMAP.md](ROADMAP.md#not-planned), with the reasons.

## Reporting a fault

Open an issue with the template for a bug. It asks for the version of inkboard, Windows, the tablet's firmware, the link and the browser, what you did, the text of the status chip, and the lines that `serve` printed. The log
never holds handwriting, but it can hold your network addresses: replace them first. A security problem is not reported in an issue: see [SECURITY.md](SECURITY.md).

## Sending a change

How to set up and which checks must pass is under [Commands](AGENTS.md#commands), and what to follow is under
[Rules](AGENTS.md#rules). They are the same for people and agents.

1. Make a branch from `main`, with one change.
2. Run the checks. CI runs the same ones, and the tests on Windows and Linux.
3. Open a pull request that says what is different and why. CI must be green, and the owner merges it.

## Code of conduct and license

By taking part you agree to the [code of conduct](CODE_OF_CONDUCT.md). Your contributions are given under the [MIT License](LICENSE).
