# codex-global-rules

A personal operating baseline for OpenAI Codex.

This repo is the canonical, version-controlled home for the maintainer's top-level Codex behavior. The live files are installed through symlinks at:

- `~/AGENTS.md`
- `~/.codex/skills/ship/`

The baseline process layer comes from installed Superpowers skills in `~/.codex/skills/`, while this repo tracks the maintainer-owned Codex-specific layer:

- `AGENTS.md` for always-on top-level instructions
- `skills/ship/SKILL.md` for repo-agnostic shipping workflow

## What this repo covers

- Global Codex workflow defaults
- Skill usage expectations
- Communication and staging discipline
- A reusable global `ship` skill

## What this repo does not vendor

- Upstream Superpowers skills already installed into `~/.codex/skills/`
- Per-project `AGENTS.md` files
- Project-specific repo rules

## Layout

```text
codex-config/
├── AGENTS.md
├── README.md
└── skills/
    └── ship/
        └── SKILL.md
```

## Relationship to the Claude version

This is the Codex counterpart to the maintainer's Claude global rules repo. Claude and Codex have different runtime surfaces, so this repo is intentionally smaller:

- Codex uses `AGENTS.md` as the top-level instruction file.
- Codex skills live under `~/.codex/skills/`.
- Upstream process skills like Superpowers are installed separately and referenced by this baseline.

## Sync model

Edit files in this repo, not the symlink targets. The live Codex paths point back here.
