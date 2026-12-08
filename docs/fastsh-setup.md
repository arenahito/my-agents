# Set up fastsh for Codex on Windows

This guide configures fastsh for the current Windows user. Run the PowerShell
commands under the account that runs Codex. Keep the executable, its absolute
path, the MCP entry, and the hook configuration in that user's local environment.

The user-level Codex configuration is under `$env:CODEX_HOME`, or
`%USERPROFILE%\.codex` when that variable is unset. Preserve existing MCP
servers and hooks when making changes.

## 1. Install fastsh and register its MCP server

Start with `codex mcp get fastsh`. If the registration is enabled and its
command points to a working fastsh executable with the `mcp` argument,
reuse that executable as `$fastshExe` and proceed to the hook setup.

For a fresh install, download `fastsh-windows-x86_64.exe` and `SHA256SUMS.txt`
from the same [fastsh release](https://github.com/QwinkleTee/fastsh/releases).
Run the following from the download directory to verify the release and preview
where the installer would write.

```powershell
$asset = ".\fastsh-windows-x86_64.exe"
$checksumLines = @(Get-Content -LiteralPath ".\SHA256SUMS.txt" |
    Where-Object { $_ -match '^[0-9a-fA-F]{64}\s+\*?fastsh-windows-x86_64\.exe\s*$' })
if ($checksumLines.Count -ne 1) { throw "Expected one checksum for $asset" }
$expected = ($checksumLines[0] -split '\s+')[0]
$actual = (Get-FileHash -LiteralPath "$asset" -Algorithm SHA256).Hash
if ($actual -ne $expected) { throw "SHA-256 mismatch for $asset" }
& "$asset" install --dry-run
```

Review the executable destination and detected agents in the preview, then run
the installer from the same directory.

```powershell
& ".\fastsh-windows-x86_64.exe" install
codex mcp get fastsh
```

`install` places the executable under `%LOCALAPPDATA%\fastsh`, registers MCP
for every detected agent, and adds a Start menu shortcut. Use the executable
path reported by `codex mcp get fastsh` as `$fastshExe` in the next step.
If Codex uses a custom `CODEX_HOME` and the registration is missing, compare
the active configuration path with the path shown in the install preview.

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

[Upstream fastsh setup guide](https://github.com/QwinkleTee/fastsh/blob/main/docs/AGENT_SETUP.md) ·
[Codex MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) ·
[Codex hooks](https://learn.chatgpt.com/docs/hooks)
