# Android Dex — Phase 3 Desktop Environment

## Desktop features
- Full desktop workspace with wallpaper, desktop icons, clock/date and Windows-inspired centered taskbar.
- Start Menu with app search and pinned applications.
- Mouse/trackpad pointer with arrow and hand states. Touchscreen taps are supported, with a short tap indicator.
- Built-in app windows support moving, resizing, minimize, maximize, restore, close, focus and multiple open windows.
- Desktop icons use double-click with a mouse and single tap on a touchscreen.
- Desktop right-click context menu and `Ctrl + Space` shortcut to open Start.
- Dark/Light themes with automatic local preference and Android system-bar color updates.
- Cinematic black startup screen with white ANDROID DEX lettering.
- Built-in apps: This PC, File Explorer, Browser shortcut, Notes, Calculator, Settings, Network and About.
- Notes are saved locally. Calculator supports basic arithmetic, brackets and percentages.
- File Explorer opens Android's document picker and previews selected images and small text files.
- Browser app sends searches/URLs to the Android default browser.
- Optional fullscreen mode hides Android status/navigation bars; swipe from screen edges to reveal system UI again.

## Update your existing Termux project
The ZIP keeps the existing project folder name `AndroidDex-Phase1` so you can copy the files over your current Git repository.

```bash
cd ~/storage/downloads
unzip -o AndroidDex-Phase3.zip -d AndroidDex-Phase3
cp -r AndroidDex-Phase3/AndroidDex-Phase1/. AndroidDex-Phase1/
cd AndroidDex-Phase1
git status
git add .
git commit -m "Android Dex Phase 3 desktop environment"
git push
```

GitHub Actions runs automatically after pushing to `main`:
1. Open the repository's **Actions** tab.
2. Open the newest successful **Build Android Dex APK** run.
3. Download the `AndroidDex-debug-apk` artifact.
4. Extract it and install `app-debug.apk` on the Android device.

## Important platform limits
- This is a desktop-style environment hosted inside Android, not Windows itself.
- Built-in Dex apps run in movable/resizable Dex windows. Other installed Android apps do not automatically become independent PC windows.
- The mouse cursor is rendered by the Dex UI when a mouse/trackpad sends pointer events. A touchscreen remains tap-driven.
- File Explorer only displays files explicitly selected with Android's document picker; it does not scan private storage.
- Browser searches open in the device's default browser.
- Wireless screen mirroring, a Windows receiver application, USB desktop streaming and native Windows program compatibility are not implemented in this build.
- The Actions workflow produces a debug APK for testing, not a signed release APK.
