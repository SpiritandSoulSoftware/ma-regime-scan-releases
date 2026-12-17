# MA Regime Scan: downloads

MA Regime Scan is a free app for Windows and Linux that shows where a stock or fund stands against its long-term moving average.

Get the files from the [latest release](https://github.com/SpiritandSoulSoftware/ma-regime-scan-releases/releases/latest). The "Source code" links are added by GitHub and do not contain the app. The manifest files are used by the app's updater; there is no need to download them.

## Windows

Download `MARegimeScan-1.4.0.msi` and double-click it. The installer is not code-signed yet, so Windows may show "Windows protected your PC": click **More info**, then **Run anyway**. A free personal key is required.

## Linux (AppImage)

Download `MARegimeScan-1.4.0-x86_64.AppImage` from the release assets below. SHA-256: `c6be521e57d502a3d5d53fb55994901030b28fe7a23bb9974e433bc6e151a104`

```
sha256sum MARegimeScan-1.4.0-x86_64.AppImage     # must print the value above
chmod +x MARegimeScan-1.4.0-x86_64.AppImage
./MARegimeScan-1.4.0-x86_64.AppImage
```

Keep the file in a folder you own (your home folder, for example). It updates itself by replacing that file.

**What it needs.** A 64-bit Linux desktop with glibc 2.34 or newer (Ubuntu 22.04 or newer, Debian 12, Fedora 35 or
newer, RHEL 9 and clones) and an X11 or Wayland session. Systems older than that, such as Ubuntu 20.04, Debian 11 and
RHEL 8, cannot run it. Tested so far: **Rocky Linux 9.9 with KDE on X11 only**. Other systems are expected to work but have not been tested.

**If it will not start.** AppImages need FUSE 2. On Ubuntu 24.04 install `libfuse2t64`, or run
`./MARegimeScan-1.4.0-x86_64.AppImage --appimage-extract-and-run`.

**First start.** The app asks for your email address and the registration code from your confirmation email (free
registration, up to 3 computers). The personal key is kept in your system keyring (GNOME Keyring or KWallet). If your
system has none, the app says so and keeps the key in an encrypted file in its data folder instead, which protects it
less than a keyring does.

**Application menu.** An AppImage does not add itself to the menu. Use **Help > Add to application menu...** (it asks
first, writes a `.desktop` entry and an icon under `~/.local/share`, and **Help > Remove from application menu...**
deletes them).

**Your data** is in `~/.local/share/ma-regime-scan` (or `$XDG_DATA_HOME/ma-regime-scan`): settings, watchlist, lists,
cache. The optional weekday check is a systemd user timer, `ma-regime-scan-watch.timer`, created from the Watchlist
window ("Schedule daily check") and removed with "Remove schedule"; it needs a running desktop session and shows a
desktop notification.

**Remove it.** Use **Remove from application menu** and **Remove schedule** if you added them, then delete the AppImage
file. Your data folder is kept; delete it yourself to remove settings. **Help > Activation... > Deactivate this computer** frees the
computer's slot and removes the saved key, whether it is in the keyring or the encrypted file.

**Qt and the source of the open-source parts.** The app uses Qt for Python under the LGPL-3.0. The Qt libraries are
separate files inside the AppImage: unpack it with `./MARegimeScan-1.4.0-x86_64.AppImage --appimage-extract`, replace
the `libQt6*.so.6` files (and the Qt plugins in `PySide6/qt-plugins`) in `squashfs-root/usr/lib/MARegimeScan`, and repack with
`appimagetool`. The notices for
every open-source component are in **Help > Third-party notices...**.

## About

**Data sources.** This app relies on information that Yahoo, Nasdaq and Wikipedia make publicly available. It is not affiliated with or endorsed by them. Their data can be delayed, incomplete or wrong, and what they offer, and the sources this app uses, can change or stop at any time. When that happens, parts of the app may stop working or show gaps.

The app is a reading of past prices, NOT a forecast or advice.

- Website: https://www.spiritandsoulsoftware.com
- Registration: https://register.spiritandsoulsoftware.com
- Licence: https://www.spiritandsoulsoftware.com/licence
- Privacy: https://www.spiritandsoulsoftware.com/privacy
- Support: info@pneumanima.com

© 2026 Spirit and Soul Software
