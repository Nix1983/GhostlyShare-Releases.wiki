# Installation and Updates

## Windows

Install GhostlyShare from the Microsoft Store:

[Install GhostlyShare for Windows](https://apps.microsoft.com/detail/9PJ6DBC342GR)

The Windows package is distributed through the Microsoft Store. Updates are handled
by the Store.

If you want the command-line tool, download `GhostlyShareCLI_win-x64.zip` from the
latest GitHub release. The ZIP contains a single self-contained `ghs.exe`.

Because the Windows CLI is a direct unsigned executable download, Windows may show
a SmartScreen or Microsoft Defender warning when you run it. Only run it after
verifying that it came from the official GhostlyShare release page.

## Linux Desktop App on Ubuntu and Debian

Choose this package if you want the graphical GhostlyShare desktop app. It includes
the app window, tray workflow, local app detection, QR code view, password settings,
link lifetime settings, and custom-domain setup screens.

Download the latest desktop `.deb` package:

[Download `GhostlyShare-linux-x64.deb`](https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/GhostlyShare-linux-x64.deb)

Install it with `apt` so dependencies are installed as well:

```bash
wget -O /tmp/GhostlyShare-linux-x64.deb https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/GhostlyShare-linux-x64.deb
sudo apt install /tmp/GhostlyShare-linux-x64.deb
```

Start it from the application launcher, or run:

```bash
ghostlyshare
```

The desktop package installs `/usr/bin/ghostlyshare`. It does not install the
`ghs` command-line tool.

## Linux CLI on Ubuntu and Debian

Choose this package if you want the terminal command for scripts, servers, CI
helpers, or SSH sessions. It does not install the graphical desktop app.

Download the latest CLI `.deb` package:

```bash
wget -O /tmp/GhostlyShareCLI-linux-x64.deb https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/GhostlyShareCLI-linux-x64.deb
sudo apt install /tmp/GhostlyShareCLI-linux-x64.deb
```

Run:

```bash
ghs --help
```

The CLI package installs `/usr/bin/ghs`. It does not install the desktop app.
If you also want the desktop app, install `GhostlyShare-linux-x64.deb` separately.

## Linux Desktop App on Arch Linux

Choose this package if you want the graphical GhostlyShare desktop app on Arch Linux.
It includes the app window, tray workflow, local app detection, QR code view, password
settings, link lifetime settings, and custom-domain setup screens.

Download the latest Arch Linux desktop package:

```bash
wget -O /tmp/ghostlyshare-x86_64.pkg.tar.zst https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/ghostlyshare-x86_64.pkg.tar.zst
```

Install it with `pacman`:

```bash
sudo pacman -U /tmp/ghostlyshare-x86_64.pkg.tar.zst
```

Start it from the application launcher, or run:

```bash
ghostlyshare
```

The desktop package installs `/usr/bin/ghostlyshare`. It does not install the
`ghs` command-line tool.

## Linux CLI on Arch Linux

Choose this package if you want the terminal command for scripts, servers, CI
helpers, or SSH sessions on Arch Linux. It does not install the graphical desktop
app.

Download the latest Arch Linux CLI package:

```bash
wget -O /tmp/ghostlyshare-cli-x86_64.pkg.tar.zst https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/ghostlyshare-cli-x86_64.pkg.tar.zst
```

Install it with `pacman`:

```bash
sudo pacman -U /tmp/ghostlyshare-cli-x86_64.pkg.tar.zst
```

Run:

```bash
ghs --help
```

The CLI package installs `/usr/bin/ghs`. It does not install the desktop app.
If you also want the desktop app, install the desktop package separately.

## Why `apt install ./package.deb` Is Preferred

Use `apt install` instead of plain `dpkg -i` whenever possible.

`apt` installs the package and resolves dependencies. `dpkg -i` only installs the
package file and may leave dependencies missing until you repair them manually.

GhostlyShare's desktop package depends on desktop and system tools such as:

- `libsecret-tools`, used for secure custom-domain token storage.
- `xdg-utils`, used for opening folders and system desktop actions.
- X11 and graphics libraries used by the desktop UI.
- `ca-certificates`, used for HTTPS communication.

The CLI package is lighter than the desktop package and does not require the desktop
UI libraries.

## Updating on Ubuntu, Debian, or Arch Linux

Download the newest package from the latest release and install it again. Desktop and
CLI packages are separate, so update the package you use.

Update the desktop app:

```bash
wget -O /tmp/GhostlyShare-linux-x64.deb https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/GhostlyShare-linux-x64.deb
sudo apt install /tmp/GhostlyShare-linux-x64.deb
```

Update the CLI:

```bash
wget -O /tmp/GhostlyShareCLI-linux-x64.deb https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/GhostlyShareCLI-linux-x64.deb
sudo apt install /tmp/GhostlyShareCLI-linux-x64.deb
```

Update the Arch Linux desktop app:

```bash
wget -O /tmp/ghostlyshare-x86_64.pkg.tar.zst https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/ghostlyshare-x86_64.pkg.tar.zst
sudo pacman -U /tmp/ghostlyshare-x86_64.pkg.tar.zst
```

Update the Arch Linux CLI:

```bash
wget -O /tmp/ghostlyshare-cli-x86_64.pkg.tar.zst https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/ghostlyshare-cli-x86_64.pkg.tar.zst
sudo pacman -U /tmp/ghostlyshare-cli-x86_64.pkg.tar.zst
```

## Uninstalling on Ubuntu, Debian, or Arch Linux

Remove the Ubuntu/Debian desktop app:

```bash
sudo apt remove ghostlyshare
```

Remove the Ubuntu/Debian CLI:

```bash
sudo apt remove ghostlyshare-cli
```

Remove the Arch Linux desktop app:

```bash
sudo pacman -R ghostlyshare
```

Remove the Arch Linux CLI:

```bash
sudo pacman -R ghostlyshare-cli
```

This removes the installed package. User settings, logs, cached Cloudflare binaries,
and keyring secrets may remain in your user profile.

See [Cleanup and Uninstall](Cleanup-and-Uninstall) for more detail about package
files, local app data, cached tunnel files, and stored tokens.

## Where Files Are Stored on Linux

The installed app lives under:

```text
/usr/lib/ghostlyshare
```

The launcher command is:

```text
/usr/bin/ghostlyshare
```

The CLI package installs:

```text
/usr/lib/ghostlyshare-cli
```

The CLI command is:

```text
/usr/bin/ghs
```

User state is stored under the Linux user state directory, usually:

```text
~/.local/state/GhostlyShare
```

If `XDG_STATE_HOME` is set, GhostlyShare uses:

```text
$XDG_STATE_HOME/GhostlyShare
```
