# Upskill

An [Agent Skill](https://agentskills.io) that closes the loop on learning: at the end of a session, it looks back for the corrections, workarounds, and hard-won methods that came up — and instead of letting them evaporate when the conversation ends, turns them into a skill (a new one, or an update to an existing one).

Most memory systems record *facts about you*. Upskill records *how to do the task* — the reusable kind of lesson, not the one-off kind — and writes it somewhere the agent will actually consult next time, not just recall.

It works for any field, not just software: writing, research, ops, design, anything you do repeatedly with an agent's help.

## Install

Copy this `upskill/` folder into your skills directory:

- **Per-project:** `.claude/skills/upskill/` (or your tool's equivalent, e.g. `.github/skills/upskill/`)
- **Everywhere (recommended):** `~/.claude/skills/upskill/` or your agent's global skills directory

This follows the plain [Agent Skills](https://github.com/agentskills/agentskills) spec, so it should work as-is in Claude Code, GitHub Copilot, Cursor, Codex, and other compatible agents.

## Use

Say "let's upskill", "wrap up", or "remember this for next time" at the end of a session — or just let it trigger naturally when the agent notices it corrected the same thing twice. It will:

1. Scan the session for lessons worth keeping (filtering out one-offs).
2. Check whether an existing skill already covers the ground.
3. Update that skill, or create a new one, following the standard skill layout.
4. Show you a short summary and wait for confirmation before writing.

See [`SKILL.md`](./SKILL.md) for the full instructions the agent follows.

## Why not just memory?

Memory is good at *who you are* and *what you prefer*. It's weak at *how to reliably do a specific kind of task* — that's what skills are for, and what most memory systems don't touch. Upskill is the missing step that feeds one into the other: session → lesson → skill, applied automatically instead of relying on you to remember to write it down.

## License

MIT — see [LICENSE](../../LICENSE).

---

Built by [Khaply](https://khaply.com) — part of our ongoing research, shared openly rather than kept in-house.
