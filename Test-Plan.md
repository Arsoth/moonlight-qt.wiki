Before you start, [install the build and back up your settings](Install).

You need at least two paired hosts. These steps call them:

- **Host W:** your Windows host (Apollo)
- **Host L:** your Linux host (Sunshine)

Use your own host names wherever these appear. Every streaming test uses the **Desktop** app. If a host has no app called Desktop, use any app it has, and use that name in the command-line tests too.

Do the tests in order: later tests use the hosts set up in T4 and T5. Tests marked 📸 need a screenshot for the report.

## 1. Settings screen

### T1 First look (existing behavior)

1. Open Settings with the gear icon.
2. **Expected:**
   - The "Settings for" box shows **Default (Global)**.
   - Under it: "Used for every host, unless changed for that host."
   - There is no Reset button.
   - No text is bold.
   - All other settings look and behave as in stock Moonlight.
3. 📸 Default (Global) page.

### T2 Set the global settings

Stay on **Default (Global)** and set:

- Resolution: **1080p**
- FPS: **60 FPS**
- Video bitrate: click **Use Default** if it is shown
- Display mode: **Borderless windowed**
- **V-Sync:** on
- **Optimize mouse for remote desktop instead of games:** off
- **Capture system keyboard shortcuts:** off
- **Enable YUV 4:4:4:** off (in Advanced Settings)
- **Show performance stats while streaming:** on (Advanced Settings). You need the stats to check the streaming tests.

