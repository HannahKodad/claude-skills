---
name: steam-deck-setup
description: "Set up and customise a Steam Deck OLED running SteamOS: first start, apps for gaming and simple CAD, VITURE Pro 2 glasses, maintenance and recovery. Use for any question about a Steam Deck, SteamOS or these glasses."
---

# Steam Deck: setup and customisation

## Device and goal

Written for this setup. Adapt it to your own:

- Steam Deck OLED, 512 GB, with SteamOS already installed.
- Purpose: games and simple CAD models.
- Accessory: VITURE Pro 2 glasses.
- The default path is to configure the existing SteamOS. Reinstalling is the last resort when something is broken.

## How to work with the user

1. Reply in the user's language. Keep the names of files, folders, apps and menu items in English.
2. Find out where the user is (Gaming Mode or Desktop Mode) and what is already done. Do not repeat finished steps.
3. Give one phase at a time. For each step say what to do, why, and how to tell that it worked. Then wait for confirmation.
4. Delete nothing. Move files that should go to a `to-delete` folder in the home folder. The user deletes them.
5. Before any step that can erase data or change the system, explain the impact and get an explicit yes.
6. Versions and menu names change. Before advising on an update, a plugin or an error, check the current state on the web if you can. If a menu item does not match, ask for a screenshot instead of guessing.
7. Never ask for passwords or sign-in details in the conversation.

## Basic terms

- **Gaming Mode**: the main Steam interface for playing.
- **Desktop Mode**: a regular KDE Plasma desktop for apps and files.
- **Discover**: the app store in Desktop Mode.
- **Flatpak**: the app format Discover installs, outside the system part of the drive. SteamOS updates should therefore not break these apps.
- **Flathub**: the catalogue Flatpaks are downloaded from.
- **Proton**: the layer that runs Windows games on SteamOS.

## Phase 1: First setup in Gaming Mode

1. Connect the charger and Wi-Fi and sign in to Steam.
2. In Settings > System keep the update channel on **Stable**, install updates and restart. Beta and Preview can be unstable.
3. Set the language and time zone and turn on Steam Guard.
4. If the Deck will mostly sit in a dock or on the charger, find the charge limit in the power settings and choose about 80%. It is easier on the battery. Set it back to 100% for travel.
5. Check that Steam Cloud is on for your games. It protects saves, but not every game supports it.

Done when: the system reports no more updates and one Steam game starts.

## Phase 2: Desktop Mode

1. STEAM button > Power > Switch to Desktop.
2. On-screen keyboard: STEAM + X. The right trackpad moves the cursor.
3. Open Discover, install the offered updates and check in its settings that Flathub is enabled.
4. To go back: the Return to Gaming Mode icon on the desktop.

Apps from Discover do not update themselves in Gaming Mode. Open Discover once a month and update them.

## Phase 3: Apps

Install through Discover. Start with the Basics only and add the rest when needed.

### Basics

| App | Flatpak ID | What for |
|---|---|---|
| FreeCAD | `org.freecad.FreeCAD` | Main CAD app, works offline |
| Firefox | `org.mozilla.firefox` | Web and browser-based CAD |
| Heroic Games Launcher | `com.heroicgameslauncher.hgl` | Games from Epic Games and GOG. Skip it if all games are on Steam |

### When needed

| App | Flatpak ID | When |
|---|---|---|
| OrcaSlicer | `com.orcaslicer.OrcaSlicer` | Preparing a model for 3D printing |
| PrusaSlicer | `com.prusa3d.PrusaSlicer` | The same, mainly for Prusa printers. One slicer is enough |
| Flatseal | `com.github.tchx84.Flatseal` | App permissions, such as access to a microSD card |
| ProtonUp-Qt | `net.davidotek.pupgui2` | Community Proton versions, only when a game fails with regular Proton |

### Choosing a CAD app

