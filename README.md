# agent-repo-template

A minimal template for starting repos that coding agents work in. It holds plain Markdown
instructions that any agent can follow.

## Files

| File | What it holds |
|---|---|
| `AGENTS.md` | The entry point. Most coding agents load it on their own, and it points to the other files. |
| `STANDARDS.md` | Coding standards. |
| `CHECKS.md` | The checks, hooks and CI to set up, and the default tools for them. |
| `REVIEW.md` | What a review of a change checks and reports. |
| `IMPROVE.md` | Steps the agent runs before a merge to correct repeated mistakes. |
| `SPEC.md` | How the whole app works. Empty until a project fills it in. |
| `TECH_STACK.md` | The main technology choices. Empty until a project fills it in. |
| `DECISIONS.md` | A dated log of what was chosen and what was not built. |
| `docs/work/` | One file per piece of work in progress, deleted when the work merges. |

## Starting a project

1. Create a new repo from this template.
2. Open a coding agent in the repo and describe the app you want to build.

The agent then follows "Starting a new project" in `AGENTS.md`: it asks what the app is,
writes `SPEC.md` and `TECH_STACK.md` for you to confirm, and sets up the checks.

The default tools in `CHECKS.md` are for a TypeScript and React frontend with a Python
backend. For another stack, the agent sets up the equivalent checks and confirms the tools
with you.
