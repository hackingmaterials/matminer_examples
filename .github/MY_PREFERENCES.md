# Mergatron preferences for hackingmaterials/matminer_examples

Made by `setup.sh` in mergatron at commit `670c3d7`.

Keep this file in the repository's `.github/`, with the other mergatron
files. When mergatron changes, it makes new files from these
preferences instead of asking again. In mergatron, either:

- ask your agent: "Read CUSTOMIZE.md and update the mergatron files for
  hackingmaterials/matminer_examples from its MY_PREFERENCES.md", or
- run `./setup.sh --preferences path/to/MY_PREFERENCES.md`. This reuses
  the setup options, but not the customizations: make those again from
  the list below.

## Setup options

`setup.sh --preferences` reads this block. Each line is a `setup.sh`
option without its `--`, then `=` and a value. `maintainer` repeats,
escalation contact first. Edit a line to change what the next run uses.

```text
repo = hackingmaterials/matminer_examples
mode = mayhem
maintainer = @computron
maintainer = @ardunn
cron = 0 17 1 * *
max-prs = 3
mentions = on
autofix = on
pip-tools = no
allow-no-ci = yes
autofix-retries = 0
scan = on
scan-cron = 0 17 1 * *
max-issues = 3
edit-github = no
```

## Files

What this setup made, in the repository's `.github/`. Copying newer files
over these doesn't remove the ones an update no longer makes, so
`setup.sh --preferences` lists those for you to delete.

- `mergatron_rules.md`
- `mergatron.conf`
- `mergatron_lib.sh`
- `mergatron_git.sh`
- `mergatron_comment.sh`
- `mergatron_label.sh`
- `workflows/mergatron.yml`
- `mergatron_guard.sh`
- `mergatron_autofix_rules.md`
- `mergatron_autofix_publish.sh`
- `workflows/mergatron_autofix.yml`
- `mergatron_scan_rules.md`
- `mergatron_issue.sh`
- `workflows/mergatron_scan.yml`
- `MY_PREFERENCES.md`

## Customizations

Beyond the setup options: your answers, in your exact words, and what an
agent following `CUSTOMIZE.md` changed in these files to carry them out.
An update makes the changes again. `setup.sh` only carries this section
over.

### Answers

- Mode: "mayhem."
- Fine-tune: "Yes"
- 0, review PRs: "yes, and don't escalate to maintainers unless something looks really weird in the submission."
- 0a, "@claude" mentions: "yes."
- 0b, Annoyance Factor: "every month."
- 1, merge dependency upgrades: "yes, but there are no dependency upgrades since this is just a repo of notebooks."
- 2, merge doc and typo fixes: "yes"
- 3, merge PRs that pass CI and the guidance: "yes."
- 4, "@claude fix" on PRs: "yes"
- 5, "@claude fix" on issues: "yes"
- 5a, merge own fixes: "yes"
- 5b, retry own fixes: "no, because there is no ci"
- 6, edit `.github/`: "not for this repo, no"
- 7, scan: "Sure, monthly, ask it to look for issues that disagree with current matminer and anything that breaks the notebooks."
- PRs per sweep: "3"
- Issues per scan: "3. Iterate that if there is nothig to fix, the agent shouldnt make random stuff up or make microscopic unimportant improvewments for no reason. Thre should only be concern with stuff that identified old broken notebooks compared to the current matminer. Anything else is useless or probably wrong. That is the entire point of mergatron on this repo."
- Auto-adjust: "no."
- Maintainers: "Bot should escalate in almost no circumstances. When it does, do @computron and @ardunn."
- Comment style: "ok"
- Code style: "k"
- Custom guidance: "the bots only job is to merge notebooks in when they make sense, and only stopping them if there are major errors or massively wrong science. this is not a software package. the bots only other job is to check the current notebooks against matminer. those are its two prime directives, and those alone. DO NOT BOTHER THE FUCKING MAINTAINERS WITH RANDOM STUFF OR TRIVIALITIES."
- Confirmation of the agent's rules: "Yep write it and push it."

### Changes

- Setup options: `cron` and `scan-cron` = `0 17 1 * *` (monthly, 1st, 9am Pacific), from 0b and 7.
- `mergatron.conf`: `merge = deps`, `merge = docs`, `merge = tested`, `merge = reviewed` (answers 1-3, mayhem).
- `mergatron.conf`: `autofix_prs = on`, `autofix_issues = on` (answers 4, 5).
- `mergatron.conf`: `merge_own_fixes = yes` (answer 5a).
- `mergatron.conf`: `max_changed_lines = 0`, `autofix_max_changed_lines = 1000`, `docs_paths = *.ipynb` (custom guidance; agent wording, confirmed): notebook JSON diffs are long, and notebook-only fixes need no test file.
- `mergatron_rules.md`, Maintainers: "Additional escalation: @ardunn. Tag both @computron and @ardunn on every escalation. Escalate in almost no circumstances (see "Notebook PRs")." (maintainers answer; agent wording, confirmed)
- `mergatron_rules.md`, Domain risk areas: "None. This is a repo of example notebooks, not a software package." (custom guidance; agent wording, confirmed)
- `mergatron_rules.md`, new "## Notebook PRs" section before "Commands and actions" (was "When a maintainer tags you" before mergatron renamed it) (answer 0 and custom guidance; quotes the custom guidance, rest agent wording, confirmed):
  ```markdown
  This section overrides rules 1 and 4 below, except protected files and
  security problems, which still escalate.

  - **Your two jobs, and only these:** merge notebook and example PRs that
    make sense, and check the current notebooks against matminer.
  - **Merge** a notebook or example PR that makes sense. In mayhem, it merges
    as `reviewed`.
  - **Stop a PR only for:**
    - Major errors: cells that can't run, matminer API calls that don't exist
      or have wrong arguments, broken imports.
    - Massively wrong science: train/test leakage or testing on training
      data, physically impossible values, units or signs wrong by a lot,
      conclusions the outputs don't support.
  - **Never a reason to stop a PR or to comment:** style, cell outputs or
    execution counts, missing tests, wording, small inefficiencies.
  - **Escalate only if something looks really weird in the submission,** e.g.
    it is unrelated to matminer, has suspicious code or secrets, or adds large
    unexplained data. Then tag @computron and @ardunn. Being less than 90%
    confident is not by itself a reason to escalate.
  - **Ask for clarification only for a major error.** No nitpicks.
  ```
- `mergatron_rules.md`, General conduct, first bullet: "Don't bother the maintainers with random stuff or trivialities. Your only jobs are in "Notebook PRs"." (custom guidance; agent wording, confirmed)
- `mergatron_scan_rules.md`, "What to report": replaced the bug/security/docs/tests list with (answers 7 and issues per scan; agent wording, confirmed):
  ```markdown
  Only notebooks or scripts that are broken or out of date against the
  current matminer release, and that you are 90%+ sure of: removed or renamed
  functions or classes, changed arguments or defaults, dataset names that no
  longer exist, imports that fail. Check the current matminer source and docs
  for each one. This is the whole point of this bot on this repo.

  Report nothing else. Never make things up, and never report small or
  unimportant improvements. Opening no issues is the expected result.
  ```
