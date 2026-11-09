How per-host settings work, why each part is built the way it is, and what each choice costs. For the file-by-file list see [Code changes](Code-Changes).

- **This branch:** commit [`0181d27b`](https://github.com/Arsoth/moonlight-qt/commit/0181d27b). Line links point there.
- **Base:** upstream `master` at [`4113dd26`](https://github.com/moonlight-stream/moonlight-qt/commit/4113dd26be0907f2edf1805c7b9fd23766e17161), 47 commits after v6.2.0. Where this page describes existing behaviour as "Moonlight 6.2.0", the [v6.2.0 release](https://github.com/moonlight-stream/moonlight-qt/releases/tag/v6.2.0) and `4113dd26` behave the same.

## Overview

```text
QSettings
├── width, fps, bitrate, …            global settings, unchanged format
└── hostsettings/<host UUID>/<key>    only the settings this host overrides

StreamingPreferences::get()                 global settings (QML singleton, as before)
StreamingPreferences::forHost(uuid)         effective settings of one host, read-only use
StreamingPreferences::createHostEditor(uuid) same, plus tracking of what the user changes
```

Effective value of a setting for a host: the host's stored value if it has one, otherwise the global value. Nothing else layers in (no per-app settings).

## 1. Storage: one group per host, only overridden keys

**Chosen:** `hostsettings/<uuid>/<key>` in Moonlight's existing QSettings, using the same keys and value types as the global settings ([`hostSettingsGroup()`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/settings/streamingpreferences.cpp#L112)).

**Why not:**
- *Full copy of the settings per host:* the host could never follow later global changes, and every global setting added in future would need a migration for each host.
- *A separate file:* QSettings already handles each platform (registry, plist, INI), portable mode and backups. A second file would duplicate that.
- *Keyed by name or address:* names can be renamed and addresses change between LAN and VPN. The UUID is what Moonlight already uses to identify a paired host.

**Limits:**
- Deleting a host in this build removes its group ([computermanager.cpp](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/backend/computermanager.cpp#L549)). Deleting it in stock Moonlight leaves the group behind; it's harmless but stays.
- Unpairing without deleting keeps the overrides, so they apply again after re-pairing.

## 2. Resolving settings: one lookup inside the existing `reload()`

**Chosen:** `reload()` reads every setting through a small `value()` lambda that checks the host group first and falls back to the global key ([L261](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/settings/streamingpreferences.cpp#L261)). Every existing `settings.value(SER_X, default)` line became `value(SER_X, default)`.

**Why:** all settings get inheritance from one place, with no per-setting code. Defaults, migrations (`defaultVer`, the old HEVC HDR value) and the bitrate default (which depends on resolution and FPS) keep working exactly as before, because they run on the resolved values.

**Why not a second pass that overlays host values afterwards:** that would need either a second list of all 38 settings or reflection that skips the existing default and migration logic.

**Cost:** 39 lines in `reload()` change only from `settings.value(` to `value(`. `git diff --word-diff` shows them as one-word changes.

## 3. Which settings can be overridden

**Chosen:** every setting except four app-wide ones: language, GUI display mode, PC discovery (mDNS) and blocked-connection detection ([`isAppWideKey()`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/settings/streamingpreferences.cpp#L62)). These four are read before any host is chosen, so a host value could never apply. On host pages their controls are disabled and keep editing the global settings.

**Why a short "exclude" list instead of a list of per-host settings:** a setting added later is per-host automatically.

**Limit:** a future setting that is read outside a stream must be added to this list, or users could set a host value that never applies. The comment on the function says so.

## 4. Detecting user changes without writing on page load

**Chosen:** a host editor remembers three things when it loads: the effective values (`m_LoadedValues`), the global values (`m_GlobalValues`), and which keys the host overrides (`m_OverriddenKeys`). For each setting, [`pendingHostOverrides()`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/settings/streamingpreferences.cpp#L191) decides:

| Setting since loading | Result |
|---|---|
| Changed, and differs from global | stored as an override |
| Changed, and equals global | override removed |
| Unchanged, was overridden | override kept |
| Unchanged, not overridden | nothing stored |

`save()` writes nothing at all if no value changed ([L493](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/settings/streamingpreferences.cpp#L493)).

**Why not "store everything that differs from global":** it would also store values the settings page adjusts while loading, and it would silently drop an override the moment the global value happened to match it.

**Why not change flags in setters:** the settings are plain `MEMBER` properties without setters. Adding 38 setters would be a much larger change.

**Limits:**
- An override equal to a newer global value stays until the user edits that setting or resets the host. This is deliberate: the user chose that value for that host.
- Because only changes count, a value that the page itself adjusts while loading is not saved. Two such adjustments were real bugs and are fixed (see 10).

## 5. One table for saving and naming settings

**Chosen:** in Moonlight 6.2.0, `save()` lists all 38 settings by hand. It now uses one table of storage key and property name ([`k_Settings`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/settings/streamingpreferences.cpp#L69)), read through Qt's property system. Enums are stored as integers as before; `packetSize` has no property and is listed separately.

**Why:** the settings page needs property names to show which settings a host overrides (bold text). Without the table, the key-to-name mapping would be a second hand-kept list.

**Checked:** a unit test asserts that saving the global settings writes exactly the same 39 keys as before, with enums as integers. It passes on Qt 6.12 and Qt 5.15.

**Limit:** a new setting missing from the table is not saved. The old `save()` had the same risk.

## 6. Editing a host: a separate object, not the global one

**Chosen:** a host page edits its own object from `createHostEditor()`. The global QML singleton always holds the global settings. In `SettingsView.qml`, controls for host-overridable settings bind to `prefs`, which is the singleton on the Default page and the editor on host pages ([L23](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/gui/SettingsView.qml#L23)).

**Initial implementation:** switched the global object to the selected host while Settings was open. It fell short because other code reads that object at the same time:
- gamepad navigation in Moonlight's own menus followed the selected host's A/B swap;
- leaving Settings and quickly reopening it could edit the wrong host or the global settings;
- switching back to the global settings on leaving relied on a QML signal (`StackView.onRemoved`) that may not exist on older Qt 5 versions.

A separate object removes all three, because the global object never changes scope.

**Cost:** 105 lines in `SettingsView.qml` change only from `StreamingPreferences.x` to `prefs.x`. App-wide settings, enums and `getDefaultBitrate()` still use `StreamingPreferences`.

## 7. Switching hosts recreates the page

**Chosen:** picking a host saves the current page, then replaces the page with a new one for that host ([`reloadSettings()`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/gui/SettingsView.qml#L40)).

**Why not update the controls in place:** the controls set their values when created, and many have change handlers that write settings. Updating them in place would run those handlers and look like user edits. Recreating reuses exactly the path used when Settings first opens.

**Notes:**
- The page scrolls to the top on a switch; the selector is at the top anyway.
- After a switch the host selector keeps focus, for keyboard and gamepad. The focus call is deferred because [main.qml](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/gui/main.qml#L121) focuses the new page after an immediate replace ([L118](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/gui/SettingsView.qml#L118)).
- Building the page refreshes the display list, which can draw frames before the page is initialized (seen on macOS). The page content stays transparent until StackView activates it, so the old page stays on screen until the new one is complete and they swap in one frame ([L106](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/gui/SettingsView.qml#L106)). Opacity is used, not `visible`, because some controls skip their setup while not visible.
- Whether the "Settings for" box shows is decided from the paired hosts read when the page is created, not from its list, which fills later. Otherwise the layout shifts after the first frame ([L155](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/gui/SettingsView.qml#L155)).

## 8. Streams and the command line

**Chosen:** a session builds its own `forHost(uuid)` object, owned by the session ([session.cpp](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/streaming/session.cpp#L569)). `moonlight stream` uses the host's settings by default; `--no-host-settings` uses the global ones, and other options apply on top either way ([startstream.cpp](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/cli/startstream.cpp#L109)).

**Why not overwrite the global settings while a stream starts:** it would leak into Settings and into anything that saves the global object.

**Side effect, a fix:** in Moonlight 6.2.0, ending a stream with "quit app" sets "quit app after" on the global object in memory, where a later visit to Settings could save it. It now only affects that stream's object.

**Limits:**
- A session reads saved settings, not unsaved ones. Settings saves when you leave it, so this doesn't happen in practice.
- Command-line options are parsed twice: once at startup (host, app, validation) and again once the host is known. Out-of-range warnings print twice.
- The command-line default (host settings) is an open question for maintainers.

## 9. The settings page

- **Host list:** paired hosts, plus offline hosts that were paired before (pinned certificate), via [`NvComputer::hasStreamingSettings()`](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/backend/nvcomputer.cpp). The same check controls the **Streaming Settings** entry in a host's context menu. The list is read when the page opens. Two hosts with the same name look the same.
- **Bold:** `overriddenSettings` lists the overridden property names and updates as you edit. Checkbox text or the title above a dropdown or slider turns bold. A dropdown's own value is not bolded, because that would bold its whole list too. Resolution and FPS share one title.
- **Reset to Defaults:** removes the host's group and recreates the page. It is disabled when the host overrides nothing. There is no confirmation dialog.
- **Long host names:** shortened with "…" in the dropdown (`TextMetrics`, because the Material style doesn't shorten the selected text).

## 10. Behaviour fixes found in review and testing

- **Bitrate slider:** in Moonlight 6.2.0 it saves on every value change, including when it clamps a saved value while loading, and turns auto-adjust off on any click. It now saves only when the user moves it to a different value ([L838](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/gui/SettingsView.qml#L852)). Otherwise just viewing a host could create a bitrate override.
- **Inherited bitrate limit:** a host could override the bitrate above 150 Mbps while inheriting a locked limit, then stream above what its slider showed. Loading now caps the bitrate to 150 Mbps when the effective limit is locked ([L362](https://github.com/Arsoth/moonlight-qt/blob/0181d27b/app/settings/streamingpreferences.cpp#L362)). The stored override is kept and applies again when the limit is unlocked. The 150 Mbps figure now appears in both C++ and QML, each with a comment pointing to the other.

Found in smoke testing, all in this branch's own page-switching code. Moonlight 6.2.0 does not switch pages this way and was not affected: on a normal open, the page finished building before its first frame in testing. Fixed in [`0181d27b`](https://github.com/Arsoth/moonlight-qt/commit/0181d27b).
- **Flash on switching hosts:** for 2–3 frames the half-built page was drawn over the old one, which doubled the borders, and the "Settings for" box was missing, so everything below it jumped up and back down. Fixed as described in 7.
- **Stray outline after switching:** Qt decided which control was under the mouse from the shifted layout, so a dropdown such as FPS showed a hover outline until the layout settled. Fixed by the same layout change.
- **Focus lost after switching:** the host selector was meant to keep focus but lost it to the page straight away. Fixed by deferring the focus call.

## Compatibility

- **Existing installs:** no migration. Global settings are stored exactly as before. Users who never pick a host see no difference, except the selector once a host is paired.
- **Downgrade:** stock Moonlight ignores the `hostsettings` group and never removes it. See [Rollback](Rollback).
- **Qt:** unit tests pass on Qt 6.12 and 5.15; the app was run on both on macOS. CI builds for Windows, macOS, Linux and Steam Link (Qt 5.14) pass. Qt 5.12–5.14 were not run.

## Open questions for maintainers

1. **Command-line default:** host settings, with `--no-host-settings` for global; or the reverse?
2. **Tests:** `tests/streamingpreferences` is a standalone qmake project, not in `moonlight-qt.pro` or CI. Wire it in, or leave it out?
3. **Splitting:** one PR, or storage and tests / sessions and command line / UI?
4. **App-wide settings:** is the list of four right?
5. **Reset:** is "Reset to Defaults" without confirmation acceptable?
6. **Translations:** new strings need an `lupdate` run.
