# Duelist World downloads

## Windows

[Download Duelist World for Windows](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-afe4234852cbd88b/DuelistWorld-Download.exe)

- Replaces 13 ARC-V portrait markers with walking sprites, including both Sergey outfits.
- Updates sprite proportions and outlines across the cast. Sun Shadow now uses the same four-direction sheet for older character references.
- Biker Yoko and Captain Cutter still use front-facing artwork.

Existing players with Windows patches enabled can update in-game. For a fresh installation, run the unsigned downloader in an empty folder. Allow 9 GB for assembly plus installation space. The downloader verifies all eight parts.

Downloader SHA-256 `5bf1de445c45bc17645639d881f5235d295ee8d0b5ed34e6cb381668551720f2`

Game SHA-256 `84608c9e603ea8de0de5b8802911afa8f6ef112ff9395b761029dcf4fe93eade`

A clean install passed on Windows. The game loaded 165 ARC-V overworld scenes and validated 123 duel configurations. Selected arena floors and panoramas use smaller images to fit the executable size limit. Player profiles are distributed separately.

## Android 9 and newer · ARM64

[Download Duelist World for Android](https://github.com/zeak6464/duelist-world-updates/releases/download/android-38/DuelistWorld-Android.apk) · [SHA-256 file](https://github.com/zeak6464/duelist-world-updates/releases/download/android-38/DuelistWorld-Android.apk.sha256)

**Build 38 includes 13 ARC-V portrait replacements, updated walking sprites and a Sun Shadow fix.** Players on build 37 can update in game. If you have [build 35](https://github.com/zeak6464/duelist-world-updates/releases/tag/android-35) or earlier, install the full APK once over your existing game. Keep the app installed to preserve saves. The package remains com.duelistworld.game and uses the release signing key introduced with build 35. If Android refuses the update, keep your existing installation.

Open **Settings → Updates** and tap **Download**. When a patch is available for your build, only the changes and installer metadata are downloaded. Keep about 3 GB free to rebuild the installer locally. Save your game, tap **Install**, allow Duelist World as a source if prompted, return and tap **Install** again, then approve Android’s update prompt. Reopen the game afterward. If a matching patch is unavailable, use the full APK above. The game handles .gz files automatically.

[Android 6–8.1 legacy download](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk) · [Legacy checksum](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk.sha256). Those systems cannot follow this signing-key rotation. The older debug-signed build remains available and does not include these fixes.

Build 38 installed over build 37 and reached the title screen in landscape. The Android 14 emulator used 4 KB memory pages. Physical devices and 16 KB pages remain unverified. In testing, the office scene could crop at higher display densities and a character could be missing. If the first launch stays black after an update, close the app and reopen it in landscape.

APK SHA-256 `9c4fa79a128958f7aed780eacb7af31e41b07757c048df98d5033cc1169e78ea`
