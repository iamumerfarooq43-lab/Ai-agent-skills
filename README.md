# Skills

Reusable AI agent skills by [Umer Farooq](https://github.com/iamumerfarooq43-lab).

A skill is a folder with a `SKILL.md` file: instructions an AI coding agent (such as Claude Code) loads when your request matches the skill.

## Available skills

| Skill | What it does |
|---|---|
| [agent-security-audit](skills/agent-security-audit/SKILL.md) | Audits an AI agent's **security**, **safety** and **performance** (speed, accuracy, cost), then gives a report with severity, scores and fixes |

## agent-security-audit

### What it checks
| Area | Checks |
|---|---|
| 🔐 Security (**PILOT-SG**) | **P**rompt injection · **I**nput validation · **L**east privilege · **O**utput guardrails · **T**ool limits · **S**ecrets · **G**uard with a human · Logging & limits |
| 🛡️ Safety | Hallucination · Grounding · Scope control · Verification · Fallback |
| ⚡ Performance (**FAST-RIGHT-CHEAP**) | Speed (latency, streaming) · Accuracy (test set, success rate) · Cost (tokens, caching, model choice) |
| 🧪 Red-team | Direct and indirect prompt injection, language switch, split attacks, jailbreaks, data access, tool abuse, loops |

### Quick start (3 steps)

**1. Copy the skill into your agent project**

Mac / Linux:
```bash
mkdir -p .claude/skills
cp -r skills/agent-security-audit .claude/skills/
```

Windows (cmd):
```bat
mkdir .claude\skills
xcopy /E /I skills\agent-security-audit .claude\skills\agent-security-audit
```

Or copy it to `~/.claude/skills/` to use it in **all** your projects.

Your project should now have:
```
your-agent-project/
└── .claude/
    └── skills/
        └── agent-security-audit/
            └── SKILL.md
```

**2. Open the project in Claude Code** (terminal or VS Code) and start a **new session**.

**3. Ask for an audit**, using any of these prompts:

| Goal | Prompt |
|---|---|
| Full audit | `Audit this agent's security and performance.` |
| Security only | `Run only the security checks on this agent.` |
| Performance only | `Check this agent's speed, accuracy and cost.` |
| Cheaper, faster run | `Audit this agent, code review only, no red-team or benchmark.` |
| Specific files | `Audit this agent, focus on brain.py and tools.py.` |

Claude loads the skill automatically when your request matches it. No extra commands are needed.

### Other tools
- **Claude app:** zip the `agent-security-audit` folder and add it as a skill (if your plan allows), then attach or connect your project.
- **Other AI coding agents:** many support `SKILL.md` skills; otherwise, give them `SKILL.md` and say "Follow this file to audit my agent."

### Output
A table-based report with:
- Security risk level (Low / Medium / High / Critical)
- Performance scores: Speed, Accuracy and Cost out of 10
- Each finding with severity, file and line, and a code fix
- Every number marked as **measured** or **code review only**

## Disclaimer
This skill helps find common issues. It does not guarantee that an agent is secure. Always review findings yourself, and test changes before deploying.

## License
MIT. See [LICENSE](LICENSE).
