# Duelist World downloads

## Windows

[Download Duelist World for Windows](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-e6bd5d56f31660eb/DuelistWorld-Download.exe)

Run the downloader in an empty folder. Allow 9 GB for assembly plus space for installation. It verifies all eight parts before assembling the game. Existing installations with Windows patches enabled can update in game.

- Episode 8 can move from Mokuba’s world interaction through Kaiba’s office to the duel.
- Duelist Studio adds five-layer presets for Zuzu, Celina, Anna and Rin.
- This full build includes the gameplay and interface updates. Selected arena floors and panoramas use smaller images to fit the Windows executable limit.

The clean installation and an offline upgrade from the previous public build passed with a disposable save. The creator checks covered 352 poses.

Downloader SHA-256 `0321900d5602ea218d71cfa079740aea0a7601db3f673d7ad785b40454109b90`

Game SHA-256 `ed965410fc1a604c08abd9b2f8567311e05044dadae09d2681fddc20e4ede747`

The Windows downloader is unsigned. Player profiles are distributed separately.

## Android 9 and newer · ARM64

[Download Duelist World for Android](https://github.com/zeak6464/duelist-world-updates/releases/download/android-37/DuelistWorld-Android.apk) · [SHA-256 file](https://github.com/zeak6464/duelist-world-updates/releases/download/android-37/DuelistWorld-Android.apk.sha256)

**Build 37 introduces in-game updates.** If you have [build 35](https://github.com/zeak6464/duelist-world-updates/releases/tag/android-35) or earlier, install the full APK once over your existing game. Keep the app installed to preserve saves. The package remains com.duelistworld.game and uses the release signing key introduced with build 35. If Android refuses the update, keep your existing installation.

For future releases, open **Settings → Updates** and tap **Download**. When a patch is available for your build, only the changes and installer metadata are downloaded. Keep about 3 GB free to rebuild the installer locally. Save your game, tap **Install**, allow Duelist World as a source if prompted, return and tap **Install** again, then approve Android’s update prompt. Reopen the game afterward. If a matching patch is unavailable, use the full APK above. The game handles .gz files automatically.

[Android 6–8.1 legacy download](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk) · [Legacy checksum](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk.sha256). Those systems cannot follow this signing-key rotation. The older debug-signed build remains available and does not include these fixes.

- Restores the missing card script that stopped Free Duel after turn-order confirmation.
- Adds the office, platform and duel arena files used by Mokuba’s Episode 8 encounter.
- Adds Zuzu, Celina, Anna and Rin as five-layer Duelist Studio presets.

The Android 14 emulator used 4 KB memory pages. Physical devices and 16 KB pages remain unverified. In testing, the office scene could crop at higher display densities and a character could be missing. If the first launch stays black after an update, close the app and reopen it in landscape.

APK SHA-256 `e2867e8af76fd233e284af28f124e7b22dab57b7576456c8abc41786a6e63313`
