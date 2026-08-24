# ADHD Field Guide

A skill that writes a **self-contained HTML field guide** — dark editorial type, color-coded chapters, inline SVG, a TL;DR insight, a decision grid, a hands-on path, and a glossary.

No ADHD diagnosis needed. If you want something you can re-read instead of a chat dump, this is it.

## Install

Copy/paste into your CLI prompt:

```
Install the adhd-field-guide skill/plugin from https://github.com/emranemran/adhd-field-guide, refer to the repo's AGENTS.md for instructions.
```

Or read [INSTALL.md](INSTALL.md).

**Claude Code**

```bash
claude plugin marketplace add emranemran/adhd-field-guide
claude plugin install adhd-field-guide@adhd-field-guide
```

**Codex**

```bash
codex plugin marketplace add emranemran/adhd-field-guide --ref main
codex plugin add adhd-field-guide@adhd-field-guide
```

**Cursor (and other Agent Skills harnesses)**

```bash
npx skills add emranemran/adhd-field-guide -g
```

Then ask to “write a field guide,” “onboard me with a reusable guide,” or “explain this as a visual reference I can re-read.” Basic one-off questions stay in chat, and side conversations produce HTML only when explicitly asked for a field guide or artifact after the side-conversation boundary.

## What it does

Turns a repo, library, or system into one HTML file you can save and reopen:

- Cover + one-sentence insight (not a summary)
- 4–6 color-coded chapters
- One worked example per chapter (same input, two paths)
- One primary diagram per chapter
- Decision grid, hands-on path, glossary

## The rules

Full text in [`skills/adhd-field-guide/SKILL.md`](skills/adhd-field-guide/SKILL.md).

1. Bullet prose. Short lede, then bullets. One idea per bullet.
2. One worked example per chapter. Prefer off vs on / before vs after.
3. Do not overload a word in one chapter.
4. Name the punchline in the lede. Then show it. Then stop.
5. Repeat that punchline in the TL;DR, the lede, and the glossary.
6. One concept, one color. Labels live on the diagram.
7. End every chapter with a one-line **Check** (recall, not a recap).

## Tune it

Fork, edit `skills/adhd-field-guide/SKILL.md`, then install your copy. Do not change the CSS in `assets/template.html` unless you are forking the look on purpose.

## License

MIT.
