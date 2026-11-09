# Per-host streaming settings for Moonlight

This fork adds per-host streaming settings to [Moonlight](https://github.com/moonlight-stream/moonlight-qt), to be proposed upstream. Please help test it.

## What it does

- Settings gets a **Settings for** dropdown: **Default (Global)** or any paired host.
- Change any streaming setting for one host. Everything you don't change follows Default (Global), including later changes to it.
- Settings a host overrides are shown in **bold**. **Reset to Defaults** clears them.
- Right-click a host and choose **Streaming Settings** to open its settings directly.
- Streams use the right host's settings automatically, from the GUI and from `moonlight stream` (add `--no-host-settings` to use the global ones).
- Nothing changes for anyone who doesn't use it.

## How to help

1. **[Download](https://github.com/Arsoth/moonlight-qt/releases/tag/per-host-settings-latest)** the newest build. It updates automatically with every change.
2. **[Install it](Install)** and back up your settings.
3. Work through the **[Test plan](Test-Plan)**, the **[Gamepad tests](Gamepad-Tests)** if you have a controller, and the **[Rollback](Rollback)** check.
4. **[Report your results](Reporting)**: one test report per platform, plus an issue for anything that's wrong.

Platforms we want covered: macOS, Windows 10, Windows 11, CachyOS (or other Linux), and Steam Deck.

## For reviewers

- [Design and trade-offs](Design): how it works, why, and the limits of each choice.
- [Code changes](Code-Changes): every changed file and what it does.
