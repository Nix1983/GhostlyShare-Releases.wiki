# Going Public

Go Public starts a Cloudflare tunnel and connects a public URL to your local app.

## What Happens When You Select Go Public

GhostlyShare:

1. Checks whether the selected local app is still known.
2. Ensures the Cloudflare tunnel binary is available and verified.
3. Starts a local proxy that forwards public traffic to your app.
4. Starts `cloudflared`.
5. Waits until Cloudflare reports a public URL.
6. Shows the URL in the app card.
7. Checks that the public link stays reachable while it is live.

The public URL is ready only after several systems agree with each other: your local
app, GhostlyShare's local proxy, `cloudflared`, Cloudflare's edge, and sometimes
DNS.

## Why the Link May Not Work Immediately

Getting a URL from Cloudflare is not always the same as every browser being able to
load it instantly.

Short delays can happen because:

- `cloudflared` has created the tunnel but Cloudflare edge routing is still warming
  up.
- The local app is still compiling or restarting.
- GhostlyShare's local proxy is ready, but the first public request arrives before
  the origin app responds cleanly.
- Your browser or network caches an early failure.
- For custom domains, DNS and Cloudflare routing may need more time.

For random `trycloudflare.com` URLs, delays are usually seconds.

For custom domains, delays can be longer because DNS records and Cloudflare tunnel
routes have to propagate.

## What To Do If the Link Is Slow

Wait a few seconds and refresh. For custom domains, wait longer before assuming the
setup failed.

Useful checks:

- Confirm the local app still works locally.
- Open the app's local URL in your browser.
- Copy the public URL and try a fresh browser tab.
- If using a custom domain, wait for DNS to settle.
- Stop sharing and select Go Public again if the local app restarted during setup.

## Automatic Public Link Checks

After a link is live, GhostlyShare keeps checking whether the public URL is still
reachable.

If the public link becomes unreachable, GhostlyShare stops sharing it automatically
and returns the app card to Local Only. In the desktop app, you will see a short
warning. In the CLI, the running `ghs share` command stops cleanly with a message.

This can happen when:

- The local app stops or restarts.
- Your computer goes to sleep.
- Wi-Fi, VPN, DNS, or the network changes.
- The Cloudflare tunnel or public route is no longer reachable.

When this happens, check that the local app still works, check your network, and
select Go Public again when you are ready.

With Random mode, starting again usually creates a new public URL. With Custom mode,
GhostlyShare reconnects the same configured hostname.

## Live Statistics

While a public link is live, the desktop app can show simple statistics for the
current sharing session:

- Requests.
- Visitors.
- Active users.

These numbers are quick user feedback. A single browser visit can create several
requests, and normal web pages can become inactive after about one minute without
new public activity. See [Traffic Statistics](Traffic-Statistics) for details.

## Random URLs

Random mode uses a Cloudflare quick tunnel. GhostlyShare displays a generated URL
under `trycloudflare.com`.

Random URLs are convenient for quick sharing. They are temporary and should not be
treated as permanent app addresses.

Random URLs work without a GhostlyShare account, custom domain, or Cloudflare setup.

If Cloudflare rate-limits quick-tunnel creation, GhostlyShare pauses random URL
starts locally before trying again. The first cooldown is 1 hour, then 3 hours, then
up to 6 hours for later consecutive rate limits. See
[Rate Limits and Sessions](Rate-Limits-and-Sessions).

## Custom URLs

Custom mode uses your Cloudflare account to create or reuse a managed tunnel and DNS
record for your selected hostname.

Custom URLs are better when you want a stable hostname such as:

```text
demo.example.com
```

Custom URLs depend on your Cloudflare token, zone permissions, DNS records, and
Cloudflare tunnel routing.

## Password Protection

If password protection is enabled, visitors must enter the password before
GhostlyShare forwards traffic to the local app. In the desktop app, you can enable,
change, or remove password protection before going public or while the link is
already live.

Use it for private demos, temporary reviews, and quick tests. Do not share the
password publicly, and do not use password protection as a reason to expose sensitive
or internal services.

By default, a successful visitor password session lasts 30 minutes. Failed password
attempts are locked for 5 minutes after the configured limit is reached. See
[Password Protection](Password-Protection) for the exact visitor flow.

When password settings are changed while a desktop link is live, the change applies
immediately and existing visitor password cookies for the old settings stop working.

## Link Lifetime

You can choose an optional link lifetime before going public. In the desktop app,
you can also change or remove the lifetime while the link is live. When a lifetime
is active, GhostlyShare automatically stops sharing the public link after the
selected time.

Common choices include 15 minutes, 30 minutes, 1 hour, 3 hours, 1 day, Today, or a
custom duration. Custom values can be up to 40 days, 23 hours, and 59 minutes.

The timer starts when the public link successfully goes online. If you stop sharing
manually, the timer is cancelled. If you start sharing again later, a new timer
starts from the selected lifetime.

If you change the lifetime while the desktop link is live, GhostlyShare replaces
the current timer for that live link.

See [Link Lifetime](Link-Lifetime) for desktop and CLI examples.

## What Happens When You Stop Sharing

When you stop sharing from an app card, GhostlyShare disables forwarding for that
public URL.

When GhostlyShare is closed normally, it stops its Cloudflare tunnel processes.

If GhostlyShare is force-killed or the machine loses power, the app may not get a
chance to clean up. In that case, old tunnel processes can remain until they exit or
are killed manually.

## Why a Local App Can Go Offline While a Tunnel Process Still Exists

GhostlyShare can keep tunnel processes warm while it is still running. This makes
resuming sharing faster.

That means:

- A `cloudflared` process existing does not always mean the public link is active.
- A stopped app may make the public URL show an offline response.
- Closing GhostlyShare normally should stop the Cloudflare processes.

GhostlyShare allows up to 3 public apps at the same time. If all 3 are active, stop
one before sharing another. If warm but inactive tunnel slots are full, GhostlyShare
may stop the oldest inactive one to make room.
