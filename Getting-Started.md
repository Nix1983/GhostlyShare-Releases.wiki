# Getting Started

GhostlyShare watches for local development apps and offers a public link for the
apps that look safe and useful to share.

## Start a Local App

Use any local web app that listens on localhost or all local interfaces.

Example with Python:

```bash
mkdir -p ~/ghostly-test
cd ~/ghostly-test
cat > index.html <<'EOF'
<!doctype html>
<html>
<head>
  <title>GhostlyShare Ubuntu Test</title>
</head>
<body>
  <h1>Hello from Ubuntu</h1>
  <p>GhostlyShare test app</p>
</body>
</html>
EOF
python3 -m http.server 3000
```

Example with Node or Vite:

```bash
npm run dev
```

Example with .NET:

```bash
dotnet run
```

## Open GhostlyShare

On Windows, open GhostlyShare from the Start menu.

On Ubuntu or Debian, open GhostlyShare from the application launcher or run:

```bash
ghostlyshare
```

Detected apps appear automatically. The scan is repeated while GhostlyShare is open.
If you start an app after GhostlyShare is already running, wait a few seconds.

If you prefer a terminal workflow, use the `ghs` CLI instead:

```bash
ghs scan
ghs share 3000
```

See [Command Line Interface](Command-Line-Interface) for CLI installation, custom
domains, password protection, JSON output, and scripting notes.

## Share an App

Choose the app and select Go Public.

GhostlyShare starts a Cloudflare tunnel and shows a public URL. The URL may need a
short time before it answers from every browser or network. This is normal. See
[Going Public](Going-Public).

## Stop Sharing

Use the app card to stop sharing, or close GhostlyShare. When GhostlyShare is closed
normally, it stops its Cloudflare tunnel processes.

If your local app stops while GhostlyShare remains open, GhostlyShare will stop
forwarding requests for that app once it detects that the app is gone. Some tunnel
processes may be kept warm while GhostlyShare is still running, so checking only for
a `cloudflared` process is not the same as checking whether a link is active.

## Recommended First Test

1. Start the Python example above.
2. Open GhostlyShare.
3. Confirm that the app appears with port `3000`.
4. Select Go Public.
5. Open the generated URL.
6. Close GhostlyShare.
7. On Linux, check:

```bash
pgrep -a cloudflared
```

No output means no `cloudflared` process is still running.
