# Windows and Linux

GhostlyShare aims to behave the same on Windows and Linux for the main user flow:

1. Detect local apps.
2. Share an app publicly.
3. Copy or open the public URL.
4. Stop sharing.
5. Close the app and stop Cloudflare processes.

There are still platform differences because desktop integration is different.

## Windows

Windows uses:

- Microsoft Store packaging.
- Optional direct-download CLI ZIP with `ghs.exe`.
- Windows desktop process metadata.
- Windows service detection.
- Windows DPAPI for secure token storage.
- Windows app startup integration from the packaged app.
- Named-pipe based single-instance activation.

Windows is usually strongest for:

- IIS Express.
- ASP.NET development servers.
- Visual Studio workflows.
- Windows service filtering.
- Store-managed installation and updates.

## Linux

The public Linux package targets Ubuntu and Debian `.deb` systems.

Linux uses:

- Separate desktop and CLI `.deb` packages.
- `/proc` to discover listening ports and owning processes.
- Linux user IDs and cgroups to distinguish user processes from services.
- XDG directories for user state.
- Secret Service / libsecret for custom-domain token storage.
- Unix domain sockets and file locks for single-instance activation.
- Desktop launcher integration through a `.desktop` file.

Linux has been tested with Ubuntu GNOME on both X11 and Wayland. Other desktops can
behave differently.

## Linux Desktop Differences

Linux desktops are not all the same. Tray icons, focus behavior, keyrings, and
startup behavior can vary between:

- GNOME on Wayland.
- GNOME on X11.
- KDE Plasma.
- XFCE.
- Cinnamon.
- Other desktop environments.

GhostlyShare can prevent a second instance from running, but bringing the existing
window to the front can still be limited by the desktop environment, especially on
Wayland.

## How To Check Your Linux Desktop

Run:

```bash
echo $XDG_CURRENT_DESKTOP
echo $XDG_SESSION_TYPE
echo $DESKTOP_SESSION
```

Example:

```text
ubuntu:GNOME
wayland
ubuntu
```

or:

```text
ubuntu:GNOME
x11
ubuntu-xorg
```

The `XDG_SESSION_TYPE` value is especially useful when reporting tray or focus
issues.

## Feature Comparison

| Feature | Windows | Ubuntu / Debian Linux |
|:--|:--|:--|
| Random public URLs | Yes | Yes |
| Custom domains | Yes | Yes, requires Secret Service / `secret-tool` |
| App detection | Yes | Yes |
| CLI package | Windows ZIP with `ghs.exe` | Separate `.deb` with `/usr/bin/ghs` |
| Single instance | Yes | Yes |
| Normal close stops tunnels | Yes | Yes |
| Store update flow | Microsoft Store | Manual `.deb` update |
| Startup integration | Packaged startup task | Not automatic by default |
| Tray behavior | Windows shell | Depends on desktop environment |
| Secure token storage | DPAPI | libsecret / Secret Service |

## Current Practical Difference

For normal sharing, Windows and Ubuntu/Debian Linux are very close.

The main remaining user-visible differences are:

- Linux desktop tray and focus behavior can vary by desktop.
- Linux custom-domain storage depends on a working Secret Service keyring.
- Linux updates are currently installed by downloading and installing the newest
  desktop or CLI `.deb`.
- Automatic startup is not the same as the Windows packaged startup task.
