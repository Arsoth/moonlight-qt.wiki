Every file the pull request changes, what changed and why. 19 files, +1,099 / −196 lines, against upstream `4113dd26` (v6.2.0 + 47 commits), at commit [`0181d27b`](https://github.com/Arsoth/moonlight-qt/commit/0181d27b). Reasoning and trade-offs are on [Design](Design).

## Where the size comes from

| Part | Files | Lines added | Notes |
|---|---|---|---|
| Tests | 3 | 441 | standalone, not part of the app build |
| Settings logic | 2 | ~290 | 39 of these lines are the `settings.value` → `value` rename |
| Settings page | 1 | 288 | 105 of these are the `StreamingPreferences.x` → `prefs.x` rename; 30 are one-line bold markers |
| Everything else | 13 | ~80 | wiring: sessions, command line, host list, context menu |

Reviewing with `git diff --word-diff` turns both renames into one-word changes.

## Settings

**[`app/settings/streamingpreferences.h`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/settings/streamingpreferences.h)** (+37 / −1)
- `forHost(uuid, parent)`: effective settings of a host, for streams and the command line.
- `createHostEditor(uuid)`: the same, for the settings page; tracks changes. QML owns the result.
- `removeHostOverrides(uuid)`, `resetHostOverrides()`.
- `overriddenSettings` property and its change signal.
- Private: `serialize()`, `pendingHostOverrides()`, `m_HostUuid`, the three snapshots.

**[`app/settings/streamingpreferences.cpp`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/settings/streamingpreferences.cpp)** (+252 / −79)
- `isAppWideKey()`: the four settings a host can't override.
- `k_Settings`: storage key and property name for each setting.
- `reload()`: the host-first `value()` lookup; legacy fallbacks still read globally; bitrate cap when the limit is locked; snapshot after loading.
- `save()`: global path writes the same keys as before; host path writes the host group only if something changed.
- `serialize()` replaces the hand-written list in `save()`.
- `pendingHostOverrides()`, `overriddenSettings()`, `createHostEditor()`, `forHost()`, `removeHostOverrides()`, `resetHostOverrides()`.

## Settings page and host list

**[`app/gui/SettingsView.qml`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/gui/SettingsView.qml)** (+288 / −106)
- Page properties: `hostUuid`, `prefs`, `overriddenSettings`, `isHostSetting()`, `reloadSettings()`, `reloaded`.
- "Settings for" box: host dropdown (long names shortened), Reset to Defaults, explanation text.
- Saves go to `prefs` instead of the singleton.
- Switching hosts: content stays transparent until the new page is complete, the host box shows from the start, and focus stays on the host dropdown.
- App-wide controls disabled on host pages.
- `font.bold: isHostSetting(...)` on 30 controls or titles.
- Bitrate slider saves only on real user moves.
- Rename of host-overridable bindings to `prefs`.

**[`app/gui/PcView.qml`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/gui/PcView.qml)** (+5): "Streaming Settings" in a host's context menu, opening Settings with that host selected.

**[`app/gui/computermodel.h`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/gui/computermodel.h) / [`.cpp`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/gui/computermodel.cpp)** (+9 / −1): `uuid` and `hasStreamingSettings` roles for that menu entry.

**[`app/backend/nvcomputer.h`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/backend/nvcomputer.h) / [`.cpp`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/backend/nvcomputer.cpp)** (+11): `hasStreamingSettings()`, the one check for "paired, or offline and paired before".

**[`app/backend/computermanager.h`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/backend/computermanager.h) / [`.cpp`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/backend/computermanager.cpp)** (+24)
- `getPairedHosts()`: name and UUID of each host for the dropdown, sorted by name.
- Host deletion also removes that host's overrides.

## Streams and command line

**[`app/streaming/session.cpp`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/streaming/session.cpp)** (+2 / −1): without explicit settings, a session uses `forHost(computer->uuid)` instead of the global object.

**[`app/cli/commandlineparser.h`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/cli/commandlineparser.h) / [`.cpp`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/cli/commandlineparser.cpp)** (+17 / −1): `--host-settings` / `--no-host-settings` and help text.

**[`app/cli/startstream.h`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/cli/startstream.h) / [`.cpp`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/cli/startstream.cpp)** (+11 / −6): the launcher takes the host-or-global choice instead of a settings object, and applies the options once the host is found.

**[`app/main.cpp`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/main.cpp)** (+2 / −1): passes the choice to the launcher.

## Tests

**[`tests/streamingpreferences/`](https://github.com/Arsoth/moonlight-qt/tree/0181d27b/tests/streamingpreferences)** (+441): Qt Test project, 16 cases.
- `tst_streamingpreferences.cpp`: inheritance, override creation and removal, retained overrides, reset, host isolation, no writes without changes, app-wide exclusion, the inherited bitrate limit, saved-key compatibility, command-line selection, host deletion.
- `streamingpreferences.pro`: builds the test against the app's settings and command-line sources. Run with `qmake6 tests/streamingpreferences && make check`.
- `wmstubs.cpp`: stubs two window-system checks so the test needs no SDL or display.

The new code has full line and branch coverage. Not covered by unit tests: QML behaviour, sessions and the context-menu check, which were tested by hand (see [Test plan](Test-Plan)).
