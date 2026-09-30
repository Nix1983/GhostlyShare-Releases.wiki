# Troubleshooting

## My App Does Not Appear

Check that the app is running and listening locally.

On Linux:

```bash
ss -ltnp
```

Or for a known port:

```bash
curl -i http://localhost:3000
```

Things that help GhostlyShare detect your app:

- Use a port above `1024`.
- Serve HTTP or HTTPS.
- Add a meaningful HTML `<title>`.
- Make sure the app is owned by your user account.
- Wait a few seconds after starting the app.
- Try opening the local URL in your browser first.

### Pages With Large Inline Stylesheets

Older versions may miss a running website when its root URL redirects to a page
with substantial inline CSS before the HTML `<title>`. The page can work normally
in your browser while remaining absent from the desktop app list or `ghs scan`.

A fix is planned for version 1.2.9.3 and applies to both the desktop app and CLI on
Windows and Linux. Once a release containing the fix is available, update the
package or packages you use and scan again. Microsoft Store availability may follow
later because Store submission and certification are separate from GitHub releases.

Check the [release notes](https://github.com/Nix1983/GhostlyShare-Releases/blob/main/RELEASE-NOTES.md)
and [available downloads](https://github.com/Nix1983/GhostlyShare-Releases/releases).
No special port, process-name exception, or configuration change is needed for this fix.

## My Simple HTML Page Is Hidden

Add a real HTML title:

```html
<!doctype html>
<html>
<head>
  <title>GhostlyShare Test App</title>
</head>
<body>
  <h1>Hello</h1>
</body>
</html>
```

An `<h1>` alone is weaker than a real `<title>`.

If the owner process is unknown, GhostlyShare requires stronger evidence that the
port is a real local app.

## The Public Link Shows Offline

Check:

- Is the local app still running?
- Does the local URL work in your browser?
- Did the app restart while Go Public was running?
- Did you try refreshing after a few seconds?
- For custom domains, did DNS have time to propagate?

For custom domains, wait longer before assuming failure. DNS and Cloudflare routing
can take time to settle.

## GhostlyShare Stopped My Public Link Automatically

GhostlyShare checks live public links. If the public URL is no longer reachable,
GhostlyShare stops sharing and returns the app to Local Only.

Check:

- Is the local app still running?
- Does the local URL work in your browser?
- Did the computer go to sleep, change Wi-Fi, or switch VPN?
- Did your network, firewall, proxy, or DNS change?

After checking those things, select Go Public again.

With Random mode, the next start usually creates a new public URL. With Custom mode,
GhostlyShare reconnects the same configured hostname.

## Requests Look Higher Than Expected

This can be normal. One browser page load can create many public requests, such as
HTML, JavaScript, CSS, images, API calls, `favicon.ico`, or real-time framework
connections.

The Requests number is a request counter, not a visitor counter.

## Active Users Went Back To Zero

This can be normal for regular web pages and APIs. If there is no new public
activity for about one minute, a visitor is no longer shown as active.

Long-running connections such as WebSockets, server-sent events, or streaming
responses stay active while the connection is open.

## Go Public Takes Longer Than Expected

Go Public waits for Cloudflare tunnel setup, but a URL may still need a few seconds
before every public request works.

This is usually caused by:

- Cloudflare edge routing warming up.
- DNS propagation for custom domains.
- The local app still compiling or restarting.
- Browser or network caching of an early failure.

## Public Links Are Temporarily Limited

If Cloudflare rejects random quick-tunnel creation because too many public links
were created recently, GhostlyShare waits before trying again. The cooldown is 1
hour for the first detected quick-tunnel rate limit, 3 hours for the next
consecutive one, and up to 6 hours after that.

An active cooldown is saved locally and is cleared after a successful tunnel start.
See [Rate Limits and Sessions](Rate-Limits-and-Sessions).

## `cloudflared` Is Still Running

If GhostlyShare is open, this can be normal. GhostlyShare may keep tunnel processes
warm even when forwarding for a link is disabled.

If GhostlyShare was closed normally, `cloudflared` should be stopped.

On Linux, check:

```bash
pgrep -a cloudflared
```

No output means no `cloudflared` process is running.

If GhostlyShare was force-killed, a leftover process can remain. You can stop it
manually:

```bash
pkill cloudflared
```

Use that only if you are not running other Cloudflare tunnels yourself.

## Custom Domain Token Cannot Be Saved on Linux

Check `secret-tool`:

```bash
command -v secret-tool
```

Install it:

```bash
sudo apt update
sudo apt install libsecret-tools
```

If it is installed but saving still fails, your desktop keyring or Secret Service
session may not be available.

## The Tray Icon Does Not Behave Like Windows

Linux tray behavior depends on the desktop environment. GNOME, KDE, XFCE, X11, and
Wayland can all differ.

If the tray window opens in an inconvenient place, open GhostlyShare App Settings,
choose `Window position`, and select `Change`. You can choose top left, top right,
bottom left, or bottom right, and adjust the distance from the screen edge.

GhostlyShare tray window behavior has been tested with Arch Linux KDE Plasma on
Wayland, Kali Linux XFCE on X11, and Ubuntu GNOME on Wayland. Other Linux desktops
and sessions may work too, but they are not explicitly tested. If tray behavior,
focus, or window position does not work correctly on your desktop, please open a bug
report.

Collect this information when reporting an issue:

```bash
echo $XDG_CURRENT_DESKTOP
echo $XDG_SESSION_TYPE
echo $DESKTOP_SESSION
```

## Windows Warns Before Running `ghs.exe`

The Windows CLI ZIP contains a single self-contained `ghs.exe`. Because it is a
direct unsigned executable download, Windows may show a SmartScreen or Microsoft
Defender warning the first time you run it.

Verify that the ZIP came from the official GhostlyShare release page before running
it. If you want the signed desktop install flow, use the Microsoft Store package.

## I Accidentally Started GhostlyShare Twice

GhostlyShare prevents multiple instances for the same user session.

On a second launch, the existing instance should open or activate. On some Linux
desktops, especially Wayland sessions, the desktop may restrict focus stealing. In
that case the second instance still exits, but the existing window may not always
come to the front in the same way as Windows.

## I Still Need Help

If the problem still happens after checking this page, open a GitHub issue:

- [Report a bug](https://github.com/Nix1983/GhostlyShare-Releases/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/Nix1983/GhostlyShare-Releases/issues/new?template=feature_request.yml)

Before posting, remove Cloudflare API tokens, passwords, private URLs, and other
secrets from screenshots or logs.
