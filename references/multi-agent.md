# Leading many agents on one long task

- Give each agent the same brief file (goal, rules, what must not change, output format as JSON keyed by paragraph id) plus one distinct strategy, so their results can be compared and combined.
- Resume the same agents for later rounds instead of starting new ones; they keep their context.
- Ask for **small, combinable pieces** (variants per paragraph or per table) rather than whole documents; whole rewrites cannot be mixed.
- Keep the measuring, choosing and final building in the lead; agents propose, the lead tests.
- Validate every candidate automatically (citations, numbers, empty cells) before testing it.
- Keep a log with findings, dead ends and the current best; it survives context limits and makes the final report easy.
- Stop when several rounds no longer improve the worst-case result, and say so instead of running on.
