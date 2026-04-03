# Development team setup (Cursor) — planning & status

This document tracks decisions, layout, and how to use the AI-tools repo with Cursor. Update it as the setup evolves.

## Goals

- **Shared, non–project-specific** tooling in this repo (agents, skills, instructions).
- **Project-specific** rules, domain skills, and conventions stay in each application repo (e.g. `.cursor/rules/`, `.cursor/skills/`).
- **Hierarchy**: You primarily talk to the **lead architect** persona (main Agent + `lead-architect` skill). That persona **delegates** to specialist **subagents** for isolated, parallel work.

## Design choices

### Architect at the “top”

Cursor’s main Agent is the natural “top.” The **`lead-architect` skill** instructs that Agent to behave as product manager / technical lead: discovery, clarification, design, delegation, and summary. Subagents do **not** replace that conversation—they implement focused slices of work when the lead delegates (see [Subagents](https://cursor.com/docs/subagents.md)).

### One frontend subagent vs one per stack

**Recommendation: start with a single `frontend-developer` subagent** whose brief includes React (web), React Native, and native mobile **when you state the stack in the task or context**. Add separate subagents (e.g. `frontend-ios`) only if delegation is repeatedly wrong or context is consistently too large.

Rationale: Cursor’s docs warn against many overlapping subagents; one strong generalist plus explicit stack in the prompt usually scales further than premature fragmentation.

### Inspiration source

Workflow structure is inspired by Anthropic’s [Feature Development Plugin](https://github.com/anthropics/claude-code/tree/main/plugins/feature-dev) (`/feature-dev`), adapted to Cursor (skills + `.cursor/agents/` instead of Claude Code plugins).

## Repository layout

| Path | Purpose |
|------|---------|
| `.cursor/agents/*.md` | Subagent definitions (YAML frontmatter + prompt). **Copy or symlink** into `~/.cursor/agents/` for cross-project use, or keep this repo open as a workspace alongside project repos. |
| `.cursor/skills/lead-architect/SKILL.md` | Skill for the **main** Agent: orchestration, when to delegate, handoff shape. **Copy or symlink** into `~/.cursor/skills/lead-architect/` for global use. |
| `DEVELOPMENT-TEAM-SETUP.md` | This file — decisions and checklist. |
| `README.md` | Quick start and install hints. |

## Implementation checklist

- [x] `README.md` — overview and installation options
- [x] `.cursor/skills/lead-architect/SKILL.md` — orchestration / PM–architect workflow
- [x] `.cursor/agents/frontend-developer.md` — UI across stated stacks
- [x] `.cursor/agents/backend-developer.md` — APIs, data, infra touches in backend
- [x] `.cursor/agents/code-reviewer.md` — review with confidence threshold (inspired by Claude `code-reviewer`)
- [ ] Optional: `architecture-planner.md` subagent — isolated deep-dive design (only if needed)
- [ ] Optional: symlink or install script for Windows (`mklink`) to `~/.cursor/`
- [ ] Per-project: ensure each app repo has `.cursor/rules/` (and skills) for domain specifics

## Using with multiple projects

1. **Global install (recommended for “always on” specialists)**  
   Copy or symlink:
   - `AI-tools/.cursor/agents/*.md` → `~/.cursor/agents/`
   - `AI-tools/.cursor/skills/lead-architect` → `~/.cursor/skills/lead-architect`

2. **Workspace-only**  
   Open Terraformer (or another repo) as the main workspace; add AI-tools as a second folder if you want to edit agents in-repo without symlinks.

3. **Per-project rules**  
   Keep Terraformer-specific guidance in Terraformer’s `.cursor/rules/` and skills; the lead-architect skill explicitly defers to those.

## Revision log

| Date | Change |
|------|--------|
| 2026-04-03 | Initial structure: lead-architect skill + three subagents + docs |
