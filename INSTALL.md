# How to install

Canonical skill: [`skills/adhd-field-guide/SKILL.md`](skills/adhd-field-guide/SKILL.md). Folder name and frontmatter `name` are both `adhd-field-guide`.

Do **not** copy this skill into `~/.cursor/skills-cursor/`. That directory is Cursor’s built-in skills.

---

## Claude Code

```bash
claude plugin marketplace add emranemran/adhd-field-guide
claude plugin install adhd-field-guide@adhd-field-guide
```

Ask to “explain this” / “write a field guide,” or invoke `/adhd-field-guide`.

```bash
claude plugin list
claude plugin marketplace update adhd-field-guide
claude plugin uninstall adhd-field-guide
claude plugin marketplace remove adhd-field-guide
```

---

## Codex

```bash
codex plugin marketplace add emranemran/adhd-field-guide --ref main
codex plugin add adhd-field-guide@adhd-field-guide
```

Invoke with `$adhd-field-guide`, or ask to explain / write a field guide.

```bash
codex plugin list
codex plugin marketplace upgrade adhd-field-guide
codex plugin remove adhd-field-guide
codex plugin marketplace remove adhd-field-guide
```

---

## Cursor, Amp, OpenCode, and other Agent Skills harnesses

```bash
npx skills add emranemran/adhd-field-guide                  # this workspace
npx skills add emranemran/adhd-field-guide -g               # all projects
npx skills add emranemran/adhd-field-guide -a cursor -y     # Cursor only
```

```bash
npx skills list
npx skills update adhd-field-guide
npx skills remove adhd-field-guide
```

Start a new agent chat after install. Skills are indexed at session start.

### Manual symlink (any harness)

```bash
git clone https://github.com/emranemran/adhd-field-guide.git
cd adhd-field-guide

# Cursor
mkdir -p ~/.cursor/skills
ln -sfn "$(pwd)/skills/adhd-field-guide" ~/.cursor/skills/adhd-field-guide

# Codex (personal skills dir)
mkdir -p ~/.codex/skills
ln -sfn "$(pwd)/skills/adhd-field-guide" ~/.codex/skills/adhd-field-guide

# Claude Code (personal skills dir)
mkdir -p ~/.claude/skills
ln -sfn "$(pwd)/skills/adhd-field-guide" ~/.claude/skills/adhd-field-guide
```

If `~/.codex/skills/adhd-field-guide` is already a real directory, rename it first, then symlink.

---

## Generate a guide

1. Open the repo or topic you want explained.
2. Ask: “explain this,” “walk me through,” “help me understand,” “onboard me,” “I have ADHD,” “make it scannable,” or “write a field guide.”
3. The agent writes **one** file in the current working directory: `<topic-slug>-field-guide.html`.

The file is self-contained except Google Fonts. Do not modify the CSS tokens when generating.

---

## Troubleshooting

**Skill missing after install.** Start a new chat. Confirm the folder landed where the agent scans (`~/.cursor/skills/adhd-field-guide` for Cursor) and that frontmatter `name` is `adhd-field-guide`.

**Plugin install can’t find the marketplace.** The GitHub repo must be public, and the clone URL in `.agents/plugins/marketplace.json` must match.
