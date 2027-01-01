# README Update

[![CI - Action](https://github.com/hayat01sh1da/readme-update-action/workflows/CI%20-%20Action/badge.svg)](https://github.com/hayat01sh1da/readme-update-action/actions/workflows/ci--action.yml)
[![Daily README Update](https://github.com/hayat01sh1da/readme-update-action/workflows/Daily%20README%20Update/badge.svg)](https://github.com/hayat01sh1da/readme-update-action/actions?query=workflow%3A%22Daily%20README%20Update%22)
[![Release - Action](https://github.com/hayat01sh1da/readme-update-action/workflows/Release%20-%20Action/badge.svg)](https://github.com/hayat01sh1da/readme-update-action/actions?query=workflow%3A%22Release%20-%20Action%22)

Create the READMEs a repository is missing, and keep the facts in the existing ones current.  
Everything is read from the repository itself; what it does not say becomes a visible `TODO`, and what people wrote stays.  
This action is a thin adapter over `spreen-readme`, published [on PyPI](https://pypi.org/project/spreen-readme/), [on RubyGems](https://rubygems.org/gems/spreen-readme) and [on npm](https://www.npmjs.com/package/spreen-readme).  
Its source code is in the repository [hayat01sh1da/spreen-readme](https://github.com/hayat01sh1da/spreen-readme).

## 1. Usage

```yaml
name: Daily README Update

on:
  schedule:
    - cron: "0 15 * * *" # 0:00 JST every day
  workflow_dispatch:

permissions:
  contents: write # required to push the branch
  pull-requests: write # required to open the pull request

jobs:
  update:
    timeout-minutes: 5
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: hayat01sh1da/readme-update-action@v1
        with:
          pull-request: 'true'
```

To make sure that a pull request keeps the READMEs current, run it with `check: 'true'` on `pull_request` instead; `contents: read` is then enough.

The [spreen-readme README](https://github.com/hayat01sh1da/spreen-readme#4-what-it-writes) describes what is created and updated, and how to write a template.

## 2. Inputs

|Input |Default |Description |
|:-|:-|:-|
|`template` |built-in format |Path of a template for the README at the root. |
|`directory-template` |built-in format |Path of a template for the READMEs of the language directories. |
|`root-only` |`false` |Leave the READMEs of the language directories alone. |
|`check` |`false` |Change nothing; fail when a README is missing or out of date. |
|`pull-request` |`false` |Open or update a pull request. Otherwise the changes stay in the working tree for your own steps. |
|`token` |`github.token` |Token used to open the pull request. See § 4. |
|`branch` |`docs/update-readme` |Branch to push. |
|`title-prefix` |(none) |Text put before the title and the commit message, such as `"[Daily] "`. |
|`reviewers` |(none) |Comma-separated usernames to request a review from. |
|`assignees` |(none) |Comma-separated usernames to assign. |

## 3. Outputs

|Output |Description |
|:-|:-|
|`changed` |`'true'` when a README was missing or out of date. |
|`placeholders` |Number of `TODO` placeholders left to fill in. |
|`pull-request-number` / `pull-request-url` |The pull request, empty when none was opened or updated. |

## 4. Token & Permissions

- The built-in `GITHUB_TOKEN` is enough when the job grants `contents: write` and `pull-requests: write`, and **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests** is switched on.
- Pull requests opened with `GITHUB_TOKEN` hold their CI runs until someone with write access approves them. A GitHub App token or a personal access token in `token` avoids that; keep it in a secret.
- The runner needs `pipx`, which GitHub's own runners include.

## 5. Versioning

- `@v1` receives fixes and new features automatically; breaking changes come with a new major version. For a fixed version, pin the exact tag (`@v1.0.0`) or a commit SHA.
- Each action release pins an exact `spreen-readme` version, so existing tags keep their behaviour.

## 6. Development

The command itself lives in [hayat01sh1da/spreen-readme](https://github.com/hayat01sh1da/spreen-readme) — file behaviour issues there, and action-specific issues here.  
Pushing a tag `vX.Y.Z` runs `Release - Action`, which publishes the GitHub Release from `CHANGELOG.md` and moves the floating major tag.

## 7. License

[MIT](./LICENSE.txt)
