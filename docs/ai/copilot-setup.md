# Getting Started with GitHub Copilot

## Overview

GitHub Copilot is an AI coding assistant that integrates into your development workflow. There are several ways to use it — this guide covers the primary tools and a recommended setup for our team.

## Primary Tools

### Agency

[Agency](https://aka.ms/agency) is the easiest way for Microsoft engineers to set up and use [GitHub Copilot CLI](https://github.com/features/copilot/cli/) — preloaded with Entra auth, MCP servers, and security policies for how we build code. No configuration required; just install and go.

### VS Code with GitHub Copilot

[VS Code](https://code.visualstudio.com/) with [GitHub Copilot](https://github.com/features/copilot/ai-code-editor) provides inline completions, chat, and agent mode directly in the editor.

## Recommended Setup

> **Note:** Things are changing rapidly in this space. The setup below reflects what works well as of February 2026.

### 1. Install VS Code

1. Download and install [VS Code](https://code.visualstudio.com/) (or [VS Code Insiders](https://code.visualstudio.com/insiders/) for early access to new features).
2. Install the [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) extension from the Extensions marketplace (`Ctrl+Shift+X`, search "GitHub Copilot").
3. Sign in with your GitHub account when prompted.

### 2. Install Agency

Agency is distributed as a standalone CLI. Follow the installation instructions at [aka.ms/agency](https://aka.ms/agency).

Once installed, **restart your terminal** (or restart VS Code if using the integrated terminal) so the new command is on your PATH. Then verify it's available:

```shell
agency --version
```

### 3. Set up a terminal in the editor area

You could run Agency in a standalone terminal (e.g., Windows Terminal), but running it inside VS Code is significantly better:

- **Smart links** — URLs in terminal output open in the browser; file paths open directly in the VS Code editor, including jumping to a specific line number. See [VS Code terminal basics](https://code.visualstudio.com/docs/terminal/basics) for more.
- **Copilot in the terminal** — press `Ctrl+I` to ask Copilot for help with terminal commands without leaving the terminal. (e.g. "how many *.cs files are under this directory, sorted by file size?" => `$files = Get-ChildItem -Path . -Recurse -File -Filter *.cs | Sort-Object -Property Length; $files | Select-Object -Property Length, FullName; $files.Count`)
- **Side-by-side editing** — view and edit files the agent is changing right next to the chat.
- **Built-in git** — see diffs, stage changes, and review history without switching windows.

When working with a coding agent, you'll spend a lot of time in the terminal — the default bottom panel doesn't give it enough space. Instead, open the terminal in the main editor area for a full-screen experience:

1. Open the Command Palette: `Ctrl+Shift+P`
2. Run **Terminal: Create New Terminal in Editor Area**
3. The terminal opens as a full-size editor tab — much more room to chat with the agent.

> **Tip:** Assign a keyboard shortcut so you can open a new editor-area terminal instantly. Go to **File → Preferences → Keyboard Shortcuts** (`Ctrl+K Ctrl+S`), search for `workbench.action.createTerminalEditorSide`, and bind it (e.g., `Ctrl+Alt+T`).

#### Optional: Use PowerShell (pwsh) as your default shell

On Windows, the default terminal may be Command Prompt or Windows PowerShell. For the best experience, switch to [PowerShell (pwsh)](https://github.com/PowerShell/PowerShell):

1. Open the Command Palette: `Ctrl+Shift+P`
2. Search for **Terminal: Select Default Profile**
3. Select **PowerShell** (not "Windows PowerShell" — that's the older version)


#### Optional: Show Copilot chat topics in terminal tab titles

By default, terminal tabs show the shell name. You can configure them to show the current Copilot chat topic instead:

1. Open **File → Preferences → Settings** (`Ctrl+,`)
2. Search for `terminal.integrated.tabs.title`
3. Set the value to `${sequence}`

This lets the Copilot hooks update the tab title dynamically as you work on different topics.

### 4. Run Agency Copilot

In the integrated terminal, start a Copilot session:

```shell
agency copilot
```

This launches an interactive Copilot session with Microsoft-specific defaults, including:

- **Entra authentication** — uses your Microsoft identity automatically
- **Preconfigured MCP servers** — connects to internal tools and services
- **Security baseline** — applies Microsoft development policies

Agency will prompt you to sign in on first use. Follow the browser-based authentication flow to connect your Entra account.

#### Auto-detecting Azure DevOps repos

If your repo's git remote points to `dev.azure.com` or `visualstudio.com`, you can enable the ADO MCP server to give Copilot access to your Azure DevOps project:

```shell
agency copilot --mcp ado
```

This lets Copilot create PRs, manage work items, query pipelines, and more. See [ADO MCP Server](ado-mcp-server.md) for details.

## Optional: PowerShell alias for Agency

If you use PowerShell, you can add an `acp` function to your profile to streamline launching Agency Copilot. This function:

- Automatically enables `--allow-all-tools`
- Auto-detects Azure DevOps repos and adds the `--mcp ado` flag
- Correctly partitions arguments between Agency options and pass-through args

> **Tip:** Put your profile in OneDrive so it travels with you across machines.

```powershell
function acp {
  $agencyOpts = @('copilot')
  $extraArgs = @('--allow-all-tools')

  # Auto-detect ADO repo and enable the ADO MCP
  $remoteUrl = & git remote get-url origin 2>$null
  if ($remoteUrl -match 'dev\.azure\.com|visualstudio\.com') {
    $agencyOpts += '--mcp'
    $agencyOpts += 'ado'
  }

  # Parse agency copilot --help once per session to discover agency-level options
  if (-not $script:__acpValueOpts -or -not $script:__acpFlagOpts) {
    $helpText = agency copilot --help 2>&1 | Out-String
    # Extract the agency options section (before EXTRA_ARGS)
    $agencySection = if ($helpText -match '(?s)^(.+?)EXTRA_ARGS') { $Matches[1] } else { $helpText }
    $script:__acpValueOpts = @()
    $script:__acpFlagOpts = @()
    # Match lines like "      --name <VALUE>" (value opt) or "      --flag" (flag opt)
    # Also handle short opts like "  -p, --prompt <PROMPT>"
    [regex]::Matches($agencySection, '(?m)^\s+(?:(-\w),\s+)?(--[\w-]+)(?:\s+<[^>]+>)?') | ForEach-Object {
      $long = $_.Groups[2].Value
      $short = if ($_.Groups[1].Success) { $_.Groups[1].Value } else { $null }
      $hasValue = $_.Value -match '<[^>]+>'
      if ($hasValue) {
        $script:__acpValueOpts += $long
        if ($short) { $script:__acpValueOpts += $short }
      } else {
        $script:__acpFlagOpts += $long
        if ($short) { $script:__acpFlagOpts += $short }
      }
    }
    # Exclude -h/--help from flag opts so it passes through naturally
    $script:__acpFlagOpts = $script:__acpFlagOpts | Where-Object { $_ -notin @('-h', '--help') }
  }

  # Partition caller args into agency options vs extra (pass-through) args
  $i = 0
  while ($i -lt $args.Count) {
    $a = [string]$args[$i]
    if ($a -in $script:__acpValueOpts) {
      $agencyOpts += $a; $i++
      if ($i -lt $args.Count) { $agencyOpts += $args[$i] }
    } elseif ($a -in $script:__acpFlagOpts) {
      $agencyOpts += $a
    } else {
      $extraArgs += $a
    }
    $i++
  }

  # EXTRA_ARGS (pass-through to underlying engine) must come after agency options
  agency @agencyOpts @extraArgs
}
```

**Usage examples:**

```powershell
# Basic usage — starts Copilot with defaults
acp

# Pass a prompt directly
acp -p "fix the failing tests"

# Use a specific model
acp --model claude-sonnet-4
```

## Related

- [ADO MCP Server](ado-mcp-server.md) — connect Copilot to Azure DevOps
- [Reusable Prompts](reusable-prompts.md) — pre-built workflows for common tasks
