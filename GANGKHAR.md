# Gangkhar's copy of Impeccable

This repository is Gangkhar's copy of [Impeccable](https://github.com/pbakaus/impeccable) (Apache 2.0), the design skill
every Gangkhar builder uses (sherpa-library, domain `design`; web-app law 15).

- **What is Gangkhar's here**: `hub-share.json` (shares `plugin/skills/impeccable` with Gangkhar developers through
  Gangkhar Team), this file, `UPSTREAM_RELEASE` (the Impeccable release the files are) and `.github/workflows/`.
  Everything else is Impeccable's release, unchanged. Never edit it here: a change to Impeccable is made upstream.
- **Kept current** by `.github/workflows/sync-impeccable.yml`: every day it takes Impeccable's newest skill release
  (tag `skill-v*`) whole and keeps only the files above. Impeccable's own workflows are switched off here.
- **Installing in Claude Code**: `claude plugin marketplace add gangkharai/impeccable`, then
  `claude plugin install impeccable@impeccable`.
