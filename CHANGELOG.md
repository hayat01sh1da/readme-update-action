# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2027-01-02

### 1. Changed

- Bumped the pinned [`spreen-readme`](https://github.com/hayat01sh1da/spreen-readme) version 1.0.0 -> 2.0.0. Only its library interface has breaking changes: the commands that this action runs, and the inputs and outputs, are the same.

## [1.0.0] - 2027-01-01

The first stable release. The inputs and outputs are the same as in 0.1.0, and breaking changes come with a new major version only.

### 1. Added

- The floating tag `v1` always points at the latest 1.x release.

### 2. Changed

- Bumped the pinned [`spreen-readme`](https://github.com/hayat01sh1da/spreen-readme) version 0.1.0 -> 1.0.0.
- `README.md` links to the repository of the package and uses `@v1` in the examples.

## [0.1.0] - 2026-12-31

### 1. Added

- Initial composite action **README Update**: runs the pinned `spreen-readme` 0.1.0 from [PyPI](https://pypi.org/project/spreen-readme/) to create and refresh README files.
- `pull-request: 'true'` opens or updates a signed pull request; `check: 'true'` fails when a README is missing or out of date.
