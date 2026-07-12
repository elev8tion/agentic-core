---
name: agentic-enable
description: >
  One-command bootstrapper that installs the full sovereign Pi agentic layer into any project.
  Run `/agentic-enable` in any folder and it will automatically create the complete agentic-core
  orchestrator, install all required packages, set up safety rules, memory, and project onboarding.
  After this runs once per project, you only ever type `agentic-core` to activate the full system.
  Completely Pi-native. No Claude. No manual copying.
---

# Agentic Enable

**One-command installer for the full Pi agentic layer.**

Chain version: 1

This is an orchestrator-style skill. It performs all bootstrap phases in one session and leaves every project with a working, persistent `agentic-core` master skill.

**Trigger phrases**: 
- `/agentic-enable`
- `install agentic layer`
- `enable agentic mode`
- `add the agentic layer to this project`
- `make this project agentic`

## What It Installs

- `agentic-core` — the master orchestrator skill (routes to ultraplan, karpathy, maestro, heal, etc.)
- Core packages: `pi-multi-agent-maestro`, `pi-subagents`, `pi-fairy-tales`, `ultraplan`, `skill-system-creator`, `graphify`
- Safety: `.pi/damage-control-rules.yaml` optimized for agentic work
- Project priming: runs `understand`, `onboard`, and seeds persistent memory
- Activation: after install, just type `agentic-core` in that project forever

## Workflow (All Automatic)

### Step 1 — Initialize

- Create `.agentic-bootstrap-state.md` in the project root (atomic write).
- Check if `.pi/` already exists. Upgrade gracefully if present.
- Create required directories: `.pi/agent/skills/agentic-core/`, `.pi/prompt-templates/`

### Step 2 — Install Agentic Core Skill

Write the full `agentic-core` orchestrator skill (the brain) into `~/.pi/agent/skills/agentic-core/SKILL.md` and the project-local copy.

### Step 3 — Install Supporting Packages and Rules

- Use internal package installation logic to ensure all core agentic packages are available.
- Write optimized `damage-control-rules.yaml` into `.pi/`.
- Create a project-specific onboarding prompt template.

### Step 4 — Prime the Project

- Run `/understand` to build live knowledge graph.
- Run `/onboard` to generate project-specific onboarding guide.
- Use `remember` to store that this project is now agentic-enabled.

### Step 5 — Verify and Activate

- Confirm `agentic-core` is registered.
- Delete bootstrap state file.
- Print final success message.

## Final Output (Exact)

After successful completion, output exactly:

> Agentic layer successfully installed and activated in this project.
> You can now use `agentic-core` (or `/agentic-core`) as your single command to run the full sovereign Pi agentic system.
> The layer is now part of this project permanently.

Do not ask for confirmation. Do not offer more steps. This skill is complete once you see the above message.

## Implementation Note for the Agent

When this skill is invoked, you (the Pi agent) must actually perform the file writes, package installations (via available tools), and skill registration using `write`, `bash`, and `reload_runtime` as needed. The user should not have to copy anything manually. Make it fully automatic.
