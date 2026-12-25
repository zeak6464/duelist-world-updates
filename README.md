# Duelist World downloads

## Current paired update — December 25, 2026

| Platform | Exact version | Download / release notes |
| --- | --- | --- |
| Windows | **2026.12.25.7** | [Windows update](https://github.com/zeak6464/duelist-world-updates/releases/tag/windows-d0d40e17b841c6a3) — existing installations: Settings → Updates |
| Android (9+, ARM64) | **Build 48** | [Download APK](https://github.com/zeak6464/duelist-world-updates/releases/download/android-48/DuelistWorld-Android.apk) · [Android release notes](https://github.com/zeak6464/duelist-world-updates/releases/tag/android-48) |

Both include the same season-campaign **My Deck / Story Deck** choice, Dark Sage/Makiu story-duel fix and alternate-print deck-editor tools. Windows also has the repaired artwork repository downloader; Android uses its existing mobile-safe asset and input implementation and does not include the Windows downloader or all desktop scan files.

Please include the **platform, exact displayed build, duel/campaign mode, steps and last duel log** when reporting a bug. Windows and Android use different internal updater version formats; the versions above identify the same shared update cohort. The Windows installer links below are bootstrap downloads: after setup, use Settings → Updates to reach the current build.

Windows payload SHA-256: `D0D40E17B841C6A37309F6AF2978CB855E866E22E2C73AF8506483C502F97D3C`  
Android APK SHA-256: `27cc65cdb198a2a2b11478cace2b79d6d32310fc791343fae2e430e6565286cb`

## Windows

### Duel loops and card effects

- The duel log recognizes recurring effects. Players can declare repeats for eligible loops, and the CPU can complete the sequence and move on.
- Corrected Xyz material checks and CPU decisions for optional responses. Fixed a repeated tribute cancellation in Speed Duel.
- Fixed script errors involving linked monsters, battle costs and team targets.

Open **Settings → Updates** and restart when prompted. The patch is **6.06 MB** from the previous Windows release. Older installations may need a larger download.

In a targeted test of 11,597 card IDs, 5,140 resolved at least once. For 6,125 IDs, the tests showed neither a resolution nor an expected effect. These cards still need verification. If a duel gets stuck, please include the mode, card names and last few duel log entries in your report.

### Update the Windows launcher in game

1. Open your existing standalone game. Accept the startup update or go to **Settings → Updates** and check for updates.
2. Download the patch, restart when prompted, and let the game load. **The launcher upgrade is included.** You can skip the ZIP.
3. Exit normally and give Windows a moment to finish replacing the launcher. Open the same game EXE again. After the next successful exit, allow several minutes for the first cleanup.

Earlier installations may need larger patches for missed game content. If your old launcher updates through Google Drive, restart and check again after that update.

**Free space for this transition.** Older launchers can still stage a full installation before switching over. Allow about 10 GB in the installation location and 4.3 GB beside the original EXE for temporary files. Keep the original EXE for future patches.

**Automatic cleanup** checks the default desktop installation in `%LOCALAPPDATA%\Duelist World\Standalone`. It removes verified duplicate game files from old versions and leaves saves, decks, modified files and unrecognized content in place. Some old folders may remain. Cleanup skips portable and custom install locations. Future patches reuse one active installation.

<details>
<summary>Recovery option if you cannot start the in-game updater</summary>

Close the game, extract the [launcher recovery ZIP](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-a58eba562d809b57/Enable-Windows-Patches.zip), run **Enable-Windows-Patches.cmd** and select your existing standalone game EXE. This one-time replacement needs about 4.3 GB beside the EXE. Reopen the game and check for updates.

ZIP SHA-256 `69321be5c754590d2b4abd66b149e25216bad5481267b352f589f524045b27a3`

</details>

### New Windows installation

**[Download Windows Setup](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-afe4234852cbd88b/DuelistWorld-Setup.exe)** · **[Download Windows Portable](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-afe4234852cbd88b/DuelistWorld-Portable.exe)**

Run one unsigned downloader in an empty, writable folder. Press Enter to download the game (4.29 GB). Allow 9 GB free for assembly plus space for installation and updates. The downloader checks all eight parts and the finished game.

- **Setup** — Open `Duelist World.exe` after the download. Choose a folder on any writable drive. Hold Shift while opening the game to change the location. Saves stay in your Windows profile.
- **Portable** — Copy the entire `Duelist World Portable` folder to your USB drive and open `Duelist World Portable.exe`. Keep the launcher, `portable.txt` and `Portable Data` together. This version starts with a separate save and keeps it on the drive. Close the game before ejecting.

<details>
<summary>SHA-256 checksums</summary>

- Setup downloader `3028faf52dfe0cfc777893f7bf725ecd69f33b12637118ee5da13b3d1221398f`
- Portable downloader `e52f0de46366168d6b55121de8de9f37014e477bf7d8e27847e87391011b77d6`
- Assembled game for both versions `efa22126a509037844895b0db465fc847b64517bb105902ff168489d8be8913f`

</details>

### ARC-V campaign update

- Replaces 13 ARC-V portrait markers with walking sprites, including both Sergey outfits.
- Updates sprite proportions and outlines across the cast. Sun Shadow now uses the same four-direction sheet for older character references.
- Biker Yoko and Captain Cutter still use front-facing artwork.

A clean install passed on Windows. The game loaded 165 ARC-V overworld scenes and validated 123 duel configurations. Selected arena floors and panoramas use smaller images to fit the executable size limit. Player profiles are distributed separately.

## Android 9 and newer · ARM64

[Download Duelist World for Android](https://github.com/zeak6464/duelist-world-updates/releases/download/android-48/DuelistWorld-Android.apk) · [SHA-256 file](https://github.com/zeak6464/duelist-world-updates/releases/download/android-48/DuelistWorld-Android.apk.sha256)

**Build 48** adds custom season decks, the corrected Dark Sage / Makiu interaction, and alternate-print deck editing. Build 47's Android keyboard and Forge file picker remain included.

Players on builds 37–41 and 43–47 can update in game. If you have [build 35](https://github.com/zeak6464/duelist-world-updates/releases/tag/android-35) or earlier, install the full APK once over your existing game. Keep the app installed to preserve saves. The package remains com.duelistworld.game and uses the release signing key introduced with build 35. If Android refuses the update, keep your existing installation.

Open **Settings → Updates** and tap **Download**. When a patch is available for your build, only the changes and installer metadata are downloaded. Keep about 3 GB free to rebuild the installer locally. Save your game, tap **Install**, allow Duelist World as a source if prompted, return and tap **Install** again, then approve Android’s update prompt. Reopen the game afterward. If a matching patch is unavailable, use the full APK above. The game handles .gz files automatically.

[Android 6–8.1 legacy download](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk) · [Legacy checksum](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk.sha256). Those systems cannot follow this signing-key rotation. The older debug-signed build remains available and does not include these fixes.

Physical devices and 16 KB pages remain unverified. The earlier report of a missing character in the office scene remains unverified.

APK SHA-256 `27cc65cdb198a2a2b11478cace2b79d6d32310fc791343fae2e430e6565286cb`
