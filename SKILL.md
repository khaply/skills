---
name: upskill
description: Turn hard-won lessons from this session into a durable skill instead of letting them evaporate. Use at the end of a working session, when the user says things like "let's upskill", "wrap up", "save that for next time", "remember this for next time" — or whenever the same correction happens twice, or a method only got found through trial and error. Not limited to coding — applies to writing, research, ops, design, or any recurring task. Checks for an existing skill covering the ground before creating a new one, and prefers updating over duplicating.
---

# Upskill

## When to use this skill

- End of a working session, or when told to "wrap up", "let's upskill", "save that for next time", "remember this for next time"
- The same correction happened twice in one session
- A method, workaround, or sequence only got found through back-and-forth, and will obviously be needed again

## How to use this skill

1. **Scan the session** for corrections, back-and-forth, or hard-won methods worth keeping. Keep only what will recur — a one-off fact (a deadline, a filename) belongs in memory, not a skill. If nothing qualifies, say so and stop.

2. **Check for an existing skill** covering the same ground before writing anything:
   - Project-level: `.claude/skills/*/SKILL.md` (or equivalent) in the current repo
   - User-level: `~/.claude/skills/*/SKILL.md` or the agent's global skills dir

3. **Update or create**:
   - Related skill exists but missed this case → edit it (add the step, gotcha, or script). Prefer this over a near-duplicate.
   - Nothing close exists → create one with the standard layout (plain `name` + `description` frontmatter keeps it portable across Claude Code, Copilot, Cursor, Codex, etc. — see [agentskills.io](https://agentskills.io)):
     ```
     skill-name/
     ├── SKILL.md          — required
     ├── scripts/           — optional: deterministic/repetitive steps
     ├── references/        — optional: docs loaded only when needed
     └── assets/             — optional: templates, output files
     ```
     Project-level if tied to this codebase, user-level if generally useful. The `description` is the only thing that decides whether the skill triggers again — state plainly what it's for and what should trigger it.

4. **Confirm before writing — every time, no exceptions.** Show a one- or two-line summary — new skill or edit, what it captures — and wait for a go-ahead before touching disk. This applies even when the edit looks small or obvious: "let's upskill" is permission to propose a capture, not to write one unasked.

5. **Report** what got captured and where, or that nothing qualified.

## What doesn't belong here

- One-off facts that won't recur (a deadline, a filename) — memory, not a skill
- Preferences about *how you communicate* (tone, verbosity) — also memory, not a skill
- Anything an existing skill already covers — extend it instead of forking it
- Secrets, credentials, or anything specific to one person's private setup

## Example

Three times this session, generated SQL used `SELECT *` and got corrected to name columns explicitly, because a downstream tool breaks on schema changes. That recurs → update or create a `sql-style` skill with the rule. Contrast: "today's report is due 3pm" — true, useful, expired by tomorrow — a memory fact, not a skill.

## Keywords

upskill, wrap up, save for next time, remember this, session retrospective, self-improving skills, continuous learning
