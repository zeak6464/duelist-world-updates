# Duelist World downloads

## Update 50

[Windows download](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-50/DuelistWorld.exe) · [Windows release](https://github.com/zeak6464/duelist-world-updates/releases/tag/windows-50) · [Android release](https://github.com/zeak6464/duelist-world-updates/releases/tag/android-50) · [Install Android](https://github.com/zeak6464/duelist-world-updates#android-installation)

## What changed in Update 50

- Pick an opening hand in the deck editor and use **Combo Solver** to explore first-turn plays.
- Try the **Retro battles** setting for 3D battle presentation. Duelists of the Roses also has updates to campaign scenes, deck controls and rules.
- In Squad Duels, using a Reset at handoff blocks direct attacks for the next turn. Voice handoffs and reserve displays have also changed.
- Shop browsing, mobile layouts, controller navigation and Spanish menu text have been updated.

<a id="windows-folder-download"></a>

## Windows in-game updates

### Update an existing Windows game

**Already using Update 49 with in-game updates?** Open your installed **Duelist World.exe** and accept the update at startup. Or go to **Settings → Updates → Check for Updates**, choose **Download Update**, then restart when prompted. Keep your installation folder. If interrupted, retry from the same game to reuse verified sections.

**Using an older standalone EXE?** Accept the first compatibility patch in **Settings → Updates**. Restart, let the menu load, exit completely, then reopen the same EXE and accept Update 50. When finished, go to **Settings → Updates → Open Game Folder** and make a shortcut to **Duelist World.exe**. Check that shortcut and your saves before removing the original large EXE.

The installed game downloads **5.08 GB in five sections**. Players starting from the original 2026.12.25.7 standalone EXE can use a smaller **1.35 GB** download in five sections. The game selects the correct files automatically.

### Full download for new installations and other versions

1. Save [DuelistWorld.exe](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-50/DuelistWorld.exe) (under 1 MB) to a writable location. Open it and choose an empty installation folder on your preferred drive, for example `D:\Games\Duelist World`. Allow 18 GB free during installation.
2. The game downloads five sections, checks the files and starts automatically. If interrupted, reopen the downloaded EXE to resume.
3. Start **`Current\Duelist World\Duelist World.exe`** inside your chosen folder to play directly. It checks for updates on startup and asks before downloading. You can play offline after installation or check manually from **Settings → Updates**.

Launcher SHA-256 `7d8ac1ef9d616cbdeb82f05e7c6367e7c97cc6c6535ec4f6d96ab0529387ffed`

### Where files go

- The default folder for new installs is `%USERPROFILE%\Games\Duelist World`. Game files go in `Current`. Temporary downloads and staging files stay under the installation folder. Windows remembers your choice in `%LOCALAPPDATA%\Duelist World\online-install-path.txt`.
- To move a standard installation, open **Settings → Updates → Open Game Folder**. Close the game completely. Copy the entire installation folder containing `Current` and `drive-release.txt` to the new drive. Open the EXE inside the new copy and verify your saves before removing the old copy. Recreate your shortcut. Holding Shift when starting the small downloaded EXE lets you select a different installation location.
- Check **Settings → Updates → Open Save Folder** before moving. Standard saves stay under `%APPDATA%\LOVE`. For a portable installation keep the whole `Portable Data` folder together, including `LOVE` and `Game` or `Game49`. Move it with the game. Keep a backup of your saves.

### Already playing from the extracted Update 49 folder?

The original offline folder cannot check for updates. Place [DuelistWorld.exe](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-50/DuelistWorld.exe) beside `Duelist World.exe` in the folder containing `main.lua`. Keep your existing `portable.txt` setting. Launch **DuelistWorld.exe** (no space) from now on. Accept Update 50 when prompted. The launcher installs it separately and leaves the old folder in place. Keep this small EXE.

### Choose your saves before first launch

The small download uses your Windows profile by default. For portable saves, place an empty `portable.txt` beside the download first. The game then installs in `Portable Data\Game49` beside it and saves to `Portable Data\LOVE`.

The Windows launcher is unsigned. Check its SHA-256 against the value above before opening it.

Windows Update 50 ZIP SHA-256 `ea421ae3e1b66e748cc3eb73eff88d41fe6dabccc1ea49abb06e37d858155683`

[Section checksums](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-50/windows-sections-v1.txt) · [Previous offline Update 49 files](https://github.com/zeak6464/duelist-world-updates/releases/tag/windows-folder-49)

<a id="android-installation"></a>

## Android 9 and newer · ARM64

**Upgrading from Build 49?** Open **Settings → Updates** to get the two patches totaling 31.0 MB. Confirm the Android installation when prompted. Keep your app installed to preserve your saves.

**New install or Build 48 and earlier?** Download both the [base APK](https://github.com/zeak6464/duelist-world-updates/releases/download/android-50/DuelistWorld-Android.apk) and the [HD APK](https://github.com/zeak6464/duelist-world-updates/releases/download/android-50/DuelistWorld-Android-hd.apk). Install the pair together with a split APK installer. The two files total 4.05 GB. Allow extra internal storage during installation. If Android rejects an update, keep your current app installed.

With Android platform tools and one authorized device connected, run this command in the download folder.

```sh
adb install-multiple -r DuelistWorld-Android.apk DuelistWorld-Android-hd.apk
```

### SHA-256 checksums

- Base APK `8d846700282888214a61dd1c2d97c7174748578429297ae1588d5e2637d5d0e4`
- HD APK `e78614914b62042723c9d817465b0eb58870bebd36b81c54b860dc970adb1ddd`

[Android 6–8.1 legacy download](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk) · [Legacy checksum](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk.sha256). Those systems cannot follow this signing-key rotation. The older debug-signed build remains available and does not include these fixes.

Shared build revision `99976bfdc5c7fe457b73b89042a15e9c096f9aaba69a7328af0b8866beef25a8` across 74,628 files. For a bug report, include your platform, build, mode, steps to reproduce the problem and a duel log with personal details removed.

<details>
<summary>Previous changes in Update 49</summary>

## New look and online play

- New modern menus, duel screen, shop, tournament and Sealed Cup pages. Long card texts are easier to read on a laptop, and big summon animations only play for boss monsters by default.
- Redesigned online menu, room list and rooms. Watching a duel now shows the normal table with both players' names.
- Duel Academy is now an island you can walk around with other players, with holiday themes and events.
- Ranked ladder: sign in with Discord from the Ladder page to earn points in ranked online duels.
- Discord can show that you are playing Duelist World. Turn it off in Settings > Gameplay.

## Characters and cards

- New character maker with pieces from 112 characters.
- Every card rarity has new foil. Gold names are gold, and each rarity has its own pattern.
- More blocks and ready-made effects in the Duelist Forge.

## Campaigns and modes

- Campaign streets and rooms have a new 2.5D look, and many campaign duels and story steps were fixed.
- Forbidden Memories shows which cards can be combined and has a card panel.
- Turbo Duel screen redesigned. Dice and coins are fixed. Team duels put partners behind their own field.
- Better controller support in menus, the shop, the deck editor and duels.
- Languages: Spanish for cards, menus and part of the story. French, German, Italian and Portuguese for cards and main menus.

Please report problems in #bug-reports on our Discord: https://discord.gg/PjzbJHwwMu

When reporting a problem, include your platform, exact build, game mode, steps and the last duel log.

</details>
