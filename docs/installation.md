# Installation Guide

The skills in this repo follow the [Agent Skills](https://agentskills.io) open format. Below are install paths and verification steps for the most common clients.

> **Prerequisite:** the `trendradar` MCP server must be connected so the skills can call `mcp__trendradar__*` tools. Without it, skills work in degraded mode (web search only).

## Per-client install

### Claude Code (CLI / IDE / desktop)

```bash
# Global (available in every project)
mkdir -p ~/.claude/skills
ln -s "$(pwd)/trend-monitor"     ~/.claude/skills/trend-monitor
ln -s "$(pwd)/trend-deep-dive"   ~/.claude/skills/trend-deep-dive
ln -s "$(pwd)/trend-alert"       ~/.claude/skills/trend-alert
ln -s "$(pwd)/viral-forge"       ~/.claude/skills/viral-forge
ln -s "$(pwd)/trend-report"      ~/.claude/skills/trend-report

# Project-only
cp -r trend-monitor /path/to/project/.claude/skills/
```

Verify: in a chat, type `/skills` — the five skills should appear.

### OpenAI Codex CLI

```bash
mkdir -p ~/.codex/skills
ln -s "$(pwd)/trend-monitor" ~/.codex/skills/trend-monitor
# (repeat for each skill)
```

Docs: <https://developers.openai.com/codex/skills/>

### Cursor

Drop skill folders into `.cursor/skills/` at the project root, or use Cursor settings → *Skills* → *Add directory*. Reference: <https://cursor.com/docs/context/skills>.

### VS Code (GitHub Copilot)

Default skill path: `.agents/skills/` at the workspace root.

```bash
mkdir -p .agents/skills
cp -r trend-monitor .agents/skills/
# (repeat)
```

Then open Copilot Chat, switch to **Agent** mode, type `/skills` to confirm. Reference: <https://code.visualstudio.com/docs/copilot/customization/agent-skills>.

### Gemini CLI

```bash
mkdir -p ~/.gemini/skills
ln -s "$(pwd)/trend-monitor" ~/.gemini/skills/trend-monitor
# (repeat)
```

Reference: <https://geminicli.com/docs/cli/skills/>.

### OpenCode / Goose / Roo Code / Kiro / Workshop / Factory / Letta / others

These clients also support the open Agent Skills format. Install paths vary; consult each project's docs (linked from <https://agentskills.io/clients>). The skill folders themselves work unchanged.

## Configure the `trendradar` MCP server

Skills assume tools named `mcp__trendradar__*` are available. Add the MCP server to your client's MCP config. Example for Claude Code (`~/.claude/mcp.json`):

```json
{
  "mcpServers": {
    "trendradar": {
      "command": "trendradar-mcp",
      "env": {
        "TRENDRADAR_TOKEN": "<your-token>"
      }
    }
  }
}
```

Adjust `command` / `env` for your local install. See [`docs/mcp-tools.md`](./mcp-tools.md) for the full tool surface.

### Notification channels (`trend-alert` only)

`trend-alert` calls `mcp__trendradar__send_notification`, which reads channel credentials from `trendradar`'s own config (env vars or `config.yaml`). Run `mcp__trendradar__get_notification_channels` to see which channels are wired up. Supported: 飞书 / 钉钉 / 企业微信 / Telegram / Slack / Bark / ntfy / Email / Generic Webhook.

## Sanity check

Once installed, the agent should activate the right skill on prompts like:

| Prompt | Expected skill |
|---|---|
| "今日热点扫一遍" | trend-monitor |
| "深挖一下 OpenAI 这个事件" | trend-deep-dive |
| "盯着 比亚迪涨价 这个词,有突发就告诉我" | trend-alert |
| "围绕 阿联酋退出 OPEC 给我写条小红书" | viral-forge |
| "出一份本周热点周报,执行摘要版" | trend-report |

If the agent ignores the skill, double-check that (1) the folder is in the client's skill directory, (2) `SKILL.md` frontmatter parses, and (3) the client supports Agent Skills.
