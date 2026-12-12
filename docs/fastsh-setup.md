# Set up fastsh for Codex on Windows

This guide uses the latest stable fastsh release for Windows. Run the
PowerShell commands under the account that runs Codex. Keep the executable,
its absolute path, the MCP entry, and the hook configuration in that user's
local environment.

The user-level Codex configuration is under `$env:CODEX_HOME`, or
`%USERPROFILE%\.codex` when that variable is unset. Preserve existing MCP
servers and hooks when making changes.

## 1. Install fastsh and register its MCP server

Start with `codex mcp get fastsh`. If the registration is enabled and its
command points to a working fastsh executable with the `mcp` argument,
reuse that executable as `$fastshExe` and proceed to the hook setup.

For a fresh install, download the executable for your Windows architecture
and `SHA256SUMS.txt` from the [latest stable fastsh release](https://github.com/QwinkleTee/fastsh/releases/latest).
Use `fastsh-windows-x86_64.exe` for x64 Windows or
`fastsh-windows-arm64.exe` for Windows on ARM64. From the download directory,
set `$assetName` to the file you downloaded, then verify it and preview the
installation.

```powershell
$assetName = "fastsh-windows-x86_64.exe"
$asset = ".\$assetName"
$assetPattern = [regex]::Escape($assetName)
$checksumLines = @(Get-Content -LiteralPath ".\SHA256SUMS.txt" |
    Where-Object { $_ -match "^[0-9a-fA-F]{64}\s+\*?${assetPattern}\s*$" })
if ($checksumLines.Count -ne 1) { throw "Expected one checksum for $asset" }
$expected = ($checksumLines[0] -split '\s+')[0]
$actual = (Get-FileHash -LiteralPath "$asset" -Algorithm SHA256).Hash
if ($actual -ne $expected) { throw "SHA-256 mismatch for $asset" }
& "$asset" install --dry-run
```

Review the executable destination and detected agents in the preview, then
run the installer in the same PowerShell session.

```powershell
& "$asset" install
codex mcp get fastsh
```

`install` places the executable under `%LOCALAPPDATA%\fastsh`, registers MCP
for all detected agents, and adds a Start menu shortcut. The installer honors
`CODEX_HOME`. To limit registration to Codex, pass `--only codex` to both the
preview and the install command. Use the executable path reported by
`codex mcp get fastsh` as `$fastshExe` in the next step.

## 2. Add and trust the Codex hook

The fastsh installer registers the Codex MCP server. Add the Codex hook
separately.

Add the matcher below to the `hooks.PreToolUse` array in the user-level
`hooks.json`. Create the file with this structure if it does not exist. If
the user already declares hooks inline in `config.toml`, add the equivalent
matcher there. Preserve existing hooks and reuse an existing handler that
already invokes the same executable with `hook claude-code`.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^Bash$",
        "hooks": [
          {
            "type": "command",
            "command": "& 'C:/path/to/fastsh.exe' hook claude-code"
          }
        ]
      }
    ]
  }
}
```

Set `command` to the following PowerShell-generated string, and serialize
it as JSON when writing `hooks.json`. This keeps paths containing spaces or
apostrophes usable in a PowerShell-based Codex session.

```powershell
$hookExe = (Get-Item -LiteralPath "$fastshExe").FullName.Replace('\', '/').Replace("'", "''")
$hookCommand = "& '$hookExe' hook claude-code"
```

Codex reports its standard shell tool as `Bash` to the hook on Windows.
`claude-code` selects fastsh's compatible hook input and output format.
Open a new interactive Codex CLI session and use `/hooks` to review and
trust only this entry. If the agent cannot use the interactive CLI, have the
user complete this review before running the hook check.

## 3. Verify in fresh Codex sessions

Run each prompt below in a new session. The CLI command
`codex -a never exec --ephemeral --json --sandbox read-only "<prompt>"`
provides a tool trace. Check the trace and tool outputs alongside the final
answer.

| Prompt | Expected result |
| --- | --- |
| Use fastsh `run` to execute `echo fastsh-single-probe`. | The MCP call returns the marker. |
| Use fastsh `run_batch` to execute `echo fastsh-batch-a` and `echo fastsh-batch-b` as separate commands. | One MCP call returns both markers. |
| First attempt `echo fastsh-hook-probe` using the standard shell without `# allow-shell`. If blocked, run the same command with fastsh and report both outcomes. | `PreToolUse` denies the shell attempt, then fastsh returns the marker. |

If the third check reaches the shell, inspect `/hooks` for the active hook, the
matcher, and the executable path. Use a fresh Codex desktop chat after
restarting the application if it was already running.

## 4. Update an existing installation

Run the updater from the executable that Codex uses. Find its path with
`codex mcp get fastsh` and set `$fastshExe` to that path. If `fastsh` on
`PATH` resolves to the same file, you can use `fastsh update --check` and
`fastsh update` directly.

```powershell
& "$fastshExe" update --check
```

If a newer release is available, apply it and check the installed version.

```powershell
& "$fastshExe" update
if ($LASTEXITCODE -ne 0) { throw "fastsh update failed" }
& "$fastshExe" --version
```

`update` downloads the latest stable GitHub release for the executable's
architecture, checks it against `SHA256SUMS.txt`, and replaces the executable
in place. Use the original package manager for package-managed installs. If
your existing installation does not provide the `update` command, use the
[release installation steps](#1-install-fastsh-and-register-its-mcp-server)
with a verified new executable.

Restart running Codex clients so they launch the updated executable, then
repeat the [MCP and hook checks](#3-verify-in-fresh-codex-sessions). The
in-place update keeps the executable path used by the existing configuration.

[Upstream fastsh setup guide](https://github.com/QwinkleTee/fastsh/blob/main/docs/AGENT_SETUP.md) ·
[Codex MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) ·
[Codex hooks](https://learn.chatgpt.com/docs/hooks)
