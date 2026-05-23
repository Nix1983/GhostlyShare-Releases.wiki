# Command Line Interface

GhostlyShare includes a command-line tool named `ghs`.

The CLI is for terminal, server, and script workflows. It is not a replacement for
the desktop app, and it is not a background daemon. When you run `ghs share`, that
terminal process keeps the public link alive.

## Install

Windows:

- Download `GhostlyShareCLI_win-x64.zip` from the latest release.
- Extract the ZIP.
- Run `ghs.exe` from that folder, or place it somewhere on your `PATH`.

The Windows CLI ZIP contains a single self-contained `ghs.exe`. Because it is a
direct unsigned executable download, Windows may show a SmartScreen or Microsoft
Defender warning when you run it. Only run it after verifying that you downloaded it
from the official GhostlyShare release page.

Ubuntu and Debian:

```bash
wget -O /tmp/GhostlyShareCLI-linux-x64.deb https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/GhostlyShareCLI-linux-x64.deb
sudo apt install /tmp/GhostlyShareCLI-linux-x64.deb
```

The Linux CLI package installs `/usr/bin/ghs`. It does not install the desktop app.
If you want the desktop app, install `GhostlyShare-linux-x64.deb` separately.

## Basic Commands

```bash
ghs --help
ghs version
ghs scan
ghs share 5173
ghs share http://localhost:3000
ghs doctor
```

Cloudflare custom-domain token commands:

```bash
ghs cloudflare login
ghs cloudflare status
ghs cloudflare logout
```

## Scan Local Apps

Use `scan` to find local apps that GhostlyShare can share:

```bash
ghs scan
```

For scripts, use JSON output:

```bash
ghs scan --json
```

In JSON mode, standard output is intended to be machine readable.

## Share a Local App

Share by port:

```bash
ghs share 5173
```

Share by local URL:

```bash
ghs share http://localhost:3000
```

The command stays open while sharing is active. Press `Ctrl+C` to stop sharing.
GhostlyShare then stops the tunnel and cleans up the public link.

There is no `ghs stop`, `ghs list`, or background session management in the current
CLI. The running `ghs share` process is the active sharing session.

## Custom Domains

Custom domains use your saved Cloudflare API token:

```bash
ghs cloudflare login
ghs share 5173 --custom demo.example.com
```

For custom domains, GhostlyShare:

- Reads your saved Cloudflare token.
- Finds the matching Cloudflare zone.
- Creates or updates the DNS record for the hostname.
- Starts the public tunnel.
- Deletes the DNS record again when sharing stops.

Custom domains are temporary by design. Keep `ghs share` running while you want the
hostname to work.

Do not pass Cloudflare API tokens as command-line arguments. Use
`ghs cloudflare login` so GhostlyShare can store the token securely.

## Password Protection

Prompt securely for a password:

```bash
ghs share 5173 --password
```

Read the password from an environment variable for scripts:

```bash
GHS_SHARE_PASSWORD="secret" ghs share 5173 --password-env GHS_SHARE_PASSWORD
```

Do not put passwords directly in command-line arguments, because shell history can
store them.

## Script Output

JSON event output:

```bash
ghs share 5173 --json
```

Only print the public URL when it is ready:

```bash
ghs share 5173 --url-only
```

`--json` and `--url-only` cannot be combined.

## Doctor

Use `doctor` to check common sharing prerequisites:

```bash
ghs doctor
```

It checks network, proxy, DNS, loopback, and tunnel readiness. On Linux it can also
help identify missing dependency or certificate issues.
