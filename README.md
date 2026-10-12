# Harmony tester builds

Private beta builds of Greg Harmon's games for invited testers. This repository holds only release files
(installers and update packages), no source code. Each build needs a personal tester key to start, and it stops
working 30 days after its build date.

## Install (Windows 10 or 11, 64-bit)

1. Open the release for your game (for example **DefenseByFire-beta**) and download `DefenseByFire-beta-Setup.exe`.
2. Run it. The builds are not signed yet, so Windows shows "Windows protected your PC". Select **More info**, then
   **Run anyway**. The game installs for your Windows user only (no admin prompt), adds a Start-menu entry and starts.
   If **Smart App Control** is on (Windows 11), the installer is blocked and there is no "Run anyway". Do not turn
   Smart App Control off; it cannot be turned back on without resetting Windows. Tell Greg instead.
3. At the first start, copy the tester key from your invitation, then select **Paste tester key**. You enter it once
   on each computer. Please do not share your key or the game: each key is personal and shows in a corner of the
   screen.

## Updates

Nothing to do. When the game starts, it checks for a new build in the background and downloads it. The next time
you start the game, it installs the update in a few seconds and opens the new version. Your saves and settings stay.
If a build has expired, run the newest Setup.exe from the release page.

## Uninstall

Windows **Settings → Apps → Installed apps**, select the game, then **Uninstall**. This removes the game and the
Start-menu entry. Saves and settings stay in your `AppData` folder; delete the game's folder there for a full
clean-up.
