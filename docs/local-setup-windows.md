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

## Start automatically at logon

A per-user scheduled task can start the server after sign-in. It launches the built server through a hidden wrapper, so no console window appears.

Files (created outside the repository):

- `%LOCALAPPDATA%\Gitdeck\start-gitdeck.ps1` — skips when port 8765 is already in use, sets `GH_AUTH_MODE=gh-cli`, runs `node dist/server.js`.
- `%LOCALAPPDATA%\Gitdeck\start-gitdeck.vbs` — starts the PowerShell script with no window and waits for it, so the task tracks the server's lifetime.
- Logs: `%LOCALAPPDATA%\Gitdeck\logs\launcher.log`, `server.out.log`, `server.err.log`.

Register the task (current user, no administrator required):

```powershell
$vbs = Join-Path $env:LOCALAPPDATA "Gitdeck\start-gitdeck.vbs"
$action = New-ScheduledTaskAction -Execute "C:\Windows\System32\wscript.exe" -Argument ('"' + $vbs + '"')
$trigger = New-ScheduledTaskTrigger -AtLogOn -User "$env:USERDOMAIN\$env:USERNAME"
$trigger.Delay = "PT20S"
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries `
  -DontStopOnIdleEnd -StartWhenAvailable -ExecutionTimeLimit ([TimeSpan]::Zero) `
  -RestartCount 3 -RestartInterval (New-TimeSpan -Minutes 1) -MultipleInstances IgnoreNew
$principal = New-ScheduledTaskPrincipal -UserId "$env:USERDOMAIN\$env:USERNAME" -LogonType Interactive -RunLevel Limited
Register-ScheduledTask -TaskName "Gitdeck" -Description "Start the Gitdeck local dashboard at logon" `
  -Action $action -Trigger $trigger -Settings $settings -Principal $principal
```

Manage it with `Get-ScheduledTask -TaskName Gitdeck`, `Start-ScheduledTask -TaskName Gitdeck`, `Stop-ScheduledTask -TaskName Gitdeck`, `Disable-ScheduledTask -TaskName Gitdeck`, or remove it entirely with `Unregister-ScheduledTask -TaskName Gitdeck`.

The task runs `dist/server.js`, so run `npm run build` after updating the source; the running instance keeps the old bundle until it is restarted.

## Launch from Windows Search

A Start menu shortcut named **Gitdeck** makes the dashboard searchable from the Start menu and the Run dialog. It opens the UI in a dedicated Chrome app window (chromeless), starting the server first when it is not running.

Files (created outside the repository):

- `%LOCALAPPDATA%\Programs\Gitdeck\open-gitdeck.vbs` — waits for `http://127.0.0.1:8765/api/auth/status`, asks the `Gitdeck` scheduled task to start the server when needed, then opens Chrome with `--app=http://127.0.0.1:8765/` (falls back to the default browser when Chrome is not installed).
- `%LOCALAPPDATA%\Programs\Gitdeck\gitdeck.cmd` — shim so `gitdeck` also works from a terminal once the folder is on `PATH`.
- `%LOCALAPPDATA%\Programs\Gitdeck\gitdeck.ico` — shortcut icon.
- `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Gitdeck.lnk` — the shortcut itself.

Recreate the shortcut:

```powershell
$dir = Join-Path $env:LOCALAPPDATA "Programs\Gitdeck"
$lnk = Join-Path $env:APPDATA "Microsoft\Windows\Start Menu\Programs\Gitdeck.lnk"
$ws = New-Object -ComObject WScript.Shell
$sc = $ws.CreateShortcut($lnk)
$sc.TargetPath = "$env:WINDIR\System32\wscript.exe"
$sc.Arguments = '"' + (Join-Path $dir "open-gitdeck.vbs") + '"'
$sc.WorkingDirectory = $dir
$sc.Description = "Gitdeck - local dashboard for GitHub repositories, issues and pull requests"
$sc.IconLocation = (Join-Path $dir "gitdeck.ico") + ",0"
$sc.Save()

$userPath = [Environment]::GetEnvironmentVariable("PATH", "User")
if ($userPath -notlike "*$dir*") {
  [Environment]::SetEnvironmentVariable("PATH", "$dir;$userPath", "User")
}
```

Windows Search indexes Start menu shortcuts, so the entry appears after the index catches up. Remove it by deleting the `.lnk`; the files under `%LOCALAPPDATA%\Programs\Gitdeck` can be deleted separately.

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
