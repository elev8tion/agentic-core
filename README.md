# agentic-core

**A sovereign Pi agentic layer** — one command to turn any project into a full Pi-native multi-agent system.

No Claude. No Cursor. No external orchestration. Just pure Pi skills, subagents, chains, memory, and discipline.

## What it gives you

When you run `/agentic-enable` in any project, it installs:

- `agentic-core` — the master orchestrator skill
- Full support for `ultraplan`, `karpathy`, `pi-multi-agent-maestro`, `heal`, `onboard`, `deep-review`, and all other Pi skills
- Persistent memory across sessions
- Safety rules via `damage-control-sentinel`
- Automatic project understanding and onboarding

After the one-time setup, you only ever type `agentic-core` (or `/agentic-core`) to activate the full agentic system in that project.

## Installation

In any project, simply run:

```bash
/agentic-enable
```

This command:
- Creates the full `.pi/` agentic layer
- Installs all required Pi packages
- Sets up safety rules
- Primes the project with knowledge graph + memory
- Activates `agentic-core` as your new primary interface

## Usage

```bash
agentic-core "redesign the landing page with premium taste"
agentic-core "audit this codebase for structural risks"
agentic-core "build a new feature that does X"
```

The skill intelligently routes to the right combination of ultraplan, karpathy discipline, multi-agent teams, heal chains, etc.

## Repository Structure

```
.pi/
├── agent/
│   └── skills/
│       ├── agentic-enable/     # Bootstrapper (one-command installer)
│       └── agentic-core/       # Master orchestrator
├── damage-control-rules.yaml
└── prompt-templates/
```

## Why this exists

This repository packages the exact agentic layer we built together so others can instantly add the same sovereign Pi-powered agentic capability to their own projects with a single command.

Made with ❤️ for the Pi community.

---

**Created by**: Pi agentic layer (via skill-system-creator)
**License**: MIT — use freely, modify, share, fork.
```

## How to Contribute

Pull requests welcome — especially new phase skills, better orchestrators, or improved safety rules.

## Quick Start in a New Project

```bash
cd your-project
/agentic-enable
agentic-core "your task here"
```

That's it. The agentic layer is now part of your project permanently.
