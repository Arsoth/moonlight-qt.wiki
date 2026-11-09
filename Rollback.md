This checks that removing the test build is safe. Stock Moonlight ignores the host settings it doesn't know about, never deletes them, and keeps using the global settings for every host. The one exception: deleting a host while running stock leaves that host's saved overrides behind. They're harmless.

1. Install the latest official Moonlight from https://github.com/moonlight-stream/moonlight-qt/releases. Use the DMG on macOS, the installer or portable zip on Windows, and the AppImage on CachyOS. On Steam Deck, reinstall it from Flathub: `flatpak install --user --reinstall flathub com.moonlight_stream.Moonlight` (without `--user` if it was system-wide).
2. Start stock Moonlight. **Expected:**
   - The same hosts, all still paired.
   - Settings shows the global values from T2.
   - There is no "Settings for" box.
3. Stream Host W. **Expected:** **1080p at 60 FPS**, because stock Moonlight uses the global settings for every host.
4. In stock Settings, change one setting (for example FPS to 30), go back, then set it back to 60.
5. Run the [check](Install#3-see-what-is-stored). **Expected:** Host W's and Host L's overrides are still there.
6. Quit stock Moonlight and start the test build again (on Steam Deck, install the test Flatpak again as in [Install](Install#steam-deck)). **Expected:**
   - Host W and Host L still have their settings and bold marks.
   - Streams use them again (as in [T11](Test-Plan#t11-host-w-uses-its-own-settings)).
7. 📸 Optional: stock Moonlight's Settings after the downgrade.

When you're done, restore your [backup](Install#1-back-up-your-settings) if you want your original settings back.

Next: [Report your results](Reporting).
