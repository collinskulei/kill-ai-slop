# kill-ai-slop — an Agent Skill

Scan a web project for **AI slop**, the generic machine-default visual and copy
tics of vibe-coded products, and strip it out. This skill turns the catalogue at
**[killaislop.com](https://killaislop.com)** into action: it detects 35 tells
from their code-level signals, explains why each reads as machine-made, and
proposes or applies the clean fix.

It covers indigo→violet gradients, gradient-clip headlines, the default semantic
palette, one-hue status boxes, atmospheric background gradients, serif-italic
emphasis, decorative strikes/highlights, highlighted keywords, AI copywriting
voice, emoji spam, glowing status dots, colored-left-border callouts, pastel
icon tiles, glassmorphism and over-rounding, oversized drop shadows, corners
that don't nest, borders that die at rounded corners, badge & pill spam,
AI-drawn SVG icons, icon-in-a-tint-of-itself
tiles, kickers over every heading, full-sentence display headlines, flat type
hierarchies, springy hover effects, wobbling off-centre spinners, all-caps
stat-card grids, invented stat
rows, 01/02/03 section markers, cards nested in cards, monotone one-gap
spacing, the default Inter/Space Grotesk look, the "tasteful terminal"
default, and the editorial-serif dashboard costume. It works across
HTML/CSS, React/Vue/Svelte/Astro, Tailwind, PHP/Twig
templates (WordPress themes and plugins included), and Markdown copy.

## Install

This is a [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills).
The repository root *is* the skill directory, so you can clone it straight into place.

**Every project (personal skills):**

```bash
git clone https://github.com/collinskulei/kill-ai-slop ~/.claude/skills/kill-ai-slop
```

**One project only:**

```bash
git clone https://github.com/collinskulei/kill-ai-slop .claude/skills/kill-ai-slop
```

On Windows (PowerShell), use `$HOME\.claude\skills\kill-ai-slop` as the destination.

Restart Claude Code (or start a new session) and the skill shows up as
`kill-ai-slop`. Requires Node.js 18+ for the bundled scanner; there are no
packages to install and no build step.

To update later: `git -C ~/.claude/skills/kill-ai-slop pull`.

Or just ask Claude Code: *"Install the skill from https://github.com/collinskulei/kill-ai-slop"*.

## Use it

Once installed, ask your agent:

> Kill the AI slop in this project.

(or "de-slop this", "remove the AI look", "make this not look AI-generated"). It
will **scan** the code for each tell, **triage** slop vs. a real chosen design,
**report** a grouped summary before touching anything, and **fix** only the
groups you approve, with the smallest diff that removes the tell without
changing intent.

You can also run the scanner on its own; it only reads, never edits:

```bash
node scripts/scan.mjs path/to/src          # human-readable report
node scripts/scan.mjs path/to/src --json   # machine-readable
```

Every hit is a lead to confirm by reading the code, not a verdict. A gradient, a
serif, or an emoji can be a real, defended choice. The skill flags defaults and
keeps anything you clearly decided.

For hits you've confirmed as intentional, and for narrower scans, the scanner
supports:

```bash
node scripts/scan.mjs src --only=01,06        # scan just these tells
node scripts/scan.mjs src --skip=19,26        # everything but these
node scripts/scan.mjs src --exclude=legacy    # drop paths (substring match)
node scripts/scan.mjs src --rules=my.mjs      # load extra project/language tells
```

and comment directives in source: `deslop-ignore` (this line),
`deslop-ignore-next-line`, and `deslop-ignore-file` — each optionally scoped to
tell ids, e.g. `/* deslop-ignore-next-line 06 */`. Prefer the id-scoped forms so
new tells still surface. `scripts/rules.ru.mjs` ships as a working example of a
`--rules` module (Russian AI-copywriting tells) and the template for your own
language- or stack-specific rules.

## What's inside

| File | |
|---|---|
| `SKILL.md` | The skill definition, workflow, and guardrails. |
| `references/taxonomy.md` | The 35 tells: what each is, why it's slop, the fix. |
| `references/detection.md` | The code patterns per tell, and their false positives. |
| `references/fixes.md` | Before→after remediation patterns. |
| `scripts/scan.mjs` | The dependency-free scanner. |
| `scripts/rules.ru.mjs` | Example `--rules` module: Russian copy tells. |
| `scripts/scan.test.mjs` | Scanner tests (`node --test scripts/scan.test.mjs`). |

## Credits & license

Originally created by [yetone](https://github.com/yetone/kill-ai-slop), based on
the catalogue at [killaislop.com](https://killaislop.com). Licensed under the
Apache License 2.0; see [LICENSE](LICENSE) and [NOTICE](NOTICE).
