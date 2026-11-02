> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/architecture-doctor)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/architecture-doctor/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🏛️ architecture-doctor

**Ranks coupling, cycles, god files and hidden coupling by git churn, then plans small safe refactors. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/architecture-doctor)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/architecture-doctor?style=social)](https://github.com/milad-ahmd/architecture-doctor)
![Category](https://img.shields.io/badge/category-Refactoring-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/architecture-doctor/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- architecture-doctor
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/architecture-doctor /tmp/architecture-doctor
mkdir -p ~/.claude/skills && cp -r /tmp/architecture-doctor/skills/architecture-doctor ~/.claude/skills/
```

**Per project:** copy `skills/architecture-doctor` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/architecture-doctor/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Our backend is spaghetti, what should we refactor first?
Find circular dependencies and wrong-way layer imports in src/
```

The full workflow, rules and output format are in [`SKILL.md`](skills/architecture-doctor/SKILL.md).

## 🔎 Sample output

`arch_report.py` is plain Python 3 with no dependencies. Real output on a small demo shop with a few problems planted in it:

```text
$ python3 arch_report.py . --layers "api>services>db" --top 5

Architecture report for shop-arch: 16 files, 328 lines, 4 modules at depth 2, 16 import edges, 12 commits in the last 180 days

Top problems (score = weight x (1 + commits touching them)):
  1. [hidden coupling] shop/api/constants.py, shop/db/export.py  score 52.5
       changed together in 6 commits (of 6 and 6, ratio 1.00) with no import between them, across modules
  2. [hotspot] shop/services/pricing.py  score 39.0
       287 lines, imported by 7, imports 1, 7 commits, in cycle F2
  3. [import cycle] shop/db/repo.py, shop/services/pricing.py  score 32.0
       2 files import each other: shop/db/repo.py -> shop/services/pricing.py -> shop/db/repo.py; 7 commits touched it
  4. [module cycle] shop/db/repo.py  score 30.0
       3 modules depend on each other (shop/api -> shop/services -> shop/api); cheapest edge to cut: shop/db -> shop/services, from 1 file(s)
  5. [import cycle] shop/api/schemas.py, shop/services/orders.py  score 8.0
       2 files import each other: shop/api/schemas.py -> shop/services/orders.py -> shop/api/schemas.py; 1 commit touched it
     ... 2 more (use --top or --json)

…
```

The agent reads the top problems, checks their commit history, and proposes 3-5 refactors with evidence, a target shape, a first safe step and a way to verify. `--json` gives the full tables.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
