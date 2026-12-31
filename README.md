# Duelist World downloads

## Update 49 — December 31, 2026

[Windows folder release](https://github.com/zeak6464/duelist-world-updates/releases/tag/windows-folder-49) · [Android Build 49](https://github.com/zeak6464/duelist-world-updates/releases/tag/android-49)

[Get the Windows folder release](#windows-folder-download) · [Install both Android APKs](#android-installation)

## Windows folder download

### Update an existing Windows game

1. If you have an older standalone EXE, use **Settings → Updates** first to reach **2026.12.25.7** (D0D4). Then close the game. [Earlier launcher instructions](https://github.com/zeak6464/duelist-world-updates/blob/f2fbb7b4e032326e1af46ca0ae9eb3c1cf8748d6/README.md#windows).
2. Save [Update-DuelistWorld-49.exe](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-folder-49/Update-DuelistWorld-49.exe) in a new folder and run it. Select your existing standalone EXE. The updater checks it and downloads **1.32 GB in five sections**. If interrupted, run the updater again in the same folder. It reuses every completed, verified section.
3. Extract the resulting **DuelistWorld-Windows.zip** to a new writable folder. Keep the previous game until you confirm your saves. The old EXE stays unchanged.
4. [Choose your save location](#choose-your-saves-before-first-launch) before starting **Duelist World\Duelist World.exe**.

Updater SHA-256 `f8eeea027bb21489eba30a813c938cce02a75eb170d4f7f80f0dd08db248bf2c`

### Full download for new installations and other versions

Use this option if you do not have the original standalone EXE or the updater cannot verify it.

1. Save [Download-DuelistWorld-Windows.exe](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-folder-49/Download-DuelistWorld-Windows.exe) in an empty writable folder. Allow about 18 GB free for all four parts, the assembled ZIP and the extracted game.
2. Run the downloader. It verifies each part and joins all four into a single ZIP. If interrupted, run it again in the same folder.
3. Extract **DuelistWorld-Windows.zip** to a new writable folder. Choose your save location before opening **Duelist World\Duelist World.exe**.

Downloader SHA-256 `c95254e65dce2009aab6b7e5c80c60fa418c479a3f2462c2c9560d23bb9e76fe`

### Choose your saves before first launch

- **Existing desktop saves** — Rename `portable.txt` beside the new EXE to `portable.disabled` to use the usual Windows profile.
- **Portable saves** — Leave `portable.txt` in place to save in `Portable Data` beside the EXE. To bring an existing portable profile across, close the game and copy your old `Portable Data\LOVE` folder into the new `Portable Data` folder. Keep the old copy until you have checked your saves.

### Manual download

Save all four parts in one folder with the downloader and run it there. You can also use the [PowerShell script](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-folder-49/Download-DuelistWorld-Windows.ps1) with `powershell -NoProfile -File .\Download-DuelistWorld-Windows.ps1 -Offline`.

[Part 1](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-folder-49/DuelistWorld-Windows.zip.001) · [Part 2](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-folder-49/DuelistWorld-Windows.zip.002) · [Part 3](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-folder-49/DuelistWorld-Windows.zip.003) · [Part 4](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-folder-49/DuelistWorld-Windows.zip.004) · [ZIP checksum](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-folder-49/DuelistWorld-Windows.zip.sha256)

- PowerShell script SHA-256 `4998cfc0364270978e696472ab1985ed4aedf0aa795c0781a411caa2888819ae`
- Assembled ZIP SHA-256 `de6fef6be205bbb73d0c1cd1db567821e7091c2883ab5bd6e85a652702d4aa79`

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
