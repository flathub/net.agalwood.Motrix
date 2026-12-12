# Agent Guide

## Project
This repository packages `net.agalwood.Motrix` for Flathub; it is not the Motrix application source. `net.agalwood.Motrix.yml` is the package manifest. This repository has no application development server or conventional test suite.

## Fast validation
Parse the manifest and resolve its local includes:

```sh
flatpak run org.flatpak.Builder --show-manifest net.agalwood.Motrix.yml
```

This is a manifest check, not a full application build. Detailed build and release validation is in the [maintenance runbook](docs/migration-v2.md).

## Upstream source lists
`generated-sources.json` and `cargo-sources.json` mirror the files from the exact upstream application commit pinned in the manifest. Copy them from that immutable commit; they are not generated downstream and are not hand-edited.

## Source-sync workflow pitfalls
- The public-repository Actions policy blocked `pull_request_target` before any job; this was not a path or script failure.
- `pull_request` uses workflow YAML from the PR merge commit.
- `contents: write` is repository-scoped, not branch-scoped. Writes act as `github-actions[bot]`, not the PR branch author.

Follow `docs/migration-v2.md` for source synchronization, maintenance, and release/build procedures.
