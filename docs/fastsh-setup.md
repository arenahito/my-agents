# Set up fastsh for Codex on Windows

This guide uses the latest stable fastsh release for Windows. Run the
PowerShell commands under the account that runs Codex. Keep the executable,
its absolute path, and the MCP entry in that user's local environment.

The user-level Codex configuration is under `$env:CODEX_HOME`, or
`%USERPROFILE%\.codex` when that variable is unset. Preserve existing MCP
servers and unrelated hooks when making changes.

If you followed an earlier version of this guide, remove only the
`PreToolUse` handler that invokes `fastsh.exe hook claude-code` from
`hooks.json` or inline `config.toml`. Remove its matcher if empty. Keep
`[mcp_servers.fastsh]` and restart Codex to load the change.

## 1. Install fastsh and register its MCP server

Start with `codex mcp get fastsh`. If the registration is enabled and its
command points to a working fastsh executable with the `mcp` argument,
skip to [verification](#2-verify-in-fresh-codex-sessions).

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
preview and the install command.

## 2. Verify in fresh Codex sessions

Run each prompt below in a new session. The CLI command
`codex -a never exec --ephemeral --json --sandbox read-only "<prompt>"`
provides a tool trace. Check the trace and tool outputs alongside the final
answer.

| Prompt | Expected result |
| --- | --- |
| Use fastsh `run` to execute `echo fastsh-single-probe`. | The MCP call returns the marker. |
| Use fastsh `run_batch` to execute `echo fastsh-batch-a` and `echo fastsh-batch-b` as separate commands. | One MCP call returns both markers. |

Use a fresh Codex desktop chat after restarting the application if it was
already running.

## 3. Update an existing installation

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
repeat the [MCP checks](#2-verify-in-fresh-codex-sessions). The
in-place update keeps the executable path used by the existing configuration.

[Upstream fastsh setup guide](https://github.com/QwinkleTee/fastsh/blob/main/docs/AGENT_SETUP.md) ·
[Codex MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) ·
[Codex hooks](https://learn.chatgpt.com/docs/hooks)
