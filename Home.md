# .deed-ecosystem

Coordination hub for implementations, tooling, CI integrations, examples and conformance fixtures of the **A2ML** format.

This repository is a **satellite** of [hyperpolymath/standards](https://github.com/hyperpolymath/standards). It does *not* own the specification or the governance rules — those live upstream and are pinned from here.

## What is owned here

| Path | Purpose |
|------|---------|
| `.machine_readable/descriptiles/ECOSYSTEM.a2ml` | the member-repository manifest |
| `.machine_readable/anchors/ANCHOR.a2ml` | authority anchor and upstream pins |
| `.machine_readable/descriptiles/{STATE,META,PLAYBOOK,AGENTIC,NEUROSYM}.a2ml` | hub state, ADRs, playbook, agentic and neuro-symbolic notes |
| `conformance/manifest.a2ml` | index of the local positive and negative fixtures |
| `scripts/check-membership.sh` | checks manifest entries, submodule declarations and gitlinks stay aligned |
| `.github/workflows/anchor-drift.yml` | anchor drift checks in CI |
| `0-AI-MANIFEST.a2ml` | root entry point indexing the machine-readable surface |

## What is *not* owned here

The specification itself. It belongs to `hyperpolymath/standards`. This hub points at the spec there; until the first standards tag is cut, that pin is intentionally `TODO-tag`.

## The format is being renamed

A2ML is being renamed to **DEED**, with file extension `.deed`. The rename was ruled final on 2026-09-03. A formal DEED grammar is under review as [standards#752](https://github.com/hyperpolymath/standards/pull/752) and has **not yet merged**.

Nothing in this repository has been converted yet: every file here is still `.a2ml`, and the repository itself is still named `a2ml-ecosystem`. Renaming the repository to `deed-ecosystem` is planned but has not happened. Treat `.a2ml` paths in this wiki as current and correct.

## Membership layout

Member repositories are pinned as submodules under `members/<group>/<name>`, tracking their `main` branches. The groups are:

- `implementations`
- `tooling`
- `ci`
- `examples`

## ⚠️ Before you clone

This repository has **three gitlink entries (mode 160000) with no corresponding `.gitmodules` records**. A fresh clone therefore produces three *empty* directories where content is expected, and `git status` reports nothing wrong.

The affected content — including a tree-sitter grammar — currently exists only on the maintainer's local disk. If you clone and find empty directories under the member paths, that is this known issue, not a mistake on your part. Repair requires maintainer action and cannot be done by pull request.

## Getting started

See `SETUP.md`, the tiered quickstarts (`QUICKSTART-USER.adoc`, `QUICKSTART-DEV.adoc`, `QUICKSTART-MAINTAINER.adoc`), `ROADMAP.adoc` and `CLOSE-OUT.md` in the repository root.

## Related projects

- [standards](https://github.com/hyperpolymath/standards) — owns the specification and governance
- [a2ml](https://github.com/hyperpolymath/a2ml) — the typed core and specification text
- [scaffoldia](https://github.com/hyperpolymath/scaffoldia) — repository scaffolding
- [rsr-template-repo](https://github.com/hyperpolymath/rsr-template-repo) — Rhodium Standard Repository template

## Contributing and licence

See [CONTRIBUTING.adoc](https://github.com/hyperpolymath/a2ml-ecosystem/blob/main/CONTRIBUTING.adoc), [CODE_OF_CONDUCT.adoc](https://github.com/hyperpolymath/a2ml-ecosystem/blob/main/CODE_OF_CONDUCT.adoc), [GOVERNANCE.adoc](https://github.com/hyperpolymath/a2ml-ecosystem/blob/main/GOVERNANCE.adoc) and [SECURITY.adoc](https://github.com/hyperpolymath/a2ml-ecosystem/blob/main/SECURITY.adoc).

Code is MPL-2.0; documentation is CC-BY-SA-4.0.
