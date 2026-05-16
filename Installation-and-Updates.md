# Installation and Updates

## Windows

Install GhostlyShare from the Microsoft Store:

[Install GhostlyShare for Windows](https://apps.microsoft.com/detail/9PJ6DBC342GR)

The Windows package is distributed through the Microsoft Store. Updates are handled
by the Store.

## Ubuntu and Debian

Download the latest `.deb` package:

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

## Why `apt install ./package.deb` Is Preferred

Use `apt install` instead of plain `dpkg -i` whenever possible.

`apt` installs the package and resolves dependencies. `dpkg -i` only installs the
package file and may leave dependencies missing until you repair them manually.

GhostlyShare's Linux package depends on desktop and system tools such as:

- `libsecret-tools`, used for secure custom-domain token storage.
- `xdg-utils`, used for opening folders and system desktop actions.
- X11 and graphics libraries used by the desktop UI.
- `ca-certificates`, used for HTTPS communication.

## Updating on Ubuntu or Debian

Download the newest `.deb` from the latest release and install it again:

```bash
wget -O /tmp/GhostlyShare-linux-x64.deb https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/GhostlyShare-linux-x64.deb
sudo apt install /tmp/GhostlyShare-linux-x64.deb
```

## Uninstalling on Ubuntu or Debian

```bash
sudo apt remove ghostlyshare
```

This removes the installed app. User settings, logs, cached Cloudflare binaries,
and desktop keyring secrets may remain in your user profile.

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

User state is stored under the Linux user state directory, usually:

```text
~/.local/state/GhostlyShare
```

If `XDG_STATE_HOME` is set, GhostlyShare uses:

```text
$XDG_STATE_HOME/GhostlyShare
```
