# Duelist World downloads

## Download Duelist World for Windows

**[Download the Windows downloader](https://github.com/zeak6464/duelist-world-updates/releases/download/windows-76667aeec82eb2ef/DuelistWorld-Download.exe)**

1. Save `DuelistWorld-Download.exe` in an empty folder on a drive with at least 9 GB free.
2. Run it and press Enter. It downloads the 4.29 GB game in eight parts and checks each one before assembling the game. If interrupted, run it again in the same folder to reuse completed parts.
3. When you see **Ready to play**, open `Duelist World.exe` in that folder.

The downloader is unsigned. You only need the linked file. It fetches the parts automatically. The game's Windows updater handles incremental patches.

<details>
<summary>SHA-256 checksums</summary>

- Downloader `0adf712550b82b80b6588cd8f6bc85fda52e3fdf66da9dd661f25fc1018df072`
- Game `eb94389ee5e777f717c6569982d19d8f06ca6507c3cbdff4a2a241430eb08975`

</details>

Player profiles are distributed separately.

## Android 9 and newer · ARM64

[Download Duelist World for Android](https://github.com/zeak6464/duelist-world-updates/releases/download/android-35/DuelistWorld-Android.apk) · [SHA-256 file](https://github.com/zeak6464/duelist-world-updates/releases/download/android-35/DuelistWorld-Android.apk.sha256)

Install over the previous regular version. Keep the app installed to preserve local saves. Build 35 uses a release certificate with Android signing-key rotation from the old certificate. The package is still com.duelistworld.game. If Android refuses the update, keep the existing app and its saves. The older build cannot be installed over this release as a downgrade.

[Android 6–8.1 legacy download](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk) · [Legacy checksum](https://github.com/zeak6464/duelist-world-updates/releases/download/v2026.12.15/DuelistWorld-Android-AR-debug.apk.sha256). Those systems cannot follow this signing-key rotation. The older debug-signed build remains available and does not include these fixes.

- Restores the missing card script that stopped Free Duel after turn-order confirmation.
- Adds the office, platform and duel arena files used by Mokuba’s Episode 8 encounter.
- Adds Zuzu, Celina, Anna and Rin as five-layer Duelist Studio presets.

The Android 14 emulator used 4 KB memory pages. Physical devices and 16 KB pages remain unverified. In testing, the office scene could crop at higher display densities and a character could be missing. If the first launch stays black after an update, close the app and reopen it in landscape.

APK SHA-256 `8bc9ec55ddcfa37b8bf0f263f70023eba6482aa31d9d5182de5c0afdbdc135af`
