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

## Ubuntu and Debian Desktop App

Download the latest desktop `.deb` package:

[Latest Linux release](https://github.com/Nix1983/GhostlyShare-Releases/releases/latest)

Install it with `apt` so dependencies are installed as well:

```bash
wget -O /tmp/GhostlyShare-linux-x64.deb https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/GhostlyShare-linux-x64.deb
sudo apt install /tmp/GhostlyShare-linux-x64.deb
```

Start it from the application launcher, or run:

```bash
ghostlyshare
```

## Ubuntu and Debian CLI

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

## Why `apt install ./package.deb` Is Preferred

Use `apt install` instead of plain `dpkg -i` whenever possible.

`apt` installs the package and resolves dependencies. `dpkg -i` only installs the
package file and may leave dependencies missing until you repair them manually.

GhostlyShare's Linux package depends on desktop and system tools such as:

- `libsecret-tools`, used for secure custom-domain token storage.
- `xdg-utils`, used for opening folders and system desktop actions.
- X11 and graphics libraries used by the desktop UI.
- `ca-certificates`, used for HTTPS communication.

The CLI package is lighter than the desktop package and does not require the desktop
UI libraries.

## Updating on Ubuntu or Debian

Download the newest `.deb` from the latest release and install it again. Desktop and
CLI packages are separate, so update the package you use:

```bash
wget -O /tmp/GhostlyShare-linux-x64.deb https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/GhostlyShare-linux-x64.deb
sudo apt install /tmp/GhostlyShare-linux-x64.deb

wget -O /tmp/GhostlyShareCLI-linux-x64.deb https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/GhostlyShareCLI-linux-x64.deb
sudo apt install /tmp/GhostlyShareCLI-linux-x64.deb
```

## Uninstalling on Ubuntu or Debian

```bash
sudo apt remove ghostlyshare
sudo apt remove ghostlyshare-cli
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
