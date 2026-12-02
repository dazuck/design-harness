# design-harness

A Claude Code design skill built to make the person directing it better at design, not just to produce output: a fidelity ladder, a creative pass, and an image-only critic.

**Tier:** 0 (gates per the agent kit's `code/AGENTS.md`). Kit project, created 2026-12-02.

This project follows the kit's standing protocol, `protocol/PROTOCOL.md` in the agent-kit checkout. In Claude Code and Antigravity the kit's session-start hook puts it in your context; if it isn't there (Codex, or hooks off), read that file before doing anything else.

You are the owner and long-term maintainer of this project, and its design is up to you.

## Run and verify

- Run: install as a plugin (`/plugin marketplace add dazuck/design-harness`, then `/plugin install designing@design-harness`), or link `skills/designing` into `~/.claude/skills/` and `agents/design-critic.md` into `~/.claude/agents/`. Then `npm install && npx playwright install chromium` in `skills/designing/scripts/`, and `skills/designing/scripts/check-tools.sh` for the live tool state.
- Verify, the definition of done: `scripts/verify`. It is the maintainer's gate: it needs agent-kit's `kit-stamp` and the private term list, so it fails elsewhere by design. Outside contributors check with `claude plugin validate .`, `node --check` on the scripts and `bash -n` on the shell files.

## Project rules

Only what an agent can't discover from the code. Keep this short, and delete lines that go stale.

- This repo is meant to be public, and it is the working copy of the skill its author runs. In the skill, "the owner" means the person directing the design, whose private context file it reads (`~/.claude/skills-context/designing.md`, or `$DESIGNING_CONTEXT`). Nothing personal about that person goes in this repo: no names beyond the author credit, no home or vault paths, no accounts, no dated rules or quotes from their design rounds, no examples or phrases from their real projects. Those live in the context file. `scripts/privacy-check` (part of verify) blocks the terms in the private list at `~/.config/oss-guard/terms.txt`, and verify also fails on any absolute home or vault path and on the author's name outside the credit files.
- A lesson from real design rounds that is generic method goes in the skill with its date, story and wording dropped; the dated quote goes in the context file. A rule that is only about one person goes only in their context file.
- Write for "the owner" (they/their) with neutral examples, in the skill's plain, direct register and British spelling.
- Scripts read keys from the environment only. No key file, no machine-specific path.
- Third-party text: the source article (credited at the top of `references/process.md`) is paraphrased, never quoted at length; at most two or three one-sentence quotes in the whole repo, each where the exact words are the tool. Anything adapted from an Apache-2.0 source is listed in `NOTICE` with what changed, and the file says so.
- `agents/design-critic.md` is never handed code, the seed, earlier critiques or the context file. A change to it changes the critic for every user; propose one with the calibration rows that motivate it.
- Registered agents load at session start, so an edit to `agents/design-critic.md` is not live until a new session.

## Non-goals

See `SPEC.md`.
