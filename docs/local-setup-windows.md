# Local setup on Windows

How to run Gitdeck from a fresh checkout on Windows, reusing an existing GitHub CLI login.

## Prerequisites

- Node.js 20 or newer and npm.
- GitHub CLI (`gh`) authenticated against `github.com`.

```powershell
gh auth status
```

The `repo`, `read:org` and `project` scopes are required for repositories, issues and pull requests:

```powershell
gh auth refresh -h github.com -s repo,read:org,project
```

## Install and build

```powershell
npm ci
npm run build
```

`npm run build` writes the bundled server to `dist/server.js` and the SPA to `dist/client/`.

## Start

Use the `gh-cli` auth mode so the server reads the token from `gh auth token` instead of the OAuth device flow:

```powershell
$env:GH_AUTH_MODE = "gh-cli"
npm start
```

Open <http://127.0.0.1:8765>. The server prints `Auth mode: gh-cli` on startup.

To keep the server running after the shell closes, start it detached:

```powershell
$env:GH_AUTH_MODE = "gh-cli"
Start-Process node -ArgumentList "dist/server.js" `
  -WorkingDirectory "C:\apps\gitdeck" `
  -RedirectStandardOutput "$env:TEMP\gitdeck.out.log" `
  -RedirectStandardError "$env:TEMP\gitdeck.err.log" `
  -WindowStyle Hidden
```

## Stop

Stop the process listening on the default port:

```powershell
Get-NetTCPConnection -LocalPort 8765 -State Listen |
  ForEach-Object { Stop-Process -Id $_.OwningProcess }
```

## Development mode

```powershell
$env:GH_AUTH_MODE = "gh-cli"
npm run dev
```

The Vite dev server serves the UI on <http://127.0.0.1:5173> and proxies `/api` to the backend on port 8765.

## Data and configuration

- Cached dashboard snapshots: `%USERPROFILE%\.gitdeck\snapshots.json`.
- No GitHub token is written to disk in `gh-cli` mode; the token stays in the `gh` credential store.
- Optional environment variables (`PORT`, `HOST`, `OPENAI_API_KEY`, GitLab OAuth) are documented in the [README](../README.md#configuration).

## Known issue: tests on Node 26

`npm test` fails under Node.js 26 with `TypeError: Cannot read properties of undefined (reading 'clear')` in tests that use `localStorage`. Node 26 exposes an experimental `localStorage` global that shadows the jsdom implementation. Run the suite with Node.js 22 or 24 (the version the build targets) until the test environment handles this.
