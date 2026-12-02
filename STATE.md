# State

Last updated: 2026-12-02

## Goal right now

The owner reviews the split. Then the switchover, which is theirs: point the live skill and critic agent at this repo (plugin install, or links into `~/.claude/skills/` and `~/.claude/agents/`), link the private context file to `~/.claude/skills-context/designing.md`, and decide when the repo goes public.

## Done (with evidence)

- 2026-12-02: engine split from the private skill. `skills/designing/` (SKILL.md, seven references, `templates/DESIGN.md`, new `templates/context.md`, the scripts), `agents/design-critic.md` at the plugin root, plugin and marketplace manifests, README, MIT license. Everything about the owner moved to their private context file; the split's equivalence table is in the handoff that accompanied it.
- 2026-12-02: the source article is paraphrased, not quoted. Verbatim runs of six or more words from it across the repo went from 62 passages, 6,173 characters to the two kept one-sentence quotes (measured against the article's text, outside the repo). `NOTICE` and `LICENSES/Apache-2.0.txt` added for the frontend-design material; README credits link both.
- `scripts/verify` passes: privacy check, home and vault path grep, `claude plugin validate .`, `node --check` on every .mjs, `bash -n` on every shell script, SKILL.md frontmatter as YAML, both generators exit 2 with no key, seed length, the Apache text's hash and the NOTICE links.
- Smoke-run from this checkout with `npm install` in `skills/designing/scripts/`: `check-tools.sh`, `shoot.mjs` at both viewports, `walk.mjs` (take, json and contact sheet), `sheet.mjs --check` and `reel.mjs` on a local test page.

## Next

- Switchover notes for the author's machine: the context file is found only once `~/.claude/skills-context/designing.md` resolves (until then Step 0 reports no context and runs on defaults); the critic's existing link in `~/.claude/agents/` points at the old skill's `agents/` folder, which this layout moves to the plugin root, so re-point it at `agents/design-critic.md` here; many existing take scripts and two other skills import the old skill's scripts by absolute path, which a link from the old skill folder to `skills/designing` keeps working and a plugin install would not.
- Before the repo goes public: audit the full history (the scaffold commit's AGENTS.md, SPEC.md and DECISIONS.md held absolute home paths and the author's first name) and decide whether to squash it.
- Not yet tested: a plugin install from GitHub into a clean Claude Code, a Linux machine, and the skill run with no context file.

## Open questions and blockers

- Should the scripts read a gitignored key file again (DECISIONS.md, 2026-12-02)?
