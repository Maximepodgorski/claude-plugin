<div align="center">

```
 ██████╗██╗      █████╗ ██╗   ██╗██████╗ ███████╗
██╔════╝██║     ██╔══██╗██║   ██║██╔══██╗██╔════╝
██║     ██║     ███████║██║   ██║██║  ██║█████╗
██║     ██║     ██╔══██║██║   ██║██║  ██║██╔══╝
╚██████╗███████╗██║  ██║╚██████╔╝██████╔╝███████╗
 ╚═════╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚═════╝ ╚══════╝

██████╗ ██╗     ██╗   ██╗ ██████╗ ██╗███╗   ██╗
██╔══██╗██║     ██║   ██║██╔════╝ ██║████╗  ██║
██████╔╝██║     ██║   ██║██║  ███╗██║██╔██╗ ██║
██╔═══╝ ██║     ██║   ██║██║   ██║██║██║╚██╗██║
██║     ███████╗╚██████╔╝╚██████╔╝██║██║ ╚████║
╚═╝     ╚══════╝ ╚═════╝  ╚═════╝ ╚═╝╚═╝  ╚═══╝
```

**Skills for Claude Code. Install once, use everywhere.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-1.1-blue.svg)](./)

</div>

---

## What Is This?

A plugin for [Claude Code](https://claude.ai/code) that adds specialized skills to your agent. Each skill encodes deep domain knowledge — standards, patterns, checklists, templates — so Claude operates like a senior specialist.

Skills are loaded from [agent-skills](https://github.com/Maximepodgorski/agent-skills) via git submodule.

### Install

```
/plugin marketplace add Maximepodgorski/claude-plugin
/plugin install claude-plugin@maximepodgorski
```

---

## Available Skills

### Component — Design System Workflow

> **Figma to production. DS-compliant. Zero hardcoded values.**

Give Claude a Figma link or a description, and it handles the rest — spec, spec-review, docs, implementation, review, audit. It enforces Atomic Design, BEM, DTCG tokens, WCAG 2.1 AA and catches every hardcoded `#hex` or `16px` before it hits your codebase.

**Stack-agnostic:** React · Vue · Svelte · Angular · Web Components.

#### 6 Actions

| Action | What it does | Output |
|--------|-------------|--------|
| **`spec`** | Generate a component spec from Figma or description | Spec in `ds/specs/active/` |
| **`spec-review`** | Multi-perspective spec review (4 parallel reviewers) | Consolidated review with verdicts |
| **`doc`** | Generate component documentation | `doc.md` next to your component |
| **`dev`** | Implement the component (iterative ship loop) | Production-ready code |
| **`review`** | Check compliance against 5 DS principles | COMPLIANT / NEEDS WORK / NON-COMPLIANT |
| **`audit`** | Audit an entire directory or design system | Report in `ds/audits/active/` |

#### Spec-Review: 4 Parallel Perspectives

| Perspective | Focus | Verdict |
|-------------|-------|---------|
| **Front Engineer** | Implementability, types, edge cases, testability | READY / NEEDS WORK / BLOCKED |
| **DS Manager** | Consistency, naming, tokens, composition, API surface | CONSISTENT / NEEDS ALIGNMENT / INCONSISTENT |
| **Accessibility Specialist** | WCAG 2.1 AA, keyboard, ARIA, screen reader, contrast | ACCESSIBLE / GAPS / NON-COMPLIANT |
| **Product Designer** | Design intent, states, responsive, content flexibility | FAITHFUL / DRIFT / MISSING INTENT |

Consolidated verdicts: **APPROVED** · **APPROVED WITH NOTES** · **NEEDS REVISION** · **BLOCKED**

#### Workflow

```
┌──────┐     ┌─────────────┐     ┌─────────┐     ┌─────────┐     ┌──────────┐
│ spec │────▶│ spec-review │────▶│   doc   │────▶│   dev   │────▶│  review  │
│      │     │ (4 experts)  │     │(doc it) │     │(build it)│    │(check it)│
└──────┘     └─────────────┘     └─────────┘     └─────────┘     └──────────┘

Quick path:     dev Button [figma-link]
Spec validation: spec-review Button
Maintenance:    review src/components/Button.vue
System-wide:    audit src/components/
```

#### What It Enforces

| Principle | Standard | What it checks |
|-----------|----------|----------------|
| **Composition** | Atomic Design (Brad Frost) | Component hierarchy, single responsibility, compound patterns |
| **Naming** | BEM | Block__Element--Modifier, prop/event naming conventions |
| **Tokens** | DTCG (W3C) | Zero hardcoded values — every color, spacing, radius must use a token |
| **Props API** | Component API patterns | Max 7 props, smart defaults, strict types, slots over props |
| **Accessibility** | WCAG 2.1 AA | Semantic HTML, keyboard nav, ARIA, focus management, contrast 4.5:1 |

---

## Two Ways to Work

### From Figma (via MCP)

Paste a Figma link — the plugin extracts the component tree, props, variants, and tokens automatically via [Figma MCP](https://github.com/anthropics/claude-code/blob/main/docs/figma.md).

```
/claude-plugin:component spec Button https://figma.com/design/abc123/...?node-id=1-2
/claude-plugin:component dev Button https://figma.com/design/abc123/...?node-id=1-2
```

```
Figma link
  │
  ▼
┌──────────────────────────┐
│  Figma MCP extracts:     │
│  - Component hierarchy   │
│  - Props & variants      │
│  - Design tokens used    │
│  - Screenshot            │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  Cross-references with   │
│  your codebase:          │
│  - Existing tokens       │
│  - Naming conventions    │
│  - Project patterns      │
└────────────┬─────────────┘
             │
             ▼
       Production code
```

### From Description (no Figma needed)

Just describe what you need. The plugin scans your project for existing tokens and conventions.

```
/claude-plugin:component spec Button
/claude-plugin:component dev "A toggle switch with on/off states, supports disabled"
```

---

## Usage Examples

```bash
# Spec from Figma
/claude-plugin:component spec Button https://figma.com/design/...

# Spec from description
/claude-plugin:component spec "Dropdown menu with search and keyboard nav"

# Review spec from 4 expert perspectives
/claude-plugin:component spec-review Button

# Implement with ship loop
/claude-plugin:component dev Button https://figma.com/design/...

# Generate docs for existing component
/claude-plugin:component doc src/components/Button/Button.vue

# DS compliance check
/claude-plugin:component review src/components/Button.vue

# Audit entire library
/claude-plugin:component audit src/components/
```

---

## Plugin Structure

```
claude-plugin/
├── .claude-plugin/
│   ├── plugin.json                   ← Plugin manifest
│   └── marketplace.json              ← Marketplace definition
└── skills/                           ← Git submodule (agent-skills)
    └── component/                    ← Component skill
        ├── SKILL.md                  ← Entry point, action router
        ├── CHANGELOG.md              ← Release notes
        └── references/
            ├── actions/              ← What the skill does
            │   ├── spec.md
            │   ├── spec-review.md
            │   ├── doc.md
            │   ├── dev.md
            │   ├── review.md
            │   └── audit.md
            ├── principles/           ← What the skill knows
            │   ├── composition.md
            │   ├── naming.md
            │   ├── tokens.md
            │   ├── props-api.md
            │   └── accessibility.md
            └── templates/            ← What the skill outputs
                ├── spec.md
                ├── doc.md
                ├── audit-report.md
                └── *-output.md
```

---

## Also Available As an Agent Skill

This plugin is for **Claude Code** specifically. If you use other agents (Cursor, Codex, OpenCode, Windsurf...), install the cross-platform [Agent Skill](https://github.com/Maximepodgorski/agent-skills) instead:

```bash
npx skills add Maximepodgorski/agent-skills --skill component
```

---

## Contributing

Fork it, adapt it, improve it. PRs and issues welcome.

---

## License

MIT — free to use, modify, and distribute.
