# Spec: design-harness

Written 2026-12-02, when the owner's private `designing` skill was split into this public engine and a private context file. Product level: what and why, not how.

## Goal

A Claude Code design skill anyone can install that makes the person directing it better at design while it produces the design: a fidelity ladder, a seeded creative pass, an image-only critic that routes by axis, and motion reviewed as recorded takes. Everything about one owner (name, paths, accounts, dated rules, examples from their projects) lives in a private context file the skill reads at run time. This repo is the working copy the owner runs, not an export of it, because exported copies drift within weeks.

## What done looks like (and how `scripts/verify` proves it)

- It installs as a Claude Code plugin from this repo: `claude plugin validate .`.
- No file holds a personal term, home path or vault path: `scripts/privacy-check` against the private term list, plus a grep for absolute home and vault paths.
- Every script parses (`node --check`, `bash -n`), and SKILL.md's frontmatter parses as YAML with a description under 1024 characters.
- Keys come from the environment only: verify runs `gen-image.mjs` and `gen-video.mjs` with no key and expects exit 2 before any network call.
- Licensing is complete: `LICENSES/Apache-2.0.txt` is the canonical Apache 2.0 text (verify checks its sha256), `NOTICE` names the adapted files, and the README links both.
- The owner's context file, read with the engine, tells Claude to do everything the private skill did for them. Checked by reading the equivalence of the two at the split, not by verify.

## Non-goals

- Owner-specific content of any kind in this repo. It goes in the context file.
- A placeholder-style template users must edit inside the skill: that forks the skill. Customization goes in the context file and each project's `DESIGN.md`.
- Sibling design skills or per-project copies. Project specifics go in that project's `DESIGN.md`.
- Bundled `node_modules` or browser builds; the scripts install their own dependencies once.
- GPU takes off macOS: `requireGpu` checks for Metal.
- A hosted service, UI or model of its own.

## Failure modes (each becomes a test or a verify step)

| Failure | Decided behavior |
|---|---|
| No context file | The skill works from its defaults and says once that none was found and where it looked. |
| Context file names a step, file or section the engine no longer has | The skill still runs, follows the engine and mentions the stale line once. Context is information, never code. |
| A personal term, home path or vault path in a repo file | `scripts/verify` fails, naming the file and line. |
| Image or video key missing | The script exits 2 with setup steps; the skill carries on with boards, rough HTML or recorded motion and says so. (Verify step.) |
| Playwright or Chromium missing | `check-tools.sh` exits 1 and prints the install command for the real folder. |
| Critic agent registered under the plugin name or the linked name, or not at all | Dispatch whichever is registered; with neither, `general-purpose` told to read the agent file, Read only. |
| WebGL page recorded headless off the GPU | `requireGpu` throws rather than record SwiftShader. |
| The context file reaches the critic | Forbidden in SKILL.md, process.md and critic-routing.md; the critic sees images, the ambition line, the stage, the `DESIGN.md` path and references only. |

## The ambitious direction

Not set at the split. One candidate: a small calibration set (fixed screenshots with the owner's recorded verdicts) so a change to `agents/design-critic.md` is checked against past calls instead of trusted.

## Open questions

- Whether the scripts should read a gitignored key file again, as the private skill did (see DECISIONS.md, 2026-12-02).