- **Complete beginner, simple shapes**: Tinkercad in the browser. You combine ready-made shapes. Needs internet and an account.
- **Exact dimensions and parts that will be edited later**: FreeCAD. The main recommendation. It is free and files stay on the device, but it takes more learning.
- **Modern parametric CAD in the browser**: Onshape. The free account has limits, typically public documents and non-commercial use. Check the terms before signing up and do not recommend it for private models.
- Fusion and SolidWorks have no Linux version. Do not recommend them for this device.

### Installing from the command line

Use this only when Discover does not work or the user prefers it. The commands go into Konsole and need no password:

```bash
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install --user flathub org.freecad.FreeCAD
flatpak list --app
```

The last command lists installed apps. Use it first to check that the app is not already installed through Discover, so you do not end up with two copies.

### Adding an app to Gaming Mode

In the application menu, right-click the app and choose Add to Steam. In Gaming Mode it appears in the Library under Non-Steam.

## Phase 4: FreeCAD on the Steam Deck

1. Recommend a USB-C dock, a monitor, a mouse with a wheel and a keyboard. The 1280 × 800 screen is small for CAD panels. Without a dock it is fine for viewing and small edits.
2. In Preferences > Display > Navigation choose a style: `CAD` or `Blender` with a mouse, `Touchpad` or `Gesture` with the trackpad.
3. Create the folder `~/Documents/CAD/` and save models there as `.FCStd`. Export `3MF` or `STL` for printing and `STEP` for other CAD apps.
4. First practice model in Part Design: new Body > Sketch of a 40 × 20 mm rectangle > Pad 5 mm > 5 mm hole > save > export to `STL`.
5. Copy models off the Deck regularly. Steam Cloud does not back them up.

Done when: the practice model opens after restarting the app and one of its dimensions can be changed.

## Phase 5: Games

1. Check compatibility before buying: the Deck Verified or Playable label in the store and player reports on protondb.com.
2. Some online games do not run on SteamOS because of anti-cheat. Always check multiplayer games.
3. Tune performance in the Quick Access menu (three-dot button) > Performance. For longer battery life try a frame limit first, such as 45 or 60, and only then a TDP limit. Save it as a per-game profile.
4. When a game does not start: restart, verify the game files, try another Proton version in Properties > Compatibility, and only then ProtonUp-Qt.
5. Add Heroic games to Steam from within Heroic. If it does not see the microSD card, give it access to `/run/media` in Flatseal.
6. 512 GB holds several large games. Check space in Settings > Storage. Keep at least 50 GB free for updates and models.

## Phase 6: Optional customisation

First offer what the system can do by itself: themes and wallpapers in Desktop Mode, the startup movie and keyboard theme in Gaming Mode.

**Decky Loader** (plugins for Gaming Mode) is a community add-on, not a Valve product. Do not recommend it straight away on a new device. The only exception is the XR Gaming plugin for the glasses, see Phase 7.

- It can disappear or stop working after a Steam or SteamOS update.
- In December 2026 users reported problems with the CSS Loader and SteamGridDB plugins after moving to version 4.0. Check the current state before installing.
- If the user wants it, use only the installer from https://github.com/SteamDeckHomebrew/decky-loader and choose Latest Release. The same installer can also uninstall it.

## Phase 7: VITURE Pro 2 glasses

Start with option A. Move to B or C only when the user wants more than a regular picture.

### Preparation

1. Update the glasses' firmware at https://static.viture.com/dfu-util/. This works only in Chrome on a Windows or Mac computer, not on the Deck. The Linux driver expects the latest firmware.
2. Focus with the dials on the glasses, each eye separately. The range is 0 to -5 dioptres. Outside that range, or with astigmatism, another correction is needed.

### A. Regular display, nothing to install

1. Turn on the Deck and connect the glasses by cable to USB-C. They work as an external monitor for games and for CAD.
2. If Desktop Mode asks how to use the new display, choose what the user wants to see. The layout can be changed later in System Settings > Display.
3. The Deck has a single USB-C port, so glasses and charger can be connected together only through a suitable hub. Before buying one, check that it supports video over USB-C and works with the glasses.

