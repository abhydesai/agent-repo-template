# Agent repo template

A minimal template for starting repos that coding agents work in. It holds plain Markdown
instructions that any agent can follow.

## Files

| File                       | What it holds                                                                               |
| -------------------------- | ------------------------------------------------------------------------------------------- |
| `AGENTS.md`                | The entry point. Most coding agents load it on their own, and it points to the other files. |
| `docs/agents/START.md`     | The steps the agent follows once to start a project. The last step deletes the file.        |
| `docs/agents/STANDARDS.md` | Coding standards.                                                                           |
| `docs/agents/CHECKS.md`    | The checks, hooks and CI to set up, and the default tools for them.                         |
| `docs/agents/REVIEW.md`    | How to review a change: a read first, then the paid review, and what it reports.            |
| `docs/agents/IMPROVE.md`   | Steps the agent runs before a merge to correct repeated mistakes.                           |
| `docs/agents/community/`   | The community files a public project may take, such as a code of conduct.                   |
| `docs/SPEC.md`             | How the whole app works. Empty until a project fills it in.                                 |
| `docs/TECH_STACK.md`       | The main technology choices. Empty until a project fills it in.                             |
| `docs/DECISIONS.md`        | A dated log of what was chosen and what was not built.                                      |
| `docs/PROPOSED.md`         | A dated list of what has been proposed and not yet agreed.                                  |
| `docs/work/`               | One file per piece of work in progress, deleted when the work merges.                       |
| `docs/images/`             | The images used in the documents, such as the architecture diagram in the spec.             |

## Starting a project

1. Copy this template into a new repo with `git archive`, which leaves out the
   template's own `.github/`, `LICENSE` and `.gitattributes`.
2. Open a coding agent in the repo and describe the app you want to build.

The agent then follows `docs/agents/START.md`. It asks about the project and about the
way of working, gets `docs/SPEC.md` and `docs/TECH_STACK.md` written and confirmed by you,
replaces this README with the project's own, and sets up the checks. It writes no code for
the app until the CI workflow has passed once on GitHub.

The default tools in `docs/agents/CHECKS.md` are for a TypeScript and React frontend with
a Python backend. For another stack, the agent sets up the equivalent checks and confirms
the tools with you.

## Versions

The version of the template is the date at the top of `AGENTS.md`, and each version has a
git tag of the same name in this repo. A project keeps the line, so it shows which version
the project started from. When the template changes, update the date and add the tag.
A second version on the same day adds a number, as in `2026-12-04.1`, so a tag that
exists is not moved.
