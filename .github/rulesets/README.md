# Branch rulesets

Each JSON file here is a GitHub branch ruleset exported from the template's
canonical configuration. Apply them to a new repo (after creating it from
the template) with:

```sh
.github/scripts/apply-rulesets.sh                 # current repo
.github/scripts/apply-rulesets.sh owner/repo      # explicit target
```

The script is idempotent — re-running it updates a ruleset in place when
one with the same `name` already exists, rather than creating a duplicate.
A ruleset named `protect-default-branch` (the shared base ruleset) counts as the same one.
Updating it in place renames it to the example's `name`.

Before it updates an existing ruleset, the script compares it with the file.
A ruleset that already matches is left alone.
One that differs gets a diff printed and is left unchanged unless you pass `--yes`,
because the update replaces the whole ruleset and would drop any rule or bypass
added in the GitHub UI but never exported here
([#228](https://github.com/Morrison-Lab/rpt/issues/228)):

```sh
.github/scripts/apply-rulesets.sh --yes owner/repo   # overwrite a differing ruleset
```

Requirements:

- `gh` CLI authenticated as a repo admin (org or user). Branch rulesets
  require admin scope to create.
- `jq` available on PATH.

## What's enforced (`main.json`)

Applies to the default branch:

- **Required PR before merging** — no direct pushes to `main`.
- **Required status checks** (strict / branch-up-to-date):
  `R-CMD-check / {ubuntu,macos,windows}-latest (release)`,
  `Spellcheck / spellcheck`, `Check-Changelog / Check Changelog Action`,
  `lint-changed-files / lint-changed-files` and `docs`.
- **No force-pushes, no branch deletion.**
- **CodeQL code scanning** blocks on errors and on high-or-higher security
  alerts, and **code quality** blocks on errors.
- **Copilot code review** runs on every push and on draft PRs.
- **Bypass** in `always` mode for organization admins and for the Maintain
  (role id 2) and Admin (role id 5) roles.

## Editing the ruleset

Edit `main.json` here, then run `apply-rulesets.sh` to push the change to
the live repo. Or edit in the GitHub UI (Settings → Rules → Rulesets) and
re-export with:

```sh
gh api repos/OWNER/REPO/rulesets/RULESET_ID \
  | jq 'del(.id, .node_id, .source, .source_type, .created_at, .updated_at, ._links, .current_user_can_bypass)' \
  > .github/rulesets/main.json
```

The fields stripped by `jq del(...)` are server-assigned and would either
be ignored or rejected by the create/update endpoints.
