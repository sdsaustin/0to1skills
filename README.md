# Zero to One Startup Advisor (Agent Skill)

A portable, cross-agent startup advisory skill grounded in Peter Thiel's *Zero to One*, structured according to the open [Agent Skills](https://agentskills.io) standard.

## Repository Structure

```text
.
├── README.md
└── zero-to-one-startup-advisor/
    ├── SKILL.md
    └── references/
        ├── 7-questions-audit.md
        ├── monopoly-and-distribution.md
        └── foundations-and-team.md
```

## Installation & Usage

### Claude Code, Cursor, Gemini CLI, Codex & GitHub Copilot
Copy the `zero-to-one-startup-advisor/` folder into your cross-agent or host skills directory:

```bash
# Cross-agent standard path
cp -r zero-to-one-startup-advisor ~/.agents/skills/

# Claude Code path (optional)
cp -r zero-to-one-startup-advisor ~/.claude/skills/
```

### Gemini Web / App (Custom Gem)
1. Open **Gems** -> **New Gem** in Gemini.
2. Copy the body of `zero-to-one-startup-advisor/SKILL.md` into the **Instructions** field.
3. Upload the three `.md` files from `zero-to-one-startup-advisor/references/` into **Knowledge**.
4. Share the Gem with your team.
