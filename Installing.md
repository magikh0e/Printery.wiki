There are two ways to run Printery, and they're the same app. The one HTML file runs in a browser and inside the desktop shell.

## In the browser

Nothing to install. Open https://printery.magikh0e.com/ in Chrome, Edge, Brave or Opera and add a folder. Firefox and Safari can't do it, because they don't implement the File System Access API that lets a web page read a folder, and there's nothing I can do about that from my end.

The browser version is always whatever the server last sent, so it never needs updating.

## The desktop app

Worth it if you have a lot of files, keep them on a network share, or are tired of the browser asking for folder access again every session. Installers are on the [Releases](https://github.com/magikh0e/Printery/releases/latest) page.

| Platform | File |
| --- | --- |
| Windows | `PrintVault_x.y.z_x64-setup.exe` or `PrintVault_x.y.z_x64_en-US.msi` |
| macOS | `PrintVault_x.y.z_universal.dmg`, for Intel and Apple Silicon |
| Linux | `.AppImage`, `.deb` or `.rpm` |

Yes, the files still say PrintVault. That's on purpose. The installers find your existing copy by the product name, so renaming it would install a second copy beside the first instead of upgrading. On Windows the Start menu, the desktop shortcut and Installed apps say Printery since 0.3.2 if you used the `.exe`. The `.msi` keeps the old labels.

### Windows: pick the .exe or the .msi, not both

They install into the same folder and neither knows the other exists. Run one over the other and you get one copy with two uninstall entries, and removing or updating either can delete files the other needs. Choose one and stay with it. If you're not sure, take the `.exe`.

### The warnings on first run

The builds aren't code signed, because a certificate costs more than this project does.

- Windows SmartScreen: choose **More info**, then **Run anyway**.
- macOS: right-click the app and choose **Open** the first time, rather than double-clicking.

Every release has a `SHA256SUMS.txt` beside the installers if you'd rather check what you downloaded first. If none of that sits right with you, [[Building from source]] gets you the same thing.

### Tested where

Windows and Linux (Ubuntu) have both been run against a real library. macOS builds cleanly but nobody has pointed it at a real folder yet, so if something breaks there, please tell me in [Issues](https://github.com/magikh0e/Printery/issues).

## Updates

The desktop app checks for a new version when it starts. If there is one, it asks: **Install** downloads it, checks its signature, installs it and restarts. **Later** leaves it until next launch. Your library and index aren't touched either way.

A copy left open for days won't notice a new release on its own. **Settings, Updates, Check for updates** asks on the spot and always tells you something back: the version it found, that you're current, or why it couldn't find out.

Every package type updates in place, including the `.deb` and `.rpm`, so you don't need to download installers by hand after the first one.

## Uninstalling

Uninstall it the normal way for your platform. On Windows, look for PrintVault in Installed apps if you installed from the `.msi`.

Your model files are never part of the install, so removing the app doesn't touch them. The index (tags, notes, print history) lives in the app's own storage, and the uninstaller from the Windows `.exe` offers to delete that along with the app, so export a backup first if you might want it back. See [[Backups and moving machines]].
