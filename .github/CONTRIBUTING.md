# Contributing to agent-repo-template

This repo is the template. A change to `AGENTS.md` or `docs/` reaches every project
started from it afterwards, and none started before. It is maintained by one person in
their own time.

## What is where

- `AGENTS.md` and `docs/` are copied into every project. `AGENTS.md` and
  `docs/agents/REVIEW.md` say how work is done and reviewed there.
- `docs/agents/community/` holds the community files a project takes under its own
  name. Write there only what is true of any project. The rest is a placeholder or a
  block, as its `README.md` describes, and a new one is added to the tables there.
- `.github/`, `LICENSE` and `.gitattributes` are the template's own. `.gitattributes`
  keeps them out of the copy. A new file of the template's own gets a line there.

## A change

- For more than a small fix, open an issue first.
- Keep the files plain Markdown and YAML any coding agent can follow, wrapped at 90
  characters as the other files are.
- Try it. Copy the template with `git archive HEAD | tar -x -C <an empty folder>`,
  check that the copy holds no `.github/`, `LICENSE` or `.gitattributes`, and follow
  `docs/agents/START.md` there with a coding agent as far as the change reaches.
- Leave the version alone. The maintainer sets the version in `AGENTS.md` and the tag,
  as "Versions" in `README.md` says.

What you contribute is under the repo's [LICENSE](../LICENSE). The
[code of conduct](CODE_OF_CONDUCT.md) applies in this repo's issues and pull requests. A
security problem goes through [SECURITY.md](SECURITY.md), not an issue.
