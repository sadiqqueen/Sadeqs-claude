# Agent teams that learn from their mistakes

Sadeq wants every agent to learn when a reviewer finds something wrong: the agent fixes it, and the lesson reaches the agents that will meet the same problem.

## The loop
1. **Harvest**: collect reviewer and tester findings at the end of each run (and from sub-agent reports).
2. **Teach**: a strong model at maximum effort (he uses Fable 5.2) reads each finding and either rejects it (one-off, wrong, or already a rule) or writes a short lesson: the rule, then a one-line *Why* with the real case.
3. **Target**: each lesson goes only to the agents whose work it touches, not to everyone.
4. **Inject**: before an agent starts, its lessons are added to its prompt.
5. **Fix rounds**: a failed review gets a limited number of fix rounds (two by default) before it stops and reports.
6. **Escalate**: a lesson that is broken again after it was taught becomes a proposed hard guard (a test, hook or CI check). He decides which guards to add.

## How it was wired in Claude Code
- A small CLI keeps a ledger (JSON) plus a readable LESSONS.md and a CHANGES.md log; a lesson is retired by changing its status, not by deleting it.
- User hooks in `~/.claude/settings.json`: **PreToolUse** on the Agent/Task tool injects lessons; **SubagentStop** harvests the report. Back up settings.json before editing it.
- Gotcha: sub-agents run in the background, so PostToolUse fires at launch with no report. Read the finished report from SubagentStop's last assistant message.
- Seed from history once (past review findings), then let runs add to it. Report new lessons and guard proposals to him in the section format.

## Rules for the lessons themselves
- Short and concrete: one rule, one real case, no project secrets.
- Owner rules (like the commit naming format) are rules, not lessons; enforce them with a hook or check instead.
- Final reviewers outside the roster also need lessons; make sure they get them.
- Agents that cannot delete files leave scratch copies behind; give them a scratch folder the pipeline cleans up.
