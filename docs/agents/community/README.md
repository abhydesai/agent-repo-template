# Community files

The texts of the files GitHub's "Community standards" checklist looks for: a code of
conduct, a contributing guide, a security policy, issue forms and a pull request
template. GitHub does not read this folder, so they are no repo's own files until they
are moved. `docs/agents/START.md` sends the agent here. These steps also work on their
own, to add the files to a project that has already started. A text is changed in the
template, not in a project.

## 1. Ask

Ask the user which of these files the project gets. A private repo gets at most the pull
request template, because the checklist and private vulnerability reporting are for
public repos.

| File here                  | Goes to                            | Fits                                           |
| -------------------------- | ---------------------------------- | ---------------------------------------------- |
| `CODE_OF_CONDUCT.md`       | `CODE_OF_CONDUCT.md`               | A public repo.                                 |
| `CONTRIBUTING.md`          | `CONTRIBUTING.md`                  | A public repo.                                 |
| `SECURITY.md`              | `SECURITY.md`                      | A public repo.                                 |
| `ISSUE_TEMPLATE/`          | `.github/ISSUE_TEMPLATE/`          | A public repo that takes `SECURITY.md`.        |
| `pull_request_template.md` | `.github/pull_request_template.md` | A repo whose changes go through pull requests. |

If the user takes `CONTRIBUTING.md` or the pull request template, also ask whether a
pull request has a size limit in changed lines.

## 2. Place the files

Copy each file the user said yes to into its place.

## 3. Fill them in

| Placeholder             | What goes in                                                              |
| ----------------------- | ------------------------------------------------------------------------- |
| `{{project_name}}`      | The project's name, as in the README's title.                             |
| `{{repo}}`              | `owner/name` on GitHub, from `git remote get-url origin`, or ask.         |
| `{{check_command}}`     | The command under "Before the merge" in `AGENTS.md`.                      |
| `{{max_changed_lines}}` | The most changed lines a pull request may have.                           |
| `{{supported}}`         | "the latest released version" if the project is released in versions, else "the `main` branch". |

A block runs from `<!-- if:name -->` to `<!-- end:name -->`. Keep its lines if the
condition holds, delete them if not, and delete the two marker lines either way.

| Block      | Kept when                                                             |
| ---------- | --------------------------------------------------------------------- |
| `keys`     | The project holds keys or handles personal data.                      |
| `versions` | The project is released in versions.                                  |
| `review`   | `ai-code-review` reviews each change before the merge.                |
| `size`     | The user named a size limit for a pull request.                       |
| `license`  | The repo has a `LICENSE`.                                             |
| `conduct`  | `CODE_OF_CONDUCT.md` was added.                                       |
| `security` | `SECURITY.md` was added.                                              |
| `issues`   | `ISSUE_TEMPLATE/` was added.                                          |

Delete a heading left with nothing under it. Search the copied files for `{{` and `if:`.
Neither may be left.

## 4. Settings

Do this once the files are on `main` on GitHub. Ask the user before each command that
changes a setting.

- If `SECURITY.md` was added, turn on private vulnerability reporting, then read it
  back:

  ```
  gh api -X PUT "repos/{owner}/{repo}/private-vulnerability-reporting"
  gh api "repos/{owner}/{repo}/private-vulnerability-reporting"
  ```

  If the command fails, the user turns it on in the repo's settings, under "Code
  security".
- Tell the user that a security report sends a notification only to someone who
  watches the repo with "All activity", or with "Custom" and "Security alerts" ticked.
- Tell the user to open the repo's "Insights", then "Community standards", and check
  that each file added is ticked.

## 5. Finish

Add an entry to `docs/DECISIONS.md`: which files were added, which the user declined,
and the template version they came from. In a project that is starting, delete this
folder.
