# App Detection

GhostlyShare tries to show local development apps while hiding local services that
would be risky or confusing to publish.

Detection is intentionally conservative. If GhostlyShare is unsure whether a port is
a real user-facing app, it may hide it.

## What GhostlyShare Looks For

GhostlyShare scans local listening ports and probes them over HTTP and HTTPS. A port
is a good candidate when it has enough evidence that it is a local development app.

GhostlyShare is designed for local web servers, APIs, dashboards, frontend dev
servers, local documentation sites, and similar tools that listen on localhost or
all local interfaces.

Strong signals include:

- A successful HTTP or HTTPS response.
- HTML with a meaningful `<title>`.
- JSON, XML, YAML, OpenAPI, Swagger, or FastAPI style API output.
- Framework fingerprints from tools such as Vite, React, Vue, Angular, Next.js,
  Blazor, ASP.NET Core, ASP.NET development servers, or IIS Express.
- A local redirect from HTTP to HTTPS.
- A known developer process that owns the port.

## Apps That Are Usually Detected Well

These are usually reliable:

- HTTP or HTTPS apps on ports above `1024`.
- Vite, React, Vue, Angular, Next.js, and similar frontend dev servers.
- ASP.NET Core and Blazor development apps.
- IIS Express development apps on Windows.
- Python HTTP servers, including `python3`, `python3.10`, `python3.11`,
  `python3.12`, and similar versioned Python commands on Linux.
- FastAPI, Uvicorn, Flask, Streamlit, and local API servers.
- Development runtimes and tools such as `dotnet`, `node`, `python`, `python3`,
  `python3.12`, `vite`, `npm`, `php`, `ruby`, `rails`, `java`, `uvicorn`,
  `streamlit`, `npx`, `pnpm`, `yarn`, Bun, Deno, Maven, Gradle, Go, Cargo, and
  similar tools.
- APIs with OpenAPI or Swagger documentation.
- Simple HTML pages when they are served by a known development process.

## Why a Meaningful Title Helps

For HTML apps, a real `<title>...</title>` is one of the clearest signals that the
page is a user-facing app.

Good:

```html
<title>Inventory Admin</title>
```

Weak:

```html
<h1>Inventory Admin</h1>
```

An `<h1>` is visible to a browser, but GhostlyShare treats the real HTML title as a
stronger app identity signal.

Generic titles may not help much:

- `Home`
- `Index`
- `Welcome`
- `Untitled`
- `App`
- `Website`

Use a title that identifies the app, not just the page type.

## What May Not Be Detected

GhostlyShare may hide or ignore:

- Ports below `1024`.
- Non-HTTP services such as raw TCP, databases, SSH, SMTP, Redis, or custom binary
  protocols.
- Apps that only bind to an address GhostlyShare cannot reach locally.
- HTTP endpoints that respond but provide no useful app signal.
- Empty HTML pages with no title, no framework signal, and no useful body.
- System services and infrastructure services.
- Printer, VPN, network, service discovery, and operating system helper ports.
- Docker proxy helpers or systemd-owned ports without a strong app signal.
- Services owned by another user, a system account, or a non-interactive session.
- Apps that respond too slowly during the scan window.

## Unknown Process Rule

If GhostlyShare cannot confidently identify the process that owns a port, the app
needs stronger proof from the HTTP response.

For an unknown process, simple `200 OK` plus generic HTML may not be enough. Add one
of these:

- A meaningful `<title>`.
- A recognizable framework app.
- A JSON or API response.
- OpenAPI or Swagger documentation.
- A local HTTP-to-HTTPS redirect with a clear target.

## Known Developer Process Rule

If the owner process is a known development runtime, GhostlyShare is more tolerant.
For example, a simple HTML page served by `python3.12 -m http.server` on Linux can
be shown even if the HTML has no title, because the process itself is a strong
development signal.

## Safety Rule

GhostlyShare does not simply publish every open local port. It checks whether the
port looks safe enough to present to the user.

It is more cautious with:

- System accounts.
- Service processes.
- Missing process metadata.
- Non-interactive processes.
- Weak HTTP responses.

This is why a port can be reachable in a browser but still not appear in
GhostlyShare.
