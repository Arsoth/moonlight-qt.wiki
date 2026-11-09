Get the newest builds from the **[download page](https://github.com/Arsoth/moonlight-qt/releases/tag/per-host-settings-latest)**. It always has the latest build of the `per-host-settings` branch and shows its commit at the top. Note that commit for your [report](Reporting).

- macOS: `Moonlight-macOS.dmg`
- Windows 10 and Windows 11: `Moonlight-Windows-x64.zip` (Windows on ARM: `Moonlight-Windows-arm64.zip`)
- CachyOS: `Moonlight-Linux-x86_64.AppImage`
- Steam Deck: `Moonlight-SteamDeck-Linux.flatpak`, replacing the Flathub Moonlight (see [Install](Install#steam-deck))

These are unsigned test builds, not an official Moonlight release.

## 1. Back up your settings

Quit Moonlight completely first.

| Platform | Back up | Restore |
|---|---|---|
| macOS | `defaults export com.moonlight-stream.Moonlight ~/Desktop/moonlight-backup.plist` | `defaults import com.moonlight-stream.Moonlight ~/Desktop/moonlight-backup.plist` |
| Windows (cmd) | `reg export "HKCU\Software\Moonlight Game Streaming Project" "%USERPROFILE%\Desktop\moonlight-backup.reg"` | `reg delete "HKCU\Software\Moonlight Game Streaming Project" /f` then `reg import "%USERPROFILE%\Desktop\moonlight-backup.reg"` |
| CachyOS | `cp ~/.config/"Moonlight Game Streaming Project"/Moonlight.conf ~/moonlight-backup.conf` | `cp ~/moonlight-backup.conf ~/.config/"Moonlight Game Streaming Project"/Moonlight.conf` |
| Steam Deck (Flatpak) | `cp -r ~/.var/app/com.moonlight_stream.Moonlight ~/moonlight-backup` | `rm -rf ~/.var/app/com.moonlight_stream.Moonlight && cp -r ~/moonlight-backup ~/.var/app/com.moonlight_stream.Moonlight` |

Notes:

- On CachyOS, the backup command fails if the file doesn't exist. That's fine: it means Moonlight has never run there from an AppImage or a native package.
- On Steam Deck, the test Flatpak replaces the Flathub Moonlight and keeps its settings and paired hosts, so nothing needs pairing again.

## 2. Install and launch

### macOS

1. Open the DMG and drag Moonlight to a test folder such as `~/MoonlightTest/`. Don't replace `/Applications/Moonlight.app`.
2. The first launch is blocked because the build is unsigned. Right-click the app, choose Open, then Open again.
3. If it is still blocked, go to System Settings → Privacy & Security, click "Open Anyway", and launch again.

### Windows 10 and 11

1. Extract `Moonlight-Windows-x64.zip` to, for example, `C:\MoonlightTest\`. Keep all the files together.
2. Run `Moonlight-Windows-x64\Moonlight.exe`. On the SmartScreen warning, choose "More info", then "Run anyway".
3. Leave `portable.dat.inactive` as it is. These tests need the normal settings location so that the rollback test works.

### CachyOS

1. Run `chmod +x Moonlight-Linux-x86_64.AppImage`.
2. Run `./Moonlight-Linux-x86_64.AppImage`.
3. If it says FUSE is missing, run `sudo pacman -S fuse2` and try again.

### Steam Deck

The test Flatpak replaces the Flathub Moonlight under the same app ID, so it keeps the Deck's paired hosts and settings. It uses Flathub's KDE runtime, which is already installed if Moonlight is. If it isn't, `flatpak` downloads it from Flathub during the install.

1. In desktop mode, back up the settings first ([step 1](#1-back-up-your-settings)), then download `Moonlight-SteamDeck-Linux.flatpak` on the Deck and open Konsole in that folder.
2. Install it over the Flathub Moonlight:
   `flatpak install --user --reinstall ./Moonlight-SteamDeck-Linux.flatpak`
   If it says the app is installed system-wide, run it again without `--user`.
3. Check it: `flatpak info com.moonlight_stream.Moonlight` should show an Origin other than `flathub`.
4. Launch Moonlight the usual way, from desktop mode or from Game Mode. Existing Steam shortcuts to Moonlight keep working.
5. To go back to the stock Flathub Moonlight at any time:
   `flatpak install --user --reinstall flathub com.moonlight_stream.Moonlight`
   (again without `--user` if Moonlight was installed system-wide). Settings and paired hosts are kept.

## 3. See what is stored

The test plan asks you to "run the check" after some steps. Host overrides are stored by the host's ID (a long code), not by its name.

| Platform | Command |
|---|---|
| macOS | `defaults read com.moonlight-stream.Moonlight \| grep -i hostsettings` |
| Windows | `reg query "HKCU\Software\Moonlight Game Streaming Project\Moonlight\hostsettings" /s` |
| CachyOS | `sed -n '/^\[hostsettings\]/,/^\[/p' ~/.config/"Moonlight Game Streaming Project"/Moonlight.conf` |
| Steam Deck | `sed -n '/^\[hostsettings\]/,/^\[/p' ~/.var/app/com.moonlight_stream.Moonlight/config/"Moonlight Game Streaming Project"/Moonlight.conf` |

The result is "nothing" in each of these cases:

- **macOS:** no output.
- **Windows:** "The system was unable to find the specified registry key".
- **Linux:** no output.

Next: the [Test plan](Test-Plan).
