# Security and Privacy

Public GhostlyShare links expose the selected local app to the internet.

Only expose apps you own, trust, and are allowed to share. Public links are useful
for demos, temporary reviews, webhook testing, and quick device testing, but they
should still be treated carefully.

## Do Not Expose Sensitive Services

Do not expose:

- Private admin panels.
- Company-internal systems.
- Database tools.
- Operating system or router services.
- Infrastructure, VPN, printer, or proxy services.
- Anything that contains private customer, company, or personal data.

GhostlyShare intentionally hides some system and infrastructure ports to reduce the
chance of accidental exposure.

## Password Protection

Password protection protects the GhostlyShare public link. When it is enabled,
visitors must enter the password before GhostlyShare forwards traffic to the local
app.

This is useful for private demos and temporary testing, but the local app should
still be treated carefully. Password protection is not a full user-management system
and does not replace careful sharing.

## Public Issues

Never post these in public GitHub issues:

- Cloudflare API tokens.
- Passwords.
- Private public URLs.
- Logs that contain secrets.
- Customer or company data.

Remove or redact secrets before posting logs or examples.
