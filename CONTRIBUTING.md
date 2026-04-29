# Contributing to trend-radar

Thanks for considering a contribution. This repo ships [Agent Skills](https://agentskills.io) — small, declarative folders that agents load on demand. Keep that constraint in mind: every change is read by an LLM, so brevity, accuracy, and trigger-word coverage matter more than prose polish.

## Ground rules

1. **Spec compliance is non-negotiable.** Every `SKILL.md` must pass `skills-ref validate`. CI enforces this on every PR.
2. **Each skill is self-contained.** No cross-skill `../<other-skill>/...` imports for required content. Sibling references must be informational only.
3. **Description = WHAT + WHEN.** The `description` frontmatter field is the agent's primary signal. Pack it with concrete trigger phrases (中文 + English) and a one-line of what the skill does. Max 1024 chars; aim for 250–500.
4. **Body ≤ 500 lines.** Move long examples / lookup tables to `references/`.
5. **Stay grounded in `trendradar` MCP.** Skills should call real tools. Don't fabricate data structures or invent tool names.

## How to add a new skill

```
your-skill/
├── SKILL.md          # required, with valid frontmatter
└── references/       # optional; one level deep only
    └── ...
```

Frontmatter template:

```yaml
---
name: your-skill                 # must equal the directory name
description: |                   # 1–1024 chars, must say what + when
  One sentence on what it does. Use when the user asks
  trigger-1 / trigger-2 / trigger-3 / English equivalents.
metadata:
  type: workflow                 # optional; non-spec fields go inside metadata
---
```

After authoring:

```bash
# Install the spec validator once
pip install agentskills-ref   # or: pipx install agentskills-ref

# Validate locally before pushing
skills-ref validate ./your-skill
```

## How to modify an existing skill

- Keep frontmatter `name` matching the directory name.
- Don't introduce new dependencies on sibling skills.
- If you add a `references/<file>.md`, link it with a relative path from `SKILL.md`.
- Bump the suite version in `CHANGELOG.md` only on coordinated releases.

## Style

- Headings: ATX (`##`), no closing hashes.
- Lists: `-` not `*`.
- Code fences: language hint when it helps an agent (`bash`, `yaml`, `json`).
- Don't add emojis to `SKILL.md` bodies unless they're load-bearing examples.

## CI

PRs run `.github/workflows/validate.yml`, which:

1. Validates each skill's frontmatter via `skills-ref validate`.
2. Checks that every relative file reference resolves.
3. Fails on body length over the per-skill cap (configured in the workflow).

## Reporting issues

Please include: skill name, agent client (Claude Code / Codex / Gemini CLI / …), the user prompt that should have triggered the skill, what the agent did instead, and (if relevant) the `mcp__trendradar__*` tool output.
