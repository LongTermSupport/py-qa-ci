# py-qa-ci

[README.md](README.md) says what the tool runs and how it is configured;
[docs/CONFORMANCE.md](docs/CONFORMANCE.md) says what it conforms to. The defences a change must
pass are listed in [AGENTS.md](AGENTS.md).

## Rules

- This is a public repository. Never commit credentials, personal information or anything that
  identifies one installation: no host, user, container or team names and no checkout paths.
- Fail fast. An error stops the operation; bash files open with `set -euo pipefail`.
- A defect is fixed as a class: a detector proven red on it first, then every instance.
- Never suppress a finding. An exception is a signed entry in the project record.

## Checks before a commit

```bash
uv run py-qa run
```
