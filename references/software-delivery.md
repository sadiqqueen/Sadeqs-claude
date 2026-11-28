# Building, reviewing and shipping his web apps

How Sadeq wants app and server work done. Methods only; read each project's own CLAUDE.md and runbooks for its details.

## Order of work for one change
1. **Plan** the change in a plan file with his rulings copied word for word (dated).
2. **Build** in a pipeline run or worktree, one run at a time when runs share a staging server.
3. **Clean-code check** before anything ships: no gaps (missed routes, call sites, both languages, every role that sees the screen), no dead code left by the change, lint and build still pass. Review the diff yourself; do not rely on the builder's summary.
4. **Test on staging**, in a real browser for anything visible. If the UI depends on the host name (main domain vs subdomain vs another site), run it on each host.
5. **Final security review, last, once.** When everything else is finished, run two independent security reviews on two different strong models (he uses Fable 5.2 and Opus 5.5). Fix what either finds, retest, and run both again. It passes only when both pass. Do not review after every small build round; it wastes money and finds the same things.
6. **Ship** only on his word in chat. Then check the live site yourself and report.

## Commits and PRs
- Every commit subject and PR title: `YYYY-MM-DD — <change name>: <what>` (for example `2026-11-14 — Conference template: remove the old event, keep the template`). Release tags and notes follow the same pattern where possible. Tell builder agents to use it too.
- Never commit secrets or env files. Never push without being asked.

## Deploys
- **Blue/green**: the new release goes on the idle slot, traffic switches, the old slot keeps the previous release for rollback. Back up any config file you change (`file.bak-<time>`) next to it.
- **Several app servers**: deploy and restart one server at a time; never reboot all servers (or the DB) together.
- A CI gate that fails on a new dependency advisory with no fix: remove the dependency if it is dev-only and unused; otherwise add a dated, expiring allow-list entry for build-time tools only. Production dependencies are never excused.
- After a release, check the things a copy step can break: symlinked upload folders (the release must not ship a real `uploads/` directory, or `ln -s` creates the link inside it), env files, and permissions.

## Lessons from incidents
- **nginx location order**: a regex location (`~* \.(png|jpe?g)$`) beats a plain prefix (`location /uploads/`). Any location that proxies to the app (`/uploads/`, `/api/`, `/health`) gets `^~` when the server block also has a regex. After any nginx or upload change, test the same URL on the main domain and on a subdomain.
- **"Upload failed"**: check the logs for the follow-up GET of the file before blaming the upload; compare by host and browser.
- **SSH**: never allow-list SSH by the laptop's IP; home IPs change and the servers lock out. Key-only login + fail2ban + rate limit is the agreed setup. fail2ban counts your own tests: try "root is refused" once, not repeatedly.
- **Health checks** that do not touch the database cannot tell a load balancer that the DB is gone; use a readiness check that does.
- **A missing env key must mean the safe value.** A switch where only the exact text `false` turns a risky feature off is on when the key is missing.
- **Never run `npm ci` / full builds inside a worktree whose `node_modules` are symlinks** to the main checkout; it wipes the main copy.
- A guard or test that is red before your change must be proven unrelated, not ignored.

## Code lessons worth applying everywhere
- **Check-then-write breaks under parallel requests.** Put the condition in the write itself (a filtered update, a unique index) or take a claim whose release deletes only its own row; test with several parallel requests.
- **Cap input length before any regex**, and avoid nested or trailing repeats (`(a+)+`, `\s+$`); one slow regex freezes the whole backend.
- **Normalise compared text** (trim, exact type) before rules depend on it: a trailing space or the string `"false"` can skip a rule.
- **When you add a status to a model**, list every rule that counts or dates those rows and decide which status and which date count.
- **When fixing one door, fix every door**: list all routes that create or change the same thing and apply the same rule to each.
- **Reproducing a design file**: copy its size rules as written; do not swap a fixed height for `100%` or `auto`.
- **Silent security failures**: when a session is revoked for a security reason, the user sees the same screen as any sign-out; the reason goes only to the security log.
