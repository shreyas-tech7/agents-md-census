# Runbook

agents-md-census is a command line tool and a static report. It has no server.

## Start

1. Run `./init.sh`. It makes `.venv`, installs, lints, runs every test and the self-check.
2. Run `make report` to rebuild the dataset, the report site and the README tables from the cache.

## Stop

Nothing keeps running locally. A collect run can be stopped with Ctrl-C. It resumes from its state log next time.

## Deploy

- The report site lives in `docs/report/`. GitHub Pages can serve it from `docs/` once the owner turns Pages on.
- New data comes from the manual `pilot` and `full-run` workflows. Each one commits the dataset to the branch it ran on. Run them on a branch, then open a pull request.

## Roll back

1. Open a pull request that reverts the bad merge commit on `main`.
2. For a bad data run, revert the workflow's "census run" commit the same way.
3. Wait for CI to pass, then merge.

## Check health

- `./init.sh` ends with `init.sh: all checks passed`.
- `make self-check` reports no drifted commands in this repo's own AGENTS.md and CLAUDE.md.
- `make eval` prints the detector's precision and recall on the labeled snippets.

## Rotate a key (owner does this)

`GH_TOKEN` or `GITHUB_TOKEN` is optional. It only raises the GitHub rate limit.

1. Make a new fine-grained token that can read public repos only.
2. Delete the old token in GitHub settings.
3. Set the new value with `export GH_TOKEN=...`. The workflows use the built-in `GITHUB_TOKEN` and need no change.

## Common errors

- Rate limited during collect: the repo is marked failed and the run stops. Run collect again later. Done repos are skipped.
- README test fails: results changed. Run `make report` and commit the output.
- Self-check finds drift: a command in AGENTS.md or CLAUDE.md has no matching Makefile target. Fix the file or the Makefile.
