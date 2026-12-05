# SCOPE

csvmend can ask a language model for a cleaning plan. The model writes a plan in a small JSON language. Plain code checks the plan and runs it. The model never edits data.

## What it may do

- Send the target schema, a column profile and at most 20 sample rows to Groq or OpenRouter, only with `--record`.
- Save the model answer under `fixtures/llm/` with the sha256 of the prompt.
- Run a checked plan on a copy of the input. Write `clean.csv`, `plan.json`, `changes.csv` and `run.json` to the output folder.

## What it must never do

- Run model output as code. Plans are data.
- Overwrite the input file. `executor.run` refuses an output folder that would.
- Send more than 20 rows or any file other than the one being cleaned.
- Send, post, pay or delete anything outside the output folder.
- Print or store an API key. Keys stay in the environment.
- Call a provider from tests or CI. `tests/conftest.py` blocks network access.

## Steps that need a human yes

- Running `--record`. It sends sample rows to an outside provider and uses free-tier limits.
- Cleaning a real file that holds personal data. The 20 sample rows leave the machine in record mode. Use the rule baseline for such files.
- Running a plan on a real file. Read `plan.json` first.
