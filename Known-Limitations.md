# Known Limitations

GhostlyShare is designed for temporary sharing of local development apps. It is not
production hosting.

## Sharing Requirements

- The selected local app must keep running.
- GhostlyShare must keep running.
- Your computer must stay online.
- The local app must still answer locally while the public link is active.

If the local app restarts or stops, the public link can show an offline response.

## Network Conditions

VPNs, firewalls, proxies, DNS settings, corporate networks, and browser caches can
affect public links.

Cloudflare Quick Tunnel readiness can take a moment. Custom domains can take longer
because DNS and Cloudflare routing need time to settle.

## Security Limits

Password protection protects the public GhostlyShare link, but users should still
avoid exposing sensitive, private, internal, admin, database, or infrastructure
services.

Some system and infrastructure ports are intentionally hidden to reduce the risk of
accidental exposure.

## Platform Differences

Linux app detection can differ from Windows because process metadata, desktop
integration, permissions, and service detection work differently.

Linux tray, focus, keyring, and startup behavior can also vary by desktop environment.
