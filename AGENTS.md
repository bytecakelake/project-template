# Agent guidance

## Project

Replace this with what the project does; start with [README.md](README.md).

## Build and test

Replace this with the exact build and test commands.

## Workflow

- Branch from the default branch (`<type>/<topic>`), keep it short-lived, one concern per pull request.
- Changes land through a pull request. Keep it a draft until review is finished; delete the branch after merge.
- Only if this project publishes versions: cut `release/X.Y` from the default branch and tag `vX.Y.Z` there. Fix on the default branch first, then `git cherry-pick -x` into a pull request against the release branch.
