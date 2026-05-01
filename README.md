# cursor_config

My personal, reusable Cursor setup: custom slash commands and related snippets you can drop into any machine or project.

## What’s here

| Path        | Purpose                                                                    |
| ----------- | -------------------------------------------------------------------------- |
| `commands/` | Markdown definitions for [Cursor custom commands](https://docs.cursor.com) |

### Commands

- **`rc`** (`rc.md`) — Review the current branch: runs a diff against a staging (or named) branch, summarizes changes, and gives numbered, goal-focused recommendations (security, performance, tests, minimal churn).
- **`rp`** (`rp.md`) — Review an implementation _plan_: checks feasibility against the codebase, same tight recommendation style, then asks the agent to update the plan.
- **`rux`** (`rux.md`) — Review a UX/UI plan: patterns, consistency, states, accessibility; no drive-by refactors; updates the plan when there are concrete fixes.

Each file is written as review-only instructions (no unsolicited codebase edits inside the command text itself).

## Using this repo

1. **Per project** — Copy or symlink the `.md` files into that project’s `.cursor/commands/` (create the folder if it does not exist). Cursor picks up command names from the filenames (e.g. `rc.md` → `rc`).

2. **Globally** — If you keep user-level Cursor config in your home directory, put the same files wherever your Cursor install expects user commands (often `~/.cursor/commands/` on desktop; confirm in Cursor Settings → Rules / docs for your version).

3. **Keep this repo as the source of truth** — Edit here, then sync copies or symlinks so all machines stay aligned.

## Adding more

New commands are just new `.md` files under `commands/` with clear instructions for the agent. Match the style of the existing ones if you want the same “numbered, necessary-only” review behavior.
