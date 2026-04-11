# claude-skills

A collection of Claude Code skills for product architecture, engineering coaching, code agent workflow discipline, and TypeScript/React/Next.js conventions. These encode default working styles, technical conventions, and agent behaviour — composable and stack-agnostic where possible.

---

## Install via Marketplace

```
/plugin marketplace add saurabhjambure-pixel/claude-skills
```

This installs all four skills as slash commands in your Claude Code session. To update later, run `/plugin marketplace update`.

---

## Skills

### `product-architect`
**Invoke before implementation.** Activates a senior product advisor persona that surfaces trade-offs, challenges assumptions, and helps make the right decisions before a line of code is written. Covers product strategy, UX patterns, technology choices, and API design.

### `engineering-coach`
**Invoke for learning, reviewing, or debugging.** Activates a senior technical mentor that calibrates to context — first principles when exploring something new, surgical critique after implementation. Code reviews are tiered: blocking / important / minor.

### `code-agent-workflow`
**Invoke whenever operating inside a codebase.** Governs how Claude interacts with files and repos: read before write, small composable edits, no git commits unless asked, context window discipline. Stack-agnostic — applies to any project.

### `repo-conventions`
**Invoke when writing or reviewing code in any TypeScript/Next.js/React project.** Encodes default opinions on TypeScript style, Next.js App Router patterns, React component design, Tailwind usage, file naming, and API structure. Always defers to a repo-level `CLAUDE.md` if one exists.

---

## Usage

### In Cowork (Claude desktop app)

Skills are automatically available in Cowork sessions. Invoke by name in your message or via the skill selector.

### In Claude Code (terminal)

Copy the skill files to `~/.claude/commands/` — each `SKILL.md` becomes a slash command:

```bash
mkdir -p ~/.claude/commands

cp product-architect/SKILL.md ~/.claude/commands/product-architect.md
cp engineering-coach/SKILL.md ~/.claude/commands/engineering-coach.md
cp code-agent-workflow/SKILL.md ~/.claude/commands/code-agent-workflow.md
cp repo-conventions/SKILL.md ~/.claude/commands/repo-conventions.md
```

Then in any Claude Code session:

| Command | When to use |
|---|---|
| `/product-architect` | Before building — strategy, UX, tech choices |
| `/engineering-coach` | Learning a concept, reviewing code, debugging |
| `/code-agent-workflow` | Any time Claude is touching files in a repo |
| `/repo-conventions` | Writing or reviewing TS/Next.js/React code |

Commands can be stacked. For example, starting a coding session with both `/code-agent-workflow` and `/repo-conventions` applies repo discipline and stack conventions together.

---

## Skill Format

Each skill is a markdown file with YAML frontmatter:

```
skill-name/
└── SKILL.md     # frontmatter: name, description — then the full skill prompt
```

The `description` field is used by Cowork for skill discovery and by Claude Code's `/help` output.

---

## Priority Model

These skills are designed to compose with project-level context:

1. **Repo-level `CLAUDE.md`** — always wins for project-specific decisions
2. **These skills** — apply when `CLAUDE.md` is silent
3. **Clarifying question** — when neither covers it and the decision is non-trivial

---

## Updating Skills

Edit the `SKILL.md` in this repo, then re-run the install command above to push changes to Claude Code.

---

## Credits

- **`code-agent-workflow`** and **`repo-conventions`** — adapted from work by [@Hartdrawss](https://x.com/Hartdrawss). Thanks for sharing these — they form the backbone of how Claude interacts with the codebase.
- **`product-architect`** and **`engineering-coach`** — original skills.
