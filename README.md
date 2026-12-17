# Shared workflows

The GitHub Actions workflows used by every repository of the [OpenWorld Format](https://github.com/openworld-format).

## Fix Sonar findings

`.github/workflows/sonar-fix.yml` fixes what SonarQube Cloud finds on a pull request.

1. SonarQube Cloud analyses a pull request.
2. If it reports problems, Claude changes the code to fix their cause, then runs the build and the tests.
3. The workflow checks the change itself:
   - it changes only the allowed folders;
   - it silences nothing (no `NOSONAR`, no disabled rules);
   - the build and the tests pass.
4. If the change passes, the workflow pushes it to the pull request and Sonar analyses it again. If it doesn't, the workflow explains why in a comment.

The workflow stops after three attempts and leaves the pull request to a person. A person always merges.

Claude can read files, edit the allowed folders and run the tests. It never holds the GitHub or Sonar tokens, so it cannot push, merge, or dismiss a finding.

### Using it in a repository

Add `.github/workflows/sonar-fix.yml`:

```yaml
name: Fix Sonar findings

on:
  check_run:
    types: [completed]

permissions:
  contents: write
  pull-requests: write

jobs:
  fix:
    if: contains(github.event.check_run.app.slug, 'sonar')
    uses: openworld-format/.github/.github/workflows/sonar-fix.yml@main
    with:
      allowed-dirs: src # the folders Claude may edit, separated by spaces
    secrets: inherit
```

GitHub runs it only from the repository's default branch, so commit it to `main`.

| Input | Default | What it does |
| --- | --- | --- |
| `allowed-dirs` | `src` | The folders Claude may edit, separated by spaces. |
| `max-attempts` | `3` | Automatic attempts per pull request before a person takes over. |
| `budget-usd` | `2` | The most one attempt may spend on Claude. |

| Secret | |
| --- | --- |
| `ANTHROPIC_API_KEY` | Required. |
| `SONAR_TOKEN` | Only for a private SonarQube Cloud project. |

### What it does not fix

- Findings outside the allowed folders, such as in workflow files.
- Findings that Claude judges to be false alarms. It explains why in its comment, and a person decides.

## Changes

Every repository using these workflows runs the latest version from `main`. Change them through a pull request.

## License

MIT
