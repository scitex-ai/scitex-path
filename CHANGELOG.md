# Changelog

All notable changes to `scitex-path` are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.9] - 2026-12-03

0.1.8 was tagged but never reached PyPI: its release run reached the publish
step, and PyPI's token exchange answered `invalid-publisher` (no trusted
publisher matched the OIDC claims from `scitex-ai/scitex-path`). 0.1.9 ships
the 0.1.8 changes plus the fix below.

### Fixed
- Release CI: test, build and publish run through the shared `scitex-ai/.github`
  sif-exec action. Job scratch goes under `RUNNER_TEMP`, and the CI SIF is
  pinned by path and SHA256.

## [0.1.8] - 2026-10-02

- Route symlink diagnostics through scitex-logging while preserving filesystem behavior.
- Repair release SIF execution with verified images and job-owned temporary paths.
- Run the full native test suite with complete declared test dependencies.


## [0.1.4]

- Initial CHANGELOG entry — see git log for prior history.
