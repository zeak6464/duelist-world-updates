# Duelist World downloads

## Update 49 — December 31, 2026

[Play on Windows](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-1b41f560011117b7/DuelistWorld.exe) · [Update an existing game](#update-an-existing-windows-game) · [Install both Android APKs](#android-installation)

<a id="windows-folder-download"></a>

## Windows in-game updates

### Update an existing Windows game

1. Open your usual standalone EXE. From the main menu choose **Settings → Updates → Windows Release**. Check for updates and accept the first patch. This adds support for larger games.
2. Restart when prompted. Once the main menu loads, **exit the game completely**. Give the launcher a moment to finish, then reopen the same EXE.
3. Accept Update 49 at startup or use **Settings → Updates → Download Update**. Restart when prompted. The game verifies each section and installs it automatically. Retry from the same install to resume after an interruption.
4. Go to **Settings → Updates → Open Game Folder**. Make a shortcut to **Duelist World.exe** there. Close the game and test that shortcut, including your saves. Once that works, you can remove the original multi-gigabyte EXE. Keep the installation folder and any `Portable Data` folder.

The game chooses the download. An original 2026.12.25.7 EXE downloads **1.33 GB** after the first patch. Other standalone EXEs download **5.05 GB**, even if they previously updated to 2026.12.25.7. Both downloads use five sections. If your old EXE has no Windows update option, use the small download below.

### Full download for new installations and other versions

1. Save [DuelistWorld.exe](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-1b41f560011117b7/DuelistWorld.exe) (under 1 MB) to a writable location. Open it and choose an empty installation folder on your preferred drive, for example `D:\Games\Duelist World`. Allow 18 GB free during installation.
2. The game downloads five sections, checks the files and starts automatically. If interrupted, reopen the downloaded EXE to resume.
3. Start **`Current\Duelist World\Duelist World.exe`** inside your chosen folder to play directly. It checks for updates on startup and asks before downloading. You can play offline after installation or check manually from **Settings → Updates**.

Launcher SHA-256 `7d8ac1ef9d616cbdeb82f05e7c6367e7c97cc6c6535ec4f6d96ab0529387ffed`

### Where files go

- The default folder for new installs is `%USERPROFILE%\Games\Duelist World`. Game files go in `Current`. Temporary downloads and staging files stay under the installation folder. Windows remembers your choice in `%LOCALAPPDATA%\Duelist World\online-install-path.txt`.
- To move a standard installation, open **Settings → Updates → Open Game Folder**. Close the game completely. Copy the entire installation folder containing `Current` and `drive-release.txt` to the new drive. Open the EXE inside the new copy and verify your saves before removing the old copy. Recreate your shortcut. Holding Shift when starting the small downloaded EXE lets you select a different installation location.
- Check **Settings → Updates → Open Save Folder** before moving. Standard saves stay under `%APPDATA%\LOVE`. For a portable installation keep the whole `Portable Data` folder together, including `LOVE` and `Game` or `Game49`. Move it with the game. Keep a backup of your saves.

### Already playing from the extracted Update 49 folder?

The original offline folder cannot check for updates. Place [DuelistWorld.exe](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-1b41f560011117b7/DuelistWorld.exe) beside `Duelist World.exe` in the folder containing `main.lua`. Keep your existing `portable.txt` setting. Launch **DuelistWorld.exe** (no space) from now on. It recognizes the original game and checks for updates without reinstalling it. Keep this small EXE.

### Choose your saves before first launch

The small download uses your Windows profile by default. For portable saves, place an empty `portable.txt` beside the download first. The game then installs in `Portable Data\Game49` beside it and saves to `Portable Data\LOVE`.

This public repository hosts downloads, checksums and release notes. The full game source is not published here. [See the section checksums](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-1b41f560011117b7/windows-sections-v1.txt).

[Optional offline installation files](https://github.com/zeak6464/duelist-world-updates/releases/tag/windows-folder-49) · [Android 49 installation](https://github.com/zeak6464/duelist-world-updates#android-installation)

<a id="android-installation"></a>

## Android 9 and newer · ARM64

**Build 49 requires both files.** [Base APK](https://github.com/zeak6464/duelist-world-updates/releases/download/android-49/DuelistWorld-Android.apk) · [HD APK](https://github.com/zeak6464/duelist-world-updates/releases/download/android-49/DuelistWorld-Android-hd.apk)

Players upgrading from Build 48 or earlier need the full pair once. Download both APKs to the same folder and install them together using a split APK installer. Keep your existing app installed to preserve your saves. If Android rejects the update, keep the current installation.

The two downloads total 4.05 GB. Leave extra internal storage for Android to stage the update. In emulator tests, 5 GB free was insufficient and the upgrade succeeded with 11.3 GB free before streaming the APKs from a PC. The existing 400 DP balance carried over. Storage needs vary by device.

With Android platform tools and one authorized device connected, run this command in the download folder.

```sh
adb install-multiple -r DuelistWorld-Android.apk DuelistWorld-Android-hd.apk
```

### SHA-256 checksums

- Base APK `b43d9866d5c12c9667629e9b6e2503724d90312d577abbbf096da0aaeecc5d0a`
- HD APK `50068d03cb96094e6c38de0dddd6a98063482e8f960b916475bb75454c5ba4e7`

[Android 6–8.1 legacy download](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk) · [Legacy checksum](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk.sha256). Those systems cannot follow this signing-key rotation. The older debug-signed build remains available and does not include these fixes.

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
