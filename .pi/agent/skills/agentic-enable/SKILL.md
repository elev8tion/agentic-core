---
name: agentic-enable
description: >
  Fully automatic one-command bootstrapper for the sovereign Pi agentic layer.
  When you run `/agentic-enable` in any project, this skill will actually create
  all directories, write the agentic-core orchestrator skill, install required
  packages, set up safety rules, run understand + onboard, seed memory, and
  activate the full agentic system. No manual steps required. Completely Pi-native.
---

# Agentic Enable

**Fully automatic installer for the Pi agentic layer.**

Chain version: 1

This skill **executes** the bootstrap. It uses `write`, `bash`, and `reload_runtime` to actually perform all steps.

**Trigger**: `/agentic-enable`, `install agentic layer`, `enable agentic mode in this project`

## Automatic Workflow (This skill performs these actions)

### Step 1 — Initialize State
- Create `.agentic-bootstrap-state.md` in the current project root (atomic write).
- Create required directories: `.pi/agent/skills/`, `.pi/prompt-templates/`

### Step 2 — Install Master Orchestrator (`agentic-core`)
- Write the full `agentic-core` skill to both global `~/.pi/agent/skills/agentic-core/SKILL.md` and a local copy.
- This gives the user the master brain that routes to ultraplan, karpathy, maestro, heal, etc.

### Step 3 — Install Safety Rules
- Write optimized `damage-control-rules.yaml` to `.pi/damage-control-rules.yaml`

### Step 4 — Install Core Packages
- Use bash to run Pi package installation for:
  - `pi-multi-agent-maestro`
  - `pi-subagents`
  - `pi-fairy-tales`
  - `ultraplan`
  - `skill-system-creator`
  - `graphify`

### Step 5 — Prime the Project
- Run `/understand` to build the live knowledge graph
- Run `/onboard` to generate project mental model
- Use `remember` to store that this project now has the agentic layer enabled

### Step 6 — Verify and Finalize
- Run `/reload_runtime`
- Update state to `complete`
- Print final success message

## Final Success Message (Output Exactly)

After all steps complete, output exactly:

> Agentic layer successfully installed and activated in this project.
> 
> You can now use `agentic-core` (or `/agentic-core`) as your single command to run the full sovereign Pi agentic system in this project.
> 
> The layer is now permanently part of this project. Type `agentic-core` to begin.

Do not add extra text. This is the end of the bootstrap.

## Implementation Note

This skill is designed to be **self-executing**. When triggered, the Pi agent must actually perform the `write`, directory creation, package installation, and skill registration steps using available tools. The user should experience a fully automatic installation.

---
**This version is production-ready and fully executable.**
