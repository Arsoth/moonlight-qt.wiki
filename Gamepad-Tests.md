Uses Host W and Host L as set up in the [Test plan](Test-Plan). Any controller works; these steps assume an Xbox One controller over Bluetooth.

## Pairing

Only Xbox One controllers with a plastic piece around the Xbox button that matches the front (model 1708 and later) have Bluetooth.

1. Hold the small pairing button on top of the controller until the Xbox logo flashes fast.
2. Pair it from the computer:
   - macOS: System Settings → Bluetooth
   - Windows: Settings → Bluetooth & devices → Add device → Bluetooth
   - CachyOS: your desktop's Bluetooth settings
3. If pairing fails on Windows, update the controller first with the Xbox Accessories app over USB.
4. On Steam Deck, use the built-in controls with Moonlight launched from **Game Mode**. In desktop mode, Steam turns the controls into a mouse and keyboard, so the UI tests don't apply there.

## How the controller works in Settings

- **D-pad down / up:** move to the next / previous setting.
- **A:** toggles a checkbox, presses a button, or opens a dropdown. In an open dropdown, the D-pad moves and A picks.
- **B:** closes a dropdown or goes back.
- **D-pad left / right on a dropdown:** changes the value straight away.
- **Y or Start on the computer list:** opens Settings.

## G1 Starting point

1. Use only the controller and open Settings (Y on the computer list).
2. **Expected:** the Resolution dropdown is highlighted, as in stock Moonlight.
3. Press D-pad up. **Expected:** the **Settings for** dropdown is highlighted.

## G2 Switching hosts

1. On **Settings for**, press A, move to Host W, and press A.
2. **Expected:**
   - The page redraws for Host W.
   - The **Settings for** dropdown is still highlighted, so you can keep going.
   - The menu stays fully usable with the D-pad.

## G3 Quick switching

1. On **Settings for**, tap D-pad left and right several times quickly. Each tap switches the host.
2. **Expected:**
   - No freeze, and focus stays on the dropdown.
   - Going back and running the [check](Install#3-see-what-is-stored) shows nothing new.

## G4 Reset with the controller

1. On a host page that has bold settings, press D-pad down once from **Settings for**. **Reset to Defaults** is highlighted.
2. Press A. **Expected:** as in T16, and focus returns to **Settings for**.
3. Set the host up again afterwards.

## G5 Swap A/B only affects the chosen host's streams

1. On **Host L**, turn on **Swap A/B and X/Y gamepad buttons** (Gamepad Settings).
2. **Expected:** in the Settings menu, A still selects and B still goes back. The swap applies to streams, not to Moonlight's own menus.
3. Stream Host L and check the buttons on the host, e.g. in a browser at gamepadtester.com. **Expected:** A and B are swapped.
4. Stream Host W. **Expected:** A and B are not swapped.
5. Turn the swap back off for Host L.

Next: [Rollback to stock Moonlight](Rollback).
