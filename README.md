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

[Download Duelist World for Android](https://github.com/zeak6464/duelist-world-updates/releases/download/android-35/DuelistWorld-Android.apk) · [SHA-256 file](https://github.com/zeak6464/duelist-world-updates/releases/download/android-35/DuelistWorld-Android.apk.sha256)

Install over the previous regular version. Keep the app installed to preserve local saves. Build 35 uses a release certificate with Android signing-key rotation from the old certificate. The package is still com.duelistworld.game. If Android refuses the update, keep the existing app and its saves. The older build cannot be installed over this release as a downgrade.

[Android 6–8.1 legacy download](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk) · [Legacy checksum](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk.sha256). Those systems cannot follow this signing-key rotation. The older debug-signed build remains available and does not include these fixes.

- Restores the missing card script that stopped Free Duel after turn-order confirmation.
- Adds the office, platform and duel arena files used by Mokuba’s Episode 8 encounter.
- Adds Zuzu, Celina, Anna and Rin as five-layer Duelist Studio presets.

The Android 14 emulator used 4 KB memory pages. Physical devices and 16 KB pages remain unverified. In testing, the office scene could crop at higher display densities and a character could be missing. If the first launch stays black after an update, close the app and reopen it in landscape.

APK SHA-256 `8bc9ec55ddcfa37b8bf0f263f70023eba6482aa31d9d5182de5c0afdbdc135af`
