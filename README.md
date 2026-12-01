# e29-tools

Helper scripts for E29 staff. Private: every staff member reads it with their GitHub account in
`E29eu`.

## e29-setup.ps1

Sets up an E29 staff Windows computer: the work apps, Claude Code, the GitHub sign-in and a few
Windows, OneDrive and browser settings. Safe to run again: it checks first and changes only what is
missing.

Open PowerShell (not as administrator), then run:

```powershell
if (-not (Get-Command gh -ea 0)) { winget install --id GitHub.cli -e --scope user --accept-source-agreements --accept-package-agreements; $env:Path += ";$env:LOCALAPPDATA\Microsoft\WinGet\Links" }; gh auth status *>$null; if (-not $?) { gh auth login --web -h github.com -p https }; iex (gh api repos/E29eu/e29-tools/contents/e29-setup.ps1 -H 'Accept: application/vnd.github.raw' | Out-String)
```

It installs the GitHub CLI for you, signs you in to GitHub (press Enter, paste the code shown into
the browser, approve), then runs the setup. Windows asks once for admin rights. Browsers open for
the other sign-ins.

Check only, changes nothing:

```powershell
& ([scriptblock]::Create((gh api repos/E29eu/e29-tools/contents/e29-setup.ps1 -H 'Accept: application/vnd.github.raw' | Out-String))) -Check
```

The log is saved to `%TEMP%\e29-setup.log` and sent to E29 IT. The setup also adds a weekly
scheduled task, `E29 setup check`, that runs the check only. To remove it:
`Unregister-ScheduledTask -TaskName 'E29 setup check'`.
