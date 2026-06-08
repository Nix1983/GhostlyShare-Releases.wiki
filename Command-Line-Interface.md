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
wget -O /tmp/ghostlyshare-cli-x86_64.deb https://github.com/Nix1983/GhostlyShare-Releases/releases/latest/download/ghostlyshare-cli-x86_64.deb
sudo apt install /tmp/ghostlyshare-cli-x86_64.deb
```

The Linux CLI package installs `/usr/bin/ghs`. It does not install the desktop app.
If you want the desktop app, install `ghostlyshare-x86_64.deb` separately.
See [Installation](Installation) for all Windows, DEB, Arch, and RPM packages.

## Basic Commands

```bash
ghs --help
ghs version
ghs scan
ghs scan --json
ghs share 5173
ghs share http://localhost:3000
ghs share 5173 --json
ghs share 5173 --url-only
ghs share 5173 --expires-after 15m
ghs share 5173 --password --password-attempts 5 --password-session-minutes 60
ghs cloudflare login
ghs cloudflare status
ghs doctor
ghs doctor --json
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

The CLI has no background daemon. It does not keep sharing after the `ghs share`
process exits.

If the public link becomes unreachable while `ghs share` is running, GhostlyShare
stops the sharing session cleanly and prints a short message before cleanup
finishes.

There is no `ghs stop`, `ghs list`, or background session management in the current
CLI. The running `ghs share` process is the active sharing session.

If the terminal closes or the process is killed forcefully, GhostlyShare may not
get a chance to run all cleanup steps. For custom domains, that can leave a
temporary Cloudflare DNS record or tunnel behind until it is cleaned up later or
removed manually.

## Custom Domains

Custom domains use your saved Cloudflare API token:

```bash
ghs cloudflare login
ghs share 5173 --custom demo.example.com
```

For custom domains, GhostlyShare:

- Reads your saved Cloudflare token.
- Finds the matching Cloudflare zone.
- Creates the temporary Cloudflare DNS record for the hostname when sharing starts.
- Starts the public tunnel.
- Deletes the DNS record again when sharing stops normally.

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
GHS_SHARE_PASSWORD="secret123" ghs share 5173 --password-env GHS_SHARE_PASSWORD
```

Do not put passwords directly in command-line arguments, because shell history can
store them.

Password rules and options:

- Passwords must be 8 to 32 characters.
- `--password` prompts twice and requires confirmation.
- `--password-env <name>` reads one environment variable and does not echo it.
- `--password` and `--password-env` cannot be combined.
- `--password-attempts <number>` sets how many wrong passwords are allowed from
  the same visitor before lockout. Allowed values are 3 to 10. Default is 3.
- The lockout lasts 5 minutes. A correct password is still blocked while that
  visitor is locked out.
- `--password-session-minutes <number>` sets how long a successful visitor
  password session stays valid. Allowed values are 5 to 1440 minutes. Default is
  30 minutes.

Example with custom password behavior:

```bash
ghs share 5173 --password --password-attempts 5 --password-session-minutes 60
```

The attempt and session options only matter when password protection is enabled
with `--password` or `--password-env`.

## Link Lifetime

Use `--expires-after` to stop sharing automatically after a selected time:

```bash
ghs share 5173 --expires-after 15m
ghs share 5173 --expires-after 1h
ghs share 5173 --expires-after 1d4h15m
ghs share 5173 --expires-after today
```

The timer starts when the public link is ready. When the lifetime expires,
GhostlyShare stops the sharing session and runs the normal cleanup.

Accepted duration units:

- `m`, `min`, `minute`, `minutes`
- `h`, `hour`, `hours`
- `d`, `day`, `days`
- `today`

Durations can be combined, such as `1d4h15m`. The allowed range is 1 minute to
40 days, 23 hours, and 59 minutes. Values above that limit are rejected.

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

In JSON mode, `ghs share` writes newline-delimited JSON events to standard output.
Random URL sharing emits `starting`, `ready`, `stopping`, and `stopped`. Custom
domain sharing also emits `dns_creating`, `dns_ready`, and `dns_deleted`. If the
public link becomes unreachable, JSON mode emits `public_link_unreachable` before
the normal cleanup events. If `--expires-after` is used, the `ready` event includes
the expiration time as `expiresAtUtc`.

In `--url-only` mode, the public URL is the only standard-output line when the
link is ready. Progress and shutdown messages go to standard error.

## Doctor

Use `doctor` to check common sharing prerequisites:

```bash
ghs doctor
```

It checks network, proxy, DNS, loopback, and tunnel readiness. On Linux it can also
help identify missing dependency or certificate issues.

Use JSON for scripts:

```bash
ghs doctor --json
```
