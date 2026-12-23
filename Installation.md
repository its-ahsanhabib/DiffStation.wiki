# Installation

Download DiffStation from the [latest release](https://github.com/its-ahsanhabib/DiffStation/releases/latest). Pick the file for your system:

| System | File | Updates itself |
|---|---|---|
| Windows | `DiffStation-<version>-x64-nsis.exe` (installer) | Yes |
| Windows, no install | `DiffStation-<version>-x64-portable.exe` | No: download the new version |
| Linux | `DiffStation-<version>.AppImage` | Yes |
| macOS, Apple Silicon (M1 and later) | `DiffStation-<version>-mac-arm64.dmg` | No: download the new version |
| macOS, Intel | `DiffStation-<version>-mac-x64.dmg` | No: download the new version |

The builds aren't code-signed yet, so Windows and macOS warn the first time you open them.

## Windows

Run the installer. If SmartScreen says "Windows protected your PC", choose **More info → Run anyway**.

The installer adds **Open in DiffStation** to File Explorer's right-click menu for folders. On Windows 11 it's under **Show more options**. You can turn it off in **Settings → Windows**.

## macOS

Open the `.dmg` and drag DiffStation into Applications. The first time:

- right-click (or Control-click) DiffStation in Applications → **Open** → **Open**;
- on macOS 15 and later, if there's no Open button: try to open it once, then go to **System Settings → Privacy & Security → Open Anyway**.

Later starts work normally.

## Linux

DiffStation for Linux is an AppImage. Make it executable and run it:

```bash
chmod +x DiffStation-*.AppImage
./DiffStation-*.AppImage
```

AppImages need FUSE 2. If it doesn't start and says `error loading libfuse.so.2` (Ubuntu 22.04 and later ship without it), install it:

```bash
sudo apt install libfuse2t64   # Ubuntu 24.04 and later
sudo apt install libfuse2      # Ubuntu 22.04
```

Install only that package: the older `fuse` package can remove parts of Ubuntu's desktop. To run DiffStation without installing anything, start it with `--appimage-extract-and-run`. It then unpacks itself on every start, so it opens a few seconds slower.

On its first start, DiffStation adds itself to your app menu, so the dock shows its icon and you can pin it.

## Updates

The Windows installer and the Linux AppImage check for updates 15 seconds after start and then every 4 hours. A new version downloads in the background, and a banner offers **Restart to update**. Turn this off in **Settings → Updates**.

The check goes to GitHub and sends nothing about you or your repositories.

## Coming from GitDesk 0.1

DiffStation used to be called GitDesk. Settings from GitDesk 0.1 aren't carried over: add your repositories and sign in again once.
