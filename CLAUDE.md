# CLAUDE.md

This file provides guidance when working with code in this repository.

## Project Overview

This is an **agent skill** (compatible with Claude Code, Codex, Cursor, Copilot, OpenCode, and others via [agentskills.io](https://agentskills.io)). It contains a `SKILL.md` file that serves as a colour knowledge base led by colour for data visualisation. It is a fork of meodai's `color-expert`; it is user-invoked only (`disable-model-invocation: true`), so it loads when the user types `/dataviz-colour-expert`.

## Architecture

- `SKILL.md` — The skill definition with YAML frontmatter (`name`, `description`) and structured color knowledge. Loaded when color work is detected.
- `references/INDEX.md`: Compact map: one line per reference file, meant to be read whole. Its first section lists the primary tier (data visualisation); everything after it is the secondary tier.
- `references/dataviz/`: Primary tier: Datawrapper's colour advice, one note per topic, each claim cited with its post and date.
- `references/general-colour.md`: Sections moved out of `SKILL.md` (art, generative, pigment, naming, history, the full tool list).
- `assets/palette-mockup.html`: The palette mockup template the palette journey copies per job.
- `references/<dir>/INDEX.md` — Full summaries and source links per directory; opened only when the one-liner is too terse.
- `references/techniques/ONLINE-TOOLS.md`, `references/PDFS.md` — Online tool catalogue and primary-source PDF list.
- `references/historical/` — Pre-digital color science (Ostwald, Helmholtz, ISCC-NBS, etc.)
- `references/contemporary/` — Modern color science (OKLAB, Briggs, CSA webinars, etc.)
- `references/techniques/` — Tools, libraries, methods (Spectral.js, Culori, APCA, palette generation, etc.)

## No Build/Test/Lint

There are no commands to run. This project is purely declarative content consumed by agent skill systems.

## Editing Guidelines

- Keep SKILL.md frontmatter `description` field accurate — it controls when the skill triggers.
- The skill is referenced by name (`dataviz-colour-expert`).
- Order of authority inside the skill: the primary tier (Datawrapper first, then the other data-vis references) beats the secondary tier. A Datawrapper note that clashes with measured research says so in its "Against measured research" section.
- Upstream merges: `SKILL.md` and `references/INDEX.md` were rewritten, so merge upstream edits to them by hand; upstream reference files merge cleanly.
- No em dashes or en dashes in new text.
- SKILL.md should be concise (under ~300 lines): the procedure and palette journey, then the secondary "greatest hits". The agent already has broad color knowledge; the skill should correct misconceptions, highlight non-obvious facts, and point to the right tools.
- Deep content goes in `references/` files, not in SKILL.md.
- PDFs are gitignored; archive.org source links are preserved in every reference file and listed in `references/PDFS.md`.
- Counts quoted in `README.md` come from `scripts/stats.sh` — refresh with that, don't hand-edit them.
