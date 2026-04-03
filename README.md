# AI-tools

Shared **Cursor** configuration for AI-orchestrated development: **skills** and **subagent** definitions that apply across projects. Put **project-specific** rules and skills in each application repository (for example `.cursor/rules/` and `.cursor/skills/` there).

## What’s inside

| Piece | Role |
|-------|------|
| **[`lead-architect` skill](.cursor/skills/lead-architect/SKILL.md)** | Teaches the **main** Agent to act as PM / tech lead: clarify requirements, design, delegate, and summarize. This is the primary persona you talk to. |
| **[`frontend-developer`](.cursor/agents/frontend-developer.md)** | Subagent for UI work (state the stack: web, React Native, iOS, etc.). |
| **[`backend-developer`](.cursor/agents/backend-developer.md)** | Subagent for server-side work. |
| **[`code-reviewer`](.cursor/agents/code-reviewer.md)** | Subagent for focused review (readonly-friendly). |

Workflow ideas are inspired by Anthropic’s [feature-dev](https://github.com/anthropics/claude-code/tree/main/plugins/feature-dev) plugin; this repo targets **Cursor** ([subagents](https://cursor.com/docs/subagents.md), [skills](https://cursor.com/docs/skills.md)).

## Install (pick one)

### Option A — User scope (all projects)

Copy or symlink into your Cursor user folders:

- `agents`: this repo’s `.cursor/agents/*.md` → `~/.cursor/agents/`
- `skills`: this repo’s `.cursor/skills/lead-architect` → `~/.cursor/skills/lead-architect`

On Windows, `~` is typically `C:\Users\<you>\`.

### Option B — Keep definitions in-repo only

Add this repository as a workspace root in Cursor when you want to edit agents; for day-to-day coding in another repo, still use **Option A** so subagents load without opening AI-tools.

## Usage

1. Enable or invoke the **lead-architect** skill when starting substantial feature work (see the skill file for triggers).
2. Ask the main Agent to delegate with explicit subagent names, e.g. `> /frontend-developer implement the modal`, or describe parallel work so it spawns multiple subagents.
3. Rely on each **project’s** `.cursor/rules/` for naming, stack, and domain conventions.

More detail, decisions, and a checklist: **[DEVELOPMENT-TEAM-SETUP.md](DEVELOPMENT-TEAM-SETUP.md)**.
