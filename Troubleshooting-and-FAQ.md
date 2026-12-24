# Troubleshooting and FAQ

## Do I need Git installed?

No. DiffStation brings its own Git. If you have Git installed, your Git settings (name, email, `core.sshCommand` and so on) are still used.

## The Linux AppImage doesn't start

If it says `error loading libfuse.so.2`, install FUSE 2: `sudo apt install libfuse2t64` (Ubuntu 24.04 and later) or `sudo apt install libfuse2` (Ubuntu 22.04). See [Installation](Installation#linux).

## Windows or macOS warns about the app

The builds aren't code-signed yet. On Windows choose **More info → Run anyway**. On a Mac, right-click the app → **Open** → **Open**, or use **System Settings → Privacy & Security → Open Anyway**. See [Installation](Installation).

## I'm signed out every time I start DiffStation

Your system has no secure storage for tokens, so DiffStation keeps them in memory only. On Linux, install and unlock a keyring (GNOME Keyring or KWallet).

## The window flickers, goes blank or draws wrongly

Some graphics drivers have trouble with GPU drawing. Turn off **Settings → Appearance → Drawing → Use the graphics card (GPU acceleration)** and restart DiffStation. It then draws everything on the CPU, which is slower but reliable.

## A KiCad file shows as text, or isn't drawn

DiffStation draws KiCad files from KiCad 4 on by itself; KiCad doesn't need to be installed. An old schematic (`.sch`) doesn't hold its symbols' drawings: DiffStation reads them from the project's cache library (`<project>-cache.lib`) in the same folder and commit, and draws a symbol it can't find as a box. If the cache isn't in the repository, commit it, or open the project in a newer KiCad and save it. If a newer file is drawn with something missing, [open an issue](https://github.com/DiffStation/DiffStation/issues/new) with the file, if you can share it.

## A file says "Stored with Git LFS"

The repository only has a pointer to that file, not the file itself. Fetch it with Git LFS to see it.

## Where does DiffStation keep its settings?

| System | Folder |
|---|---|
| Windows | `%APPDATA%\DiffStation` |
| macOS | `~/Library/Application Support/DiffStation` |
| Linux | `~/.config/DiffStation` |

It holds your list of repositories, your settings, encrypted tokens and the SSH keys DiffStation created. Quit DiffStation before changing anything there.

## I used GitDesk before

DiffStation was called GitDesk until version 0.2. Its settings are in a separate folder (`GitDesk`), so add your repositories and sign in again once.

## Reporting a problem

[Open an issue](https://github.com/DiffStation/DiffStation/issues/new) with what you did, what you expected and what happened. Include the details from **Settings → About DiffStation → Copy details** (version and system).

Security problems: please report them privately, from the repository's **Security** tab → **Report a vulnerability**, not in a public issue.
