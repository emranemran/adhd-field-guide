# Agent guide

This file is the map for agents working with [adhd-field-guide](https://github.com/emranemran/adhd-field-guide). Read it after locating or installing the repository. It does not replace the skill rules in `skills/adhd-field-guide/SKILL.md`.

## Start here

1. Read `README.md` for the purpose and user-facing behavior.
2. Read `INSTALL.md` for installation paths.
3. Read `skills/adhd-field-guide/SKILL.md` for canonical skill behavior.
4. Read `skills/adhd-field-guide/references/writing-voice.md` and `skills/adhd-field-guide/references/adhd-learning.md` before generating a guide.

Agents can access the complete project by reading repository-relative files after cloning. Do not read secrets, home-directory configuration, or unrelated files.

## Repository map

| Area | Location | Purpose |
| --- | --- | --- |
| Canonical skill | `skills/adhd-field-guide/` | SKILL.md, HTML template, writing and diagram references |
| Cursor mirror | `.cursor/skills/adhd-field-guide` | Symlink to the canonical skill. Keep it pointing there. |
| Claude metadata | `.claude-plugin/` | Plugin + marketplace manifest |
| Codex metadata | `.codex-plugin/`, `.agents/plugins/` | Plugin and marketplace metadata |
| Other runtimes | `plugin.json` | Minimal plugin descriptor |
| Documentation | `README.md`, `INSTALL.md` | Overview and install |

## Source-of-truth rules

- Change `skills/adhd-field-guide/SKILL.md` first when changing skill behavior.
- Keep `assets/template.html` CSS tokens frozen unless the user asks to restyle.
- Keep versions aligned at **1.0.0** across `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` until the next release.
- Keep install URLs pointing at `emranemran/adhd-field-guide`.
- Do not edit local caches or copy this skill into `~/.cursor/skills-cursor/`.
