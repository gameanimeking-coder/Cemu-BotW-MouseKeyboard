# Cemu Mouse & Keyboard Controls (QWERTY & Beginner-Friendly Edition)

Play **The Legend of Zelda: Breath of the Wild** on **Cemu** using only a **QWERTY keyboard and mouse**—with responsive camera movement, quick-select gear hotkeys, automatic cursor hiding, and an `F1` unlock toggle—without needing vJoy or a physical controller.

---

## Why This Is Its Own Repo (Not a Fork)

This project started as a fork of [gameanimeking-coder/CemuMouseKeyboardControlsEN](https://github.com/gameanimeking-coder/CemuMouseKeyboardControlsEN) (itself an English/QWERTY version of [gamersalpha/CemuMouseKeyboardControls](https://github.com/gamersalpha/CemuMouseKeyboardControls)). While tuning it to play properly with a mouse and keyboard, the script was rewritten so much that it no longer made sense as a fork:

* **The controls were redesigned around mouse + keyboard** instead of copying the Wii U GamePad one button at a time: separate **melee** and **bow** modes (`X`), right click to lock on or aim, left click to attack or shoot, a **menu mode** where the mouse buttons and scroll wheel switch tabs and categories, and **scroll-wheel quick-select** for weapons, bows, arrows and runes.
* **Bugs in the original setup were fixed:** random crouching (camera key also mapped to crouch), the bow cancelling itself (the script reacted to its own `1`/`2` key presses), `Q` quitting Cemu (the script held `Ctrl`, so Cemu saw Ctrl+Q), and an invisible or flickering mouse pointer across Windows after the script ended.
* **Cemu stability:** the cursor handling that preceded a Cemu crash (reloading every system cursor on each focus change) was removed, and the script now ignores Cemu's settings windows.

Almost none of the original script and README is left unchanged, so this edition lives in its own repo. Credit for the hook-free polling approach goes to the original projects (see **Credits**).

---

## Features & Improvements

* **Standard QWERTY (`WASD`) Layout:** Pre-configured for `W`, `A`, `S`, `D` movement right out of the box.
* **Melee & Bow Modes (`X` to switch):**
  * **Melee mode:** **Right Click (Hold)** locks on and raises your shield, **Left Click** attacks (hold to charge a spin attack).
  * **Bow mode:** **Right Click (Hold)** aims, **Left Click** shoots (hold to keep the arrow drawn, release to fire). Let go of right click without shooting to lower the bow.
  * There is no on-screen indicator: the mode only changes when you press `X`. If right click does the wrong thing, press `X` once.
* **`1` / `2` / `3` / `4` Quick-Select Keys** right above `WASD`, with the **scroll wheel** stepping through the list while you hold `1`, `2` or `3`. In bow mode, `1` and `2` aim for you and open the **Bow** and **Arrow** lists.
* **Menu Mode:** After opening the menu with `F` or the map with `Tab`, **Left / Right Click** switch to the previous / next tab and the **scroll wheel** moves between categories (weapons, bows, shields, armor...). `W/A/S/D` still move between slots.
* **`F1` Cursor Lock / Unlock Toggle:** Press `F1` at any time inside Cemu to unlock your mouse cursor and bring back the visible pointer for clicking Cemu's top menus.
* **Auto-Hide Cursor:** Automatically hides the Windows arrow while playing so it doesn't sit in the middle of your screen in windowed or fullscreen mode.
* **Game Window Only:** The script only acts while Cemu's game window is in front, so Cemu's own menus and dialogs (Input settings, Graphic packs, game list) are left alone.
* **Hook-Free:** Reads keys and mouse buttons by polling (60Hz) and the scroll wheel through Windows Raw Input, instead of global keyboard/mouse hooks, which crashed Cemu in older scripts.
* **No Cemu Shortcut Clashes:** The script never holds `Ctrl` or `Alt` (holding `Ctrl` while pressing `Q` used to send Cemu's Ctrl+Q *Quit*), and the keys it sends to Cemu (`K`, `J`, `L`, ...) are never keys it also reads.

---

## Step-by-Step Setup Guide

### Step 1: Install AutoHotkey v2
1. Download and install **AutoHotkey v2** from [autohotkey.com](https://www.autohotkey.com/download/). *(Make sure it is **v2.0+**, not v1.1).*

### Step 2: Load the Controller Profile in Cemu
1. Find Cemu's **`controllerProfiles`** folder:
   * Standard install: `%APPDATA%\Cemu\controllerProfiles` (paste this into the File Explorer address bar).
   * Portable install: the `portable\controllerProfiles` folder next to `Cemu.exe`.
2. Copy **`BotW_QWERTY_MouseKeyboard.xml`** into that folder.
3. *(The script ignores Cemu's settings windows, so it is fine if it is already running.)*
4. Open **Cemu** and go to **Options > Input settings** in the top menu bar.
5. Under **Controller 1**, set:
   * **Emulated controller:** `Wii U GamePad`
   * **Controller:** `Keyboard [Keyboard]`
6. Open the **Profile** dropdown at the top, select **`BotW_QWERTY_MouseKeyboard`**, and click **Load**.
7. Close the Input settings window.

### Step 3: Launch the Game & Activate the Script
1. Launch **The Legend of Zelda: Breath of the Wild** in Cemu.
2. Press **`Alt + Tab`** (or the **Windows key**) to switch back to your folder.
3. Double-click **`MouseToKey_Cemu_QWERTY.ahk`** to start the script.
4. Click back into the Cemu game window. Your cursor will lock and disappear automatically so you can look around with your mouse.

### Step 4: Increase In-Game Camera Speed
Because Cemu's keyboard controller profile translates mouse movement into digital stick inputs, camera turning speed is controlled directly inside the game:
1. In-game, press **`F`** to open your menu.
2. Go to **System > Options**.
3. Set **Camera Sensitivity** to **Fast** or **Very Fast**.

---

## Complete Control Layout

### Mouse & Camera Controls
| Input | GamePad Equivalent | In-Game Action |
| :--- | :--- | :--- |
| **Mouse Move** | Right Stick | Rotate camera & move through quick-select menus |
| **Left Click** (melee mode) | `Y` Button | Attack (hold to charge a spin attack) |
| **Right Click (Hold)** (melee mode) | `ZL` Trigger | Lock on / raise shield |
| **Right Click (Hold)** (bow mode) | `ZR` Trigger | Draw & aim bow (let go without shooting = lower the bow) |
| **Left Click** (bow mode, while aiming) | `ZR` release | Hold to keep the arrow drawn, release to shoot |
| **Left / Right Click** (in menus) | `L` / `R` Bumper | Previous / next tab |
| **Middle Click** | `L` Bumper | Use Sheikah Slate rune (Magnesis, Bombs, etc.) |
| **Scroll Wheel** (holding `1`/`2`/`3`) | Right Stick left/right | Previous / next item in the quick-select list |
| **Scroll Wheel** (in menus) | Right Stick left/right | Previous (up) / next (down) category, e.g. weapons → bows → shields → armor |
| **`F1` Key** | *Script Toggle* | **Lock / Unlock mouse cursor** for Cemu menus |

> Behind the scenes the script sends **`K`** (ZR), **`J`** (L) and **`Q`** (ZL) for the mouse buttons. They are kept away from `1`–`4` so the bow and runes don't also trigger quick-select.

### Keyboard Controls (QWERTY)
| Key | GamePad Equivalent | In-Game Action |
| :--- | :--- | :--- |
| **`W` / `A` / `S` / `D`** | Left Stick | Move Link |
| **`Space`** | `X` Button | Jump / Open Paraglider |
| **`Left Shift`** | `B` Button | Sprint / Put away weapon / Cancel in menus |
| **`E`** | `A` Button | Interact / Pick up / Talk / Confirm in menus |
| **`X`** | *Script Toggle* | Switch **melee mode** / **bow mode** |
| **`Q`** | `ZL` Trigger | Lock on / raise shield (same as right click in melee mode) |
| **`R`** | `R` Bumper | Throw weapon |
| **`1` (Hold + Mouse or Scroll)** | D-Pad Right | Quick-select **Melee Weapons** (bow mode: **Bows**) |
| **`2` (Hold + Mouse or Scroll)** | D-Pad Left | Quick-select **Shields** (bow mode: **Arrow Types**) |
| **`3` (Hold + Mouse or Scroll)** | D-Pad Up | Quick-select **Sheikah Slate Runes** |
| **`4`** | D-Pad Down | **Whistle** / Call horse |
| **`F`** | `+` (Plus) | Open Inventory & System menu |
| **`Tab`** | `-` (Minus) | Open / Close Sheikah Slate Map |
| **`V`** | Left Stick Click | Crouch / Sneak |
| **`Z`** | Right Stick Click | Sheikah Scope / Binoculars |
| **`PgUp` / `PgDn`** | D-Pad Up / Down | Zoom in / out with Sheikah Slate scope |

> *Breath of the Wild* only lists bows and arrow types while you are aiming, which is why `1`/`2` aim for you in bow mode. If `2` or `3` show nothing, you have no shields or runes yet.

--- | :--- | :--- |
| **`W` / `A` / `S` / `D`** | Left Stick | Move Link |
| **`Space`** | `X` Button | Jump / Open Paraglider |
| **`Left Shift`** | `B` Button | Sprint / Put away weapon / Cancel in menus |
| **`E`** | `A` Button | Interact / Pick up / Talk / Confirm in menus |
| **`Q`** | `ZL` Trigger | Raise shield / Target lock-on |
| **`R`** | `R` Bumper | Throw weapon |
| **`1` (Hold + Move Mouse)** | D-Pad Right | Quick-select **Melee Weapons** (or **Bows** while aiming) |
| **`2` (Hold + Move Mouse)** | D-Pad Left | Quick-select **Shields** (or **Arrow Types** while aiming) |
| **`3` (Hold + Move Mouse)** | D-Pad Up | Quick-select **Sheikah Slate Runes** |
| **`4`** | D-Pad Down | **Whistle** / Call horse |
| **`F`** | `+` (Plus) | Open Inventory & System menu |
| **`Tab`** | `-` (Minus) | Open / Close Sheikah Slate Map |
| **`V`** | Left Stick Click | Crouch / Sneak |
| **`PgUp` / `PgDn`** | D-Pad Up / Down | Zoom in / out with Sheikah Slate scope |

---

## Troubleshooting

* **How do I click Cemu's top menu bar (`File`, `Options`, etc.)?**
  Press **`F1`** once. Your mouse cursor will unlock and reappear so you can use menus normally. Press **`F1`** again when you return to the game.
* **How do I navigate Breath of the Wild's inventory and map?**
  *Breath of the Wild* does not support a mouse cursor inside its inventory or map screens. Use **`W/A/S/D`** (or the **Arrow keys**) to highlight items, **`E`** to select, and **`Left Shift`** to go back.
* **Left/right click switch tabs in the game / attack in a menu.**
  The script tracks menus by the keys that open and close them (`F`, `Tab`, `Shift`). If it gets out of step, press `Shift`: it closes any open game menu and resets the script to game mode.
* **How do I close the script?**
  Right-click the green **`H`** (AutoHotkey) icon in your Windows system tray (bottom-right near the clock) and select **Exit**. This restores your mouse pointer.
* **My mouse pointer is invisible or flickers outside the game.**
  This happens if the script was ended from Task Manager or crashed while the pointer was hidden. Start the script again (it repairs the pointer on startup) and exit it from the tray icon, or go to **Settings > Accessibility > Mouse pointer and touch**, change the pointer style and change it back.

---

## Files Included

* **`BotW_QWERTY_MouseKeyboard.xml`** — Pre-configured QWERTY keyboard profile for Cemu (place inside `Cemu/controllerProfiles/`).
* **`MouseToKey_Cemu_QWERTY.ahk`** — AutoHotkey v2 script: mouse camera, melee/bow modes, menu mode, scroll-wheel quick-select, `F1` toggle and auto-hide cursor.
* **`README.md`** — Setup and control reference guide.

---

## Credits

* Based on the hook-free AutoHotkey v2 polling architecture from [gamersalpha/CemuMouseKeyboardControls](https://github.com/gamersalpha/CemuMouseKeyboardControls).
* QWERTY layout, melee/bow and menu modes, scroll-wheel quick-select, and the cursor and Cemu-quit fixes added in this edition.
