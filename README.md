# dstack

Agent skills for T3 Code. Each skill lives in its own folder under [skills](skills).

## Skills

| Skill | Say | What it does |
| --- | --- | --- |
| [council](skills/council/SKILL.md) | "Council, review this diff." | Gets independent reviews, checks findings against the code, and reports where reviewers disagree. |
| [ui-council](skills/ui-council/SKILL.md) | "UI council, improve the settings screen." | Reviews screenshots against eight criteria, fixes UI issues and checks the revised workflows. |

`ui-council` uses `council` to select and launch reviewers. Install both skills together.

## Install

If you already have a skill named `council` or `ui-council`, check it before copying.
For Codex on Windows, run this in PowerShell.

```powershell
git clone https://github.com/divyangchauhan/dstack.git
New-Item -ItemType Directory -Force "$HOME/.codex/skills" | Out-Null
Copy-Item -Recurse -Path ./dstack/skills/* -Destination "$HOME/.codex/skills/"
```

For macOS or Linux, use the shell commands below.

```sh
git clone https://github.com/divyangchauhan/dstack.git
mkdir -p ~/.codex/skills
cp -R dstack/skills/* ~/.codex/skills/
```

For Claude Code, use `~/.claude/skills` as the destination. Start a new
session after installing.

## Choose your council

By default, Codex runs GPT-6.3 Astra and GPT-6.1 Sol. Antigravity runs
Gemini 4 Neon, Claude Opus 5.5 and Claude Sonnet 5.5.

```text
$council Review this branch against main. Report findings only.
$council Use Sol and Neon to check the migration plan for data loss.
$council Use Astra, Opus and Sonnet. Fix confirmed bugs and run a second review.
```

To keep a smaller council for one project, add a line like
`Use Sol and Opus for council reviews.` to its `AGENTS.md` or `CLAUDE.md`.
Names in a request override the project list.

The host needs to launch the selected models through their listed providers.
T3 Code uses `orchestrator_capabilities` and `delegate_task` for this.
If a member is unavailable, the skill asks you how to proceed before it
starts the review.

## Add a skill

Create `skills/<name>/SKILL.md` with `name` and `description` in YAML
frontmatter. Keep any scripts or references in that folder and add a row
to the skills table above.

## Credits

I adapted [council](https://github.com/t3dotgg/tstack/blob/1b7c50ecfdd85154180fa0282a75a7f635ea451e/skills/council/SKILL.md)
from Theo Browne's [tstack](https://github.com/t3dotgg/tstack) under the
[MIT license](LICENSE).
