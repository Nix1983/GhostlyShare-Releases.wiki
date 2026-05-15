# Reporting Bugs and Feature Requests

GhostlyShare uses GitHub Issues in this release repository for public bug reports
and user-facing feature requests.

Anyone with a GitHub account can open an issue.

## Report a Bug

Use the bug report form:

[Report a bug](https://github.com/Nix1983/GhostlyShare-Releases/issues/new?template=bug_report.yml)

Good bug reports include:

- Your GhostlyShare version.
- Your platform: Windows or Ubuntu/Debian Linux.
- What you expected to happen.
- What actually happened.
- The smallest steps that reproduce the problem.
- Screenshots when the UI is involved.
- The local URL or port when app detection or Go Public is involved.

Do not include secrets. Remove Cloudflare API tokens, passwords, private URLs,
customer data, and anything else that should not be public.

## Request a Feature

Use the feature request form:

[Request a feature](https://github.com/Nix1983/GhostlyShare-Releases/issues/new?template=feature_request.yml)

The best feature requests explain:

- What you are trying to do.
- Why the current behavior is not enough.
- Which platform is affected.
- What behavior would feel natural in GhostlyShare.

Feature requests should be about user-facing behavior, not private source code or
internal implementation details.

## Before Reporting an App Detection Issue

If GhostlyShare does not show your local app, include:

- The local URL, such as `http://localhost:3000`.
- The command or tool that starts the app.
- Whether the app opens locally in your browser.
- Whether the app serves HTML, JSON, OpenAPI, Swagger, or another response type.
- For HTML apps, whether the page has a meaningful `<title>`.

See [App Detection](App-Detection) for details.

## Before Reporting a Linux Desktop Issue

Linux desktop behavior can vary between GNOME, KDE, XFCE, X11, and Wayland.

Please include this output:

```bash
echo $XDG_CURRENT_DESKTOP
echo $XDG_SESSION_TYPE
echo $DESKTOP_SESSION
```

Also mention whether the issue is about the tray icon, window activation, starting
GhostlyShare twice, custom-domain token storage, or Cloudflare process cleanup.

## Before Reporting a Public Link Issue

For Go Public or custom-domain issues, include:

- Whether Random or Custom was selected.
- Whether the local app was still running.
- Whether the local URL still worked in your browser.
- How long you waited after GhostlyShare showed the public URL.
- Whether the issue changed after waiting or refreshing.

Custom domains can take longer because DNS and Cloudflare routing need time to
settle. A link can be created before every network path is fully ready.

## What Not to Report Publicly

Do not post:

- Cloudflare API tokens.
- Account passwords.
- Private customer data.
- Private tunnel URLs that should not be shared.
- Full logs that contain secrets.

If a screenshot contains sensitive information, blur or remove it before posting.
