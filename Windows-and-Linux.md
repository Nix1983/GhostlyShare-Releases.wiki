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

Public Linux packages are available for Debian-based `.deb` systems, Arch Linux
`.pkg.tar.zst` systems, and RPM-based systems such as Fedora, openSUSE, RHEL,
Rocky Linux, and AlmaLinux.

Linux uses:

- Separate desktop and CLI packages.
- `/proc` to discover listening ports and owning processes.
- Linux user IDs and cgroups to distinguish user processes from services.
- XDG directories for user state.
- Secret Service / libsecret for custom-domain token storage.
- Unix domain sockets and file locks for single-instance activation.
- Desktop launcher integration through a `.desktop` file.

Linux desktop behavior has been tested with:

| System | Desktop | Session |
|:--|:--|:--|
| Arch Linux | KDE Plasma | Wayland |
| Kali Linux | XFCE | X11 |
| Ubuntu | GNOME | Wayland |

Other Linux desktops and sessions may work too, but they are not explicitly tested.
If tray behavior, focus, or window position does not work correctly on your desktop,
please open a bug report.

On Fedora GNOME and other GNOME-based desktops, tray/AppIndicator behavior can
depend on the desktop version and installed shell extensions. If the tray icon,
focus behavior, or window placement behaves differently from another Linux desktop,
include your GNOME and session details in the bug report.

## Linux Desktop Differences

Linux desktops are not all the same. Tray icons, focus behavior, keyrings, and
startup behavior can vary between:

- GNOME on Wayland.
- GNOME on X11.
- KDE Plasma.
- XFCE.
- Cinnamon.
- Other desktop environments.

If the tray window opens in an inconvenient place, open GhostlyShare App Settings,
choose `Window position`, and select `Change`. You can choose top left, top right,
bottom left, or bottom right, and adjust the distance from the screen edge.

GhostlyShare can prevent a second instance from running, but bringing the existing
window to the front can still be limited by the desktop environment, especially on
Wayland.

## How To Check Your Linux Desktop

Run:

```bash
cat /etc/os-release
uname -a
echo $XDG_CURRENT_DESKTOP
echo $DESKTOP_SESSION
echo $XDG_SESSION_TYPE
loginctl show-session "$XDG_SESSION_ID" -p Type -p Desktop -p Name
ghostlyshare
```

Example:

```text
KDE
wayland
/usr/share/wayland-sessions/plasma.desktop
```

or:

```text
XFCE
x11
lightdm-xsession
```

or:

```text
ubuntu:GNOME
wayland
ubuntu
```

The `XDG_SESSION_TYPE` value is especially useful when reporting tray or focus
issues.

## Feature Comparison

| Feature | Windows | Linux |
|:--|:--|:--|
| Random public URLs | Yes | Yes |
| Custom domains | Yes | Yes, requires Secret Service / `secret-tool` |
| App detection | Yes | Yes |
| CLI package | Windows ZIP with `ghs.exe` | Separate package with `/usr/bin/ghs` |
| Single instance | Yes | Yes |
| Normal close stops tunnels | Yes | Yes |
| Store update flow | Microsoft Store | Manual package update |
| Startup integration | Packaged startup task | Not automatic by default |
| Tray behavior | Windows shell | Depends on desktop environment |
| Secure token storage | DPAPI | libsecret / Secret Service |

## Current Practical Difference

For normal sharing, Windows and Linux are very close.

The main remaining user-visible differences are:

- Linux desktop tray and focus behavior can vary by desktop.
- Linux custom-domain storage depends on a working Secret Service keyring.
- Linux updates are currently installed by downloading and installing the newest
  desktop or CLI package.
- Automatic startup is not the same as the Windows packaged startup task.
