# Sadeq's Claude

A Claude Code **skill** with the working knowledge from Sadeq's projects: how he likes to work and get reports, how his app changes are built, reviewed and shipped, how his agent teams learn from mistakes, the research-proposal workflow, Word automation on Windows, what is known about ZeroGPT AI-detection scores, and how to build a timed 5-minute HTML presentation with a speaking script.

It contains knowledge only: no proposal text, no personal data, no project files.

## Install

Personal skill (all projects):

```powershell
git clone https://github.com/sadiqqueen/Sadeqs-claude "$HOME\.claude\skills\sadeqs-claude"
```

```bash
git clone https://github.com/sadiqqueen/Sadeqs-claude ~/.claude/skills/sadeqs-claude
```

One project only: clone it into `.claude/skills/sadeqs-claude` inside that project.

Update later with `git -C ~/.claude/skills/sadeqs-claude pull`.

## Contents

| File | What it covers |
|---|---|
| `SKILL.md` | When to use it, and how to work with Sadeq |
| `references/proposal-workflow.md` | Building a proposal from a course template: tables, IEEE references by first appearance, optional parts, checks |
| `references/word-automation.md` | Word COM from PowerShell: reading, editing, verifying, rendering pages |
| `references/ai-detection.md` | ZeroGPT behaviour, what passes and fails, the honest route |
| `references/presentation.md` | Self-contained HTML deck, images, speaking script timing |
| `references/multi-agent.md` | Leading many agents on one long task |
| `references/software-delivery.md` | App work: order of work, clean-code check, dual-model security review, commit naming, deploys, incident lessons |
| `references/agent-lessons.md` | The learning loop: reviewer findings become targeted lessons, then guards |
| `prompts/proposal-agent-team.md` | Ready-to-paste prompt: research proposal + AI-detection check + presentation, run by a lead and 10 agents, starting with "fry me with questions" |

## Ready-made prompt

`prompts/proposal-agent-team.md` is a prompt to paste into Claude Code. It installs this skill, asks for your proposal files (attached or by name), asks you to turn on auto mode and connect Claude in Chrome, offers to explain agent teams, then questions you in rounds ("fry me with questions") until a brief has everything the team needs, and only then starts the work.