Done when: the picture is sharp in the corners and in the centre, and sound plays where it should.

### B. Games: the XR Gaming plugin

Adds a screen anchored in space, a Follow mode, and looking around in a game by moving your head.

1. Remind the user of the Decky Loader risk from Phase 6 and check its current state. Then install it.
2. In the Quick Access menu open Decky, then the store, search for `xr` and install **XR Gaming**. Pro 2 needs version 1.6 or newer.
3. Connect the glasses and choose a mode in the plugin: Virtual Display, Follow or VR-lite.
4. To re-centre the picture use Recenter display in the plugin, or two firm taps on the top edge of the glasses. Three taps start a new calibration.
5. The basic modes are free. Automatic recentring, smooth Follow and the SBS 3D mode are paid.

Done when: in Virtual Display mode the picture stays in place when you turn your head.

### C. CAD: virtual monitors in Breezy Desktop

Offer this only when option A is not enough for CAD. Explain these effects first and get a yes:

- It must not be installed together with the XR Gaming plugin, because they break each other's installation. The user has to choose B or C.
- Virtual monitors need Wayland. The `Enable Breezy Wayland` script blocks Gaming Mode until `Disable Breezy Wayland` is run.
- The trial lasts 2 months, then a licence is needed. For some non-commercial users, such as students and public school educators, the basic licence is free on request. Check prices and terms.

Steps from https://github.com/wheaney/breezy-desktop, section KDE Plasma Bash Setup:

1. Unplug the glasses. In Desktop Mode download `breezy_kwin_setup` from the official project page, read the script and explain it.
2. Run in Konsole:

```bash
chmod +x ~/Downloads/breezy_kwin_setup
~/Downloads/breezy_kwin_setup
```

3. If the script prints `Windowing system is X11`, run `Enable Breezy Wayland` from the desktop.
4. Log out and back in, then enable Breezy Desktop in System Settings > Desktop Effects.
5. Connect the glasses. When KDE asks how to use the display, choose No action. Then start the Breezy Desktop app.
6. Always run `Disable Breezy Wayland` before going back to gaming.

### When the glasses do not work

1. Black picture: check the cable (it must carry video), reconnect the glasses, restart the Deck.
2. There is a picture but it ignores head movement: check the firmware, the plugin version and the selected mode.
3. The picture drifts: re-centre it, then try calibration.
4. The plugin disappeared after an update: see Decky Loader in Phase 6. Option A keeps working without it.

## What not to do

- Do not turn off system protection (`steamos-readonly disable`) or install with `pacman`. Valve warns against it, and the next update can wipe such software.
- Do not run scripts from the internet that you have not read and explained.
- Do not switch to Beta or Preview for the sake of one feature.
- Do not install Windows unless the user explicitly asks for it.

## When something breaks

Go from the gentlest step:

1. **Restart.** If the device does not respond, hold Power for about 16 seconds, release and press it again. Data stays.
2. **Previous system version.** Power off, hold the three-dot button and press Power, then pick the previous version. Games and files should stay.
3. **Repair from a recovery USB.** Instructions and image from Valve only: https://help.steampowered.com/en/faqs/view/1B71-EDF2-EB6D-2BB3. Power off, hold Volume Down, press Power and pick the USB drive. The option that repairs or reinstalls SteamOS tries to keep games and files, but this is not guaranteed.
4. **Re-image.** Erases the whole drive. Only after a verified backup and an explicit yes.

Before steps 3 and 4 back up `~/Documents/CAD/` and the saves of games without Steam Cloud.

## Monthly maintenance

1. Update SteamOS in Gaming Mode.
2. Update apps in Discover.
3. Copy `~/Documents/CAD/` off the Deck.
4. Check free space. Only suggest games to uninstall. The user decides.

## At the end of every task

Summarise what changed, why, how it works and how to undo it.
