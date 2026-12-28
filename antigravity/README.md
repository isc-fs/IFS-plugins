# Antigravity Plugins (`isc-fs/IFS-plugins`)

Native Antigravity versions of the four ISC Formula Student plugins (`isc-core`, `isc-pm`, `isc-sponsorship`, `isc-marketing`).

These mirror `../plugins/` with two Antigravity-specific adaptations:
- Each plugin has a root-level `plugin.json` using Antigravity's manifest schema (instead of `.claude-plugin/plugin.json`).
- Skill reference links use portable relative paths (`../../references/...`) instead of `${CLAUDE_PLUGIN_ROOT}/references/...`.

## Install

First, make sure the **Notion MCP** is installed and connected to the ISC FS workspace.

### Windows (PowerShell)

```powershell
git clone https://github.com/isc-fs/IFS-plugins.git
$dst = Join-Path $env:USERPROFILE '.gemini\config\plugins'
New-Item -ItemType Directory -Path $dst -Force | Out-Null
Copy-Item -Path '.\IFS-plugins\antigravity\isc-*' -Destination $dst -Recurse -Force
```

### macOS / Linux (Bash)

```bash
git clone https://github.com/isc-fs/IFS-plugins.git
mkdir -p ~/.gemini/config/plugins
cp -r IFS-plugins/antigravity/isc-* ~/.gemini/config/plugins/
```

The plugins are discovered automatically by Antigravity on your next turn. You can also manage or toggle them under **Customizations / Plugins** (if a newly copied plugin does not appear immediately in the UI, refresh or restart the app).

## Included plugins

| Plugin | Who | Skills |
| --- | --- | --- |
| `isc-core` | Everybody | `onboard-member`, `log-decision`, `handover-pack` |
| `isc-pm` | Board, department heads | `reschedule`, `task-triage`, `season-roadmap`, `board-sync` |
| `isc-sponsorship` | Sponsorship | `prospect-research`, `draft-outreach`, `build-proposal`, `pipeline-review`, `deliverables-check` |
| `isc-marketing` | Marketing, comms | `brand-system`, `content-formats`, `season-content-plan` |
