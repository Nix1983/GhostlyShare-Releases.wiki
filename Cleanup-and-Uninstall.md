# Cleanup and Uninstall

## Ubuntu, Debian, and Arch Linux Uninstall

Remove the installed Ubuntu/Debian desktop package with:

```bash
sudo apt remove ghostlyshare
```

Remove the installed Ubuntu/Debian CLI package with:

```bash
sudo apt remove ghostlyshare-cli
```

Remove the installed Arch Linux desktop package with:

```bash
sudo pacman -R ghostlyshare
```

Remove the installed Arch Linux CLI package with:

```bash
sudo pacman -R ghostlyshare-cli
```

This removes the installed app package. It does not guarantee that all local user
data is removed automatically.

## Package Files vs. Local App Data

Uninstalling the package is different from removing local app data.

Package files are installed system-wide by the Linux package. Local app data is stored
in your user profile and can include settings, logs, cached files, stored custom-domain
token entries, and GhostlyShare-managed `cloudflared` data.

On Linux, user state is usually stored under:

```text
~/.local/state/GhostlyShare
```

If `XDG_STATE_HOME` is set, GhostlyShare uses:

```text
$XDG_STATE_HOME/GhostlyShare
```

Exact files can vary by version and platform.

## Managed Cloudflare Files

GhostlyShare may manage its own downloaded `cloudflared` binary, tunnel cache, token
storage, settings, and logs.

When GhostlyShare closes normally, it attempts to stop the Cloudflare tunnel processes
it started. If the app is force-killed or the computer shuts down abruptly, cleanup
may not finish.

GhostlyShare only removes files and processes it manages. It does not remove
system-wide `cloudflared` installations that you installed separately.

## Before Manual Cleanup

Use cleanup or token-removal options in GhostlyShare settings if they are available.
When deleting files manually, only remove data that clearly belongs to GhostlyShare.

Never post tokens, passwords, private URLs, or logs with secrets in public issues.
