# jmc-biochem-writing

A standalone Agent Skill for JMC-style medicinal-chemistry, biochemical, chemical-biology, radiopharmaceutical, and molecular-imaging manuscript writing.

The runtime skill is self-contained in `SKILL.md`. `evals/validation_report.md` documents the validation used during development.

## Install in Codex

Place this repository/folder at:

`$CODEX_HOME/skills/jmc-biochem-writing/`

with `SKILL.md` directly inside that folder.

### Option A — ask Codex to install it

Give Codex this instruction:

```text
Install the Agent Skill from https://github.com/Zhangsfish/sbdd into my Codex skills directory as jmc-biochem-writing. Ensure SKILL.md is directly inside the installed skill folder, then reload skill discovery if required.
```

### Option B — install with Git

```bash
git clone https://github.com/Zhangsfish/sbdd.git "$CODEX_HOME/skills/jmc-biochem-writing"
```

If `CODEX_HOME` is not set, ask Codex to identify its skill directory and clone the repository there. Reload Codex if needed after installation.

## Typical prompts

- `Use jmc-biochem-writing to rewrite this Results paragraph without strengthening any claim.`
- `Use jmc-biochem-writing to turn these assay notes into a Supporting Information protocol.`
- `Use jmc-biochem-writing to draft the Discussion around this claim-evidence map.`
- `Audit this Introduction for JMC-style logic and AI-like phrasing.`

## Scope

The repository contains no full-text article corpus. It stores only derived writing rules and a validation report.