Then go back to the computer list (← arrow) and run the [check](Install#3-see-what-is-stored). **Expected:** nothing.

### T3 Selecting a host writes nothing

1. Open Settings.
2. In **Settings for**, pick **Host W**, then **Host L**, then **Host W** again.
3. **Expected:**
   - Each time, the page redraws with the global values.
   - Nothing is bold.
   - **Reset to Defaults** sits at the right of the dropdown and is greyed out.
   - The text reads "Changes apply only to this host. Settings in bold are set for this host, the others follow Default (Global)."
4. Go back (←) and run the [check](Install#3-see-what-is-stored). **Expected:** nothing.

### T4 Set up Host W

Open Settings, select **Host W**, and change:

- Resolution: **1440p**
- FPS: **120 FPS**. If 120 isn't listed, use Custom and enter 120.
- Display mode: **Windowed**. The windowed and borderless modes look different, so you can see which one a stream uses.
- **Enable YUV 4:4:4:** on (Advanced Settings)

**Expected:**

- Each changed setting's text turns **bold** right away: "Resolution and FPS", "Display mode", "Enable YUV 4:4:4".
- "Video bitrate" turns bold too, because changing the resolution adjusts the bitrate automatically.
- **Reset to Defaults** becomes clickable.
- The app-wide settings are greyed out and can't be changed:
  - Language
  - GUI display mode
  - Automatically find PCs on the local network
  - Automatically detect blocked connections

📸 Host W page showing the bold settings and the greyed app-wide settings.

### T5 Set up Host L

Switch **Settings for** to **Host L** and change:

- **Optimize mouse for remote desktop instead of games:** on
- **Capture system keyboard shortcuts:** on, set to **always**
- Video bitrate: drag the slider to about **50 Mbps**

**Expected:**

- Only those three settings are bold.
- The resolution is 1080p and the FPS is 60, both inherited and not bold.

### T6 The hosts stay separate

1. Switch to **Host W**. **Expected:** the T4 values, still bold. The page swaps in one step: no flicker, no boxes jumping, no outline left on another dropdown.
2. Switch to **Default (Global)**. **Expected:** the T2 values. Nothing bold, no Reset button.
3. Go back (←) and run the [check](Install#3-see-what-is-stored). **Expected:** two host IDs:
   - Host W: `width`, `height`, `fps`, `bitrate`, `windowmode`, `yuv444`. Depending on the FPS you chose there may also be `autoadjustbitrate`.
   - Host L: `mouseacceleration`, `capturesyskeys`, `bitrate`, `autoadjustbitrate`.

📸 The command output (you can blur the host IDs).

### T7 Setting a value back to the global value removes it

1. On **Host L**, turn **Optimize mouse for remote desktop instead of games** off again.
2. **Expected:** that setting is no longer bold.
3. Go back and run the [check](Install#3-see-what-is-stored). **Expected:** `mouseacceleration` is gone from Host L.
4. Turn it back **on** for Host L. You need it for T13.

### T8 Inheritance follows global changes

1. On **Default (Global)**, change Display mode to **Fullscreen**. Go back.
2. Open Settings → **Host L**. **Expected:** Display mode shows **Fullscreen**, not bold (inherited).
3. Open Settings → **Host W**. **Expected:** Display mode is still **Windowed**, and bold.
4. Set Default (Global) back to **Borderless windowed**.

### T9 Restart keeps everything

1. Quit Moonlight completely: Cmd+Q on macOS, close the window on Windows and Linux.
2. Start it again.
3. Check Settings for Host W and Host L. **Expected:** the same values and the same bold settings as before.

### T10 Long host names

1. In the computer list, right-click a host, choose Rename, and give it a very long name, e.g. `Windows Apollo Gaming Rig In The Living Room Upstairs`.
2. Open Settings. **Expected:**
   - The name is cut off with "…" in the dropdown.
   - The Reset button doesn't move.
   - In the open list, long names are also cut off.
   - The host's settings are unchanged, because a rename keeps the host ID.
3. 📸 Long name in the dropdown.

### T17 Open a host's settings from the computer list

1. In the computer list, right-click **Host W** (or press X on it with a controller) and choose **Streaming Settings**.
2. **Expected:** Settings opens with **Host W** already selected and its bold settings shown.
3. Go back (←). **Expected:** the computer list. Opening Settings with the gear icon shows **Default (Global)** again.
4. Right-click a host that isn't paired, if you have one. **Expected:** no **Streaming Settings** entry.
5. 📸 The context menu with **Streaming Settings**.

### T18 Bitrate limit is inherited

1. On **Default (Global)**, tick **Unlock bitrate limit (Experimental)** (Advanced Settings). Go back.
2. On **Host W**, drag Video bitrate to about **300 Mbps**. **Expected:** bold.
3. On **Default (Global)**, untick **Unlock bitrate limit**. Go back.
4. Open **Host W**. **Expected:** Video bitrate shows **150 Mbps**, the slider's maximum.
5. Run the [check](Install#3-see-what-is-stored). **Expected:** Host W's `bitrate` is still about `300000`. Viewing the page didn't overwrite it.
6. On **Default (Global)**, tick **Unlock bitrate limit** again. Open **Host W**. **Expected:** **300 Mbps** again.
7. Untick **Unlock bitrate limit** on Default (Global) to finish.


## 2. Streams use the right settings

Use the performance stats you turned on in T2. They show "Video stream: WIDTHxHEIGHT FPS (Codec: …)" and "Bitrate". The stats can also be toggled with Ctrl+Alt+Shift+S, or Back+LB+RB+X on a controller.

To end a stream:

- Keyboard: Ctrl+Alt+Shift+Q
- Controller: hold Back+LB+RB+Start

### T11 Host W uses its own settings

1. Open Settings and select **Host L** (so Settings was last showing a different host), then go back.
2. Start **Desktop** on **Host W**.
3. **Expected:**
   - The stats show **2560x1440** and about **120 FPS**.
   - The codec name ends in **4:4:4**, unless the host or this computer can't do 4:4:4. In that case Moonlight shows a warning, which is fine.
   - The stream opens in a **window**, not fullscreen.
4. 📸 Stream with the stats visible.

### T12 Host L uses its own settings

1. Start **Desktop** on **Host L**.
2. **Expected:**
   - The stats show **1920x1080** and about **60 FPS**.
   - The codec name has no 4:4:4.
   - The stream opens **borderless**, which is the global setting.
3. 📸 Stream with the stats visible.

### T13 Input settings are per host

**On Host L:**

1. The mouse cursor is not captured. You can move it out of the stream window freely, because Host L has "Optimize mouse for remote desktop" on.
2. In the stream, press **Cmd+Tab** (macOS) or **Alt+Tab** (Windows and Linux). **Expected:** the **host** switches windows, not your computer, because "always" captures system shortcuts.

**On Host W:**

1. Clicking in the stream captures the mouse (the cursor is locked in).
2. Press Cmd+Tab or Alt+Tab. **Expected:** **your computer** switches windows.

### T14 Opening Settings after a stream writes nothing

1. After ending a stream, open Settings, switch between hosts, and go back.
2. Run the [check](Install#3-see-what-is-stored). **Expected:** the same as in T6, with nothing new.

### T15 Command line

Replace the paths and names with yours, and quote names that contain spaces.

| Platform | Command |
|---|---|
| macOS | `~/MoonlightTest/Moonlight.app/Contents/MacOS/Moonlight stream "Host W" "Desktop"` |
| Windows | `C:\MoonlightTest\Moonlight-Windows-x64\Moonlight.exe stream "Host W" "Desktop"` |
| Linux | `./Moonlight-Linux-x86_64.AppImage stream "Host W" "Desktop"` |

1. Run it plain. **Expected:** 1440p and 120 FPS (Host W's settings).
2. Run it again with `--no-host-settings` right after `stream`, e.g. `... stream --no-host-settings "Host W" "Desktop"`. **Expected:** 1080p and 60 FPS (global).
3. Run it again with `--fps 30` in the same place instead. **Expected:** 1440p at 30 FPS.
4. Open Settings afterwards. **Expected:** nothing changed. Command-line options are never saved.

### T16 Reset to Defaults

1. Open Settings → **Host W**. Click **Reset to Defaults**.
2. **Expected:**
   - The page redraws with the global values right away.
   - Nothing is bold, and the button is greyed out.
   - Host L is untouched.
3. Run the [check](Install#3-see-what-is-stored). **Expected:** Host W's ID is gone, and Host L's is still there.
4. Stream Host W. **Expected:** 1920x1080 at 60 FPS.
5. 📸 Host W page after the reset.

Then set Host W up again as in T4, for the gamepad and rollback tests.

---

## Next

- [Gamepad tests](Gamepad-Tests) (G1–G5)
- [Rollback to stock Moonlight](Rollback)
- [Report your results](Reporting)
