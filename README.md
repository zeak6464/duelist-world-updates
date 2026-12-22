# Duelist World downloads

## Windows

### Update the Windows launcher in game

1. Open your existing standalone game. Accept the startup update or go to **Settings → Updates** and check for updates.
2. Download the patch, restart when prompted, and let the game load. **The launcher upgrade is included.** You can skip the ZIP.
3. Exit normally and give Windows a moment to finish replacing the launcher. Open the same game EXE again. After the next successful exit, allow several minutes for the first cleanup.

The patch is **4.79 MB** from the latest ARC-V standalone build. Earlier installations may need larger patches for missed game content. If your old launcher updates through Google Drive, restart and check again after that update.

**Free space for this transition.** Older launchers can still stage a full installation before switching over. Allow about 10 GB in the installation location and 4.3 GB beside the original EXE for temporary files. Keep the original EXE for future patches.

**Automatic cleanup** checks the default desktop installation in `%LOCALAPPDATA%\Duelist World\Standalone`. It removes verified duplicate game files from old versions and leaves saves, decks, modified files and unrecognized content in place. Some old folders may remain. Cleanup skips portable and custom install locations. Future patches reuse one active installation.

<details>
<summary>Recovery option if you cannot start the in-game updater</summary>

Close the game, extract the [launcher recovery ZIP](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-bb0c014e732ec3ba/Enable-Windows-Patches.zip), run **Enable-Windows-Patches.cmd** and select your existing standalone game EXE. This one-time replacement needs about 4.3 GB beside the EXE. Reopen the game and check for updates.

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

[Download Duelist World for Android](https://github.com/zeak6464/duelist-world-updates/releases/download/android-40/DuelistWorld-Android.apk) · [SHA-256 file](https://github.com/zeak6464/duelist-world-updates/releases/download/android-40/DuelistWorld-Android.apk.sha256)

**Build 40 addresses a Free Duel startup issue and adds clearer response prompts.** Try Free Duel → Player vs CPU → Standard Duel. If the game closes, please report your phone model, Android version, decks and the last screen you saw.

Players on builds 37, 38 and 39 can update in game. If you have [build 35](https://github.com/zeak6464/duelist-world-updates/releases/tag/android-35) or earlier, install the full APK once over your existing game. Keep the app installed to preserve saves. The package remains com.duelistworld.game and uses the release signing key introduced with build 35. If Android refuses the update, keep your existing installation.

Open **Settings → Updates** and tap **Download**. When a patch is available for your build, only the changes and installer metadata are downloaded. Keep about 3 GB free to rebuild the installer locally. Save your game, tap **Install**, allow Duelist World as a source if prompted, return and tap **Install** again, then approve Android’s update prompt. Reopen the game afterward. If a matching patch is unavailable, use the full APK above. The game handles .gz files automatically.

[Android 6–8.1 legacy download](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk) · [Legacy checksum](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk.sha256). Those systems cannot follow this signing-key rotation. The older debug-signed build remains available and does not include these fixes.

Build 40 passed two Standard Duel starts in the Android 14 emulator, with the player and CPU each going first. Physical devices and 16 KB pages remain unverified. The earlier report of a missing character in the office scene remains unverified.

APK SHA-256 `35f4b4707689f8482ea07197504b4cc08e8eb5a2c2ccae6d080c8d2ff978b340`
