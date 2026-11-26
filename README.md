# Rules repository

The rules `auditor` applies. Each directory under `rules/` is one rule: a
`rule.toml`, a `rule.md` and, for a check, a `check.py` with its `tests/`.
`selection.txt` records which catalogue rules this repository started from.

## Use it

Point a project at this repository in its `.envrc`:

```shell
export AUDITOR_RULES_PATH=<path to this directory>
```

## Add or change a rule

Add a directory under `rules/` holding `rule.toml`, `rule.md` and, for a check,
`check.py`. Then run:

```shell
auditor rules check
auditor rules test
```

`auditor rules pending` exits 1 while `TODO.md` holds an open item.
