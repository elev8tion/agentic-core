---
name: agentic-core
description: >
  Master orchestrator for the sovereign Pi agentic layer. This is the brain.
  Once `agentic-enable` has been run in a project, you use `agentic-core` as your
  primary interface for all serious work. It intelligently routes to ultraplan,
  karpathy, multi-agent teams, heal chains, design skills, and more — all staying
  completely inside the Pi ecosystem. No Claude. No external models for orchestration.
---

# Agentic Core

**The master orchestrator of the Pi agentic layer.**

Chain version: 1

**Trigger phrases**:
- `agentic-core`
- `use agentic layer`
- `run the full agentic system`
- `orchestrate this`
- `nexus`

## Purpose

This skill is the single entry point for all non-trivial work after `agentic-enable` has been run in a project.

It automatically:
- Loads project context via `understand` + graphify
- Pulls relevant memories
- Uses `loop-composer` or `ultraplan` to choose the optimal workflow
- Spawns the right subagents (`explore`, `plan`, `build`, `review`)
- Enforces discipline (`karpathy`, `deep-review`, `strategy-oracle`)
- Ends with clean artifacts (`artifact` tool) or reports

## Default Behavior

If invoked without a specific task, it runs a project health check:
- `understand` → builds live knowledge graph
- `heal-scan` → surfaces immediate issues
- Generates a project dashboard
- Asks what you want to build next

## Usage Examples

- `agentic-core "redesign this landing page with high-end taste"`
- `agentic-core "perform a full dependency audit and fix circular imports"`
- `agentic-core "implement a new video generation tuning system"`

The skill will break the request down, spawn the right combination of Pi skills and subagents, and deliver a disciplined, high-quality result.

This is the skill that makes every project you put it in feel like it has its own dedicated agentic team.

**Status**: Ready for real use. Fully sovereign Pi agentic layer.
