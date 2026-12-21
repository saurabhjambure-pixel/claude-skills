# claude-skills

A collection of Claude Code skills for product architecture, engineering coaching, code agent workflow discipline, and TypeScript/React/Next.js conventions. These encode default working styles, technical conventions, and agent behaviour — composable and stack-agnostic where possible.

---

## Install via Marketplace

In Claude Code:

```
/plugin marketplace add saurabhjambure-pixel/claude-skills
/plugin install product-builder-skills@saurabh-skills
```

This installs all four skills. Plugin skills are namespaced, so invoke them as `/product-builder-skills:product-architect` and so on (Claude also picks them up automatically from their descriptions). To update later, run `/plugin marketplace update saurabh-skills`.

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

### In Claude Code (terminal), without the marketplace

Copy each skill folder to `~/.claude/skills/`:

```bash
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

Then in any Claude Code session (manual copies use the short names; marketplace installs add the `product-builder-skills:` prefix):

| Command | When to use |
|---|---|
| `/product-architect` | Before building — strategy, UX, tech choices |
| `/engineering-coach` | Learning a concept, reviewing code, debugging |
| `/code-agent-workflow` | Any time Claude is touching files in a repo |
| `/repo-conventions` | Writing or reviewing TS/Next.js/React code |

Commands can be stacked. For example, starting a coding session with both `/code-agent-workflow` and `/repo-conventions` applies repo discipline and stack conventions together.

---

## Repo Layout

```
.claude-plugin/
├── marketplace.json   # marketplace catalog: lists this repo as one plugin
└── plugin.json        # plugin manifest: name, version, author
skills/
└── skill-name/
    └── SKILL.md       # frontmatter: name, description — then the full skill prompt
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

Edit the `SKILL.md` under `skills/`, bump `version` in `.claude-plugin/plugin.json` (the only place it is set), push, then run `/plugin marketplace update saurabh-skills`.

---

## Credits

- **`code-agent-workflow`** and **`repo-conventions`** — adapted from work by [@Hartdrawss](https://x.com/Hartdrawss). Thanks for sharing these — they form the backbone of how Claude interacts with the codebase.
- **`product-architect`** and **`engineering-coach`** — original skills.

---

## License

[MIT](LICENSE). The adapted skills credited above remain credited to their original author.
