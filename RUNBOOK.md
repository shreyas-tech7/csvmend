# RUNBOOK

csvmend is a command line tool. It has no server, no database and no live URL.

## Start

1. Install Python 3.11 or newer and git. `uv` is optional and faster.
2. Run `./init.sh`. It makes `.venv`, installs the project, lints and runs every test offline.
3. Run `.venv/bin/csvmend demo` to clean one small table.
4. Run `.venv/bin/csvmend bench` and then `.venv/bin/csvmend readme` to refresh results and the README tables.

## Stop

Nothing keeps running. Press Ctrl+C to stop a long `bench` run. Generated datasets in `.cache/bench` are reused on the next run.

## Deploy

There is nothing to deploy. A merge to `main` runs CI. A release is a git tag that the owner makes on GitHub.

## Roll back

1. Find the merge commit on `main`.
2. On GitHub, open the pull request and press Revert. Or run `git revert -m 1 <merge-sha>` on a new branch and open a pull request.
3. Wait for CI to pass, then merge.

## Check health

- `./init.sh` prints `init.sh: all checks passed`.
- `.venv/bin/csvmend readme --check` exits 0.
- `.venv/bin/csvmend demo` prints a before and after table.
- The CI badge on the README is green.

## Rotate a key (owner steps)

The keys are used only by `--record`.

1. Make a new key in the Groq or OpenRouter dashboard.
2. Put it in your local `.env` as `GROQ_API_KEY` or `OPENROUTER_API_KEY`.
3. If a workflow uses it, update the GitHub Actions secret with the same name.
4. Delete the old key in the provider dashboard.

## Common errors

| Error | Cause | Fix |
| --- | --- | --- |
| `--record needs GROQ_API_KEY in the environment` | The key is not set | Set it in `.env` or the shell |
| `fixture ... was recorded for a different prompt` | The prompt changed after the fixture was saved | Record the fixture again with `--record` |
| `INVALID step N: ...` from `csvmend plan` | The plan breaks a rule of the plan language | Read the message, fix the plan JSON or the schema |
| `the output folder would overwrite the input file` | `--out` points at the input folder with the same file name | Pick another `--out` folder |
| `out of date:` from `readme --check` | Results changed but the README did not | Run `csvmend readme` and commit the result |
