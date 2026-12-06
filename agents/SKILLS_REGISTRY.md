# Agent skills registry

Last reviewed: 2026-12-06

Canonical source is `agents/.agents/skills/<name>`. `Claude` means a tracked
relative link exists under `agents/.claude/skills`; `Codex-only` means no such
link is intended.

| Name | Ownership | Source | Targets | Dependencies | Update method | Current status |
| --- | --- | --- | --- | --- | --- | --- |
| `bug-triage` | Local | This repository | Codex, Claude | None | Edit locally | Tracked local source |
| `dsa-solution-review` | Local | This repository | Codex, Claude | None | Edit locally | Tracked local source |
| `repo-onboarding` | Local | This repository | Codex, Claude | None | Edit locally | Tracked local source |
| `skills-maintainer` | Local | This repository | Codex, Claude | `scripts/agent-skills` | Edit locally | Tracked local maintenance guide |
| `staged-diff-review` | Local | This repository | Codex, Claude | None | Edit locally | Distinct staged-diff review workflow |
| `code-review` | Vendored third-party | `mattpocock/skills` | Codex, Claude | None required | Reviewed package update | Lock hash validated |
| `codebase-design` | Vendored third-party | `mattpocock/skills` | Codex, Claude | None | Reviewed package update | Lock hash validated |
| `diagnosing-bugs` | Vendored third-party | `mattpocock/skills` | Codex, Claude | None | Reviewed package update | Model-invoked debugging discipline |
| `domain-modeling` | Vendored third-party | `mattpocock/skills` | Codex, Claude | None | Reviewed package update | Lock hash validated |
| `grill-with-docs` | Vendored third-party | `mattpocock/skills` | Codex, Claude | `grilling`, `domain-modeling` | Reviewed package update | Lock hash validated; `grilling` retained |
| `grilling` | Vendored third-party | `mattpocock/skills` | Codex, Claude | None | Reviewed package update | Lock hash validated; retained dependency |
| `handoff` | Vendored third-party | `mattpocock/skills` | Codex, Claude | None | Reviewed package update | Lock hash validated |
| `improve-codebase-architecture` | Vendored third-party | `mattpocock/skills` | Codex, Claude | `codebase-design`, `domain-modeling`, `grilling` | Reviewed package update | Lock hash validated |
| `prototype` | Vendored third-party | `mattpocock/skills` | Codex, Claude | None | Reviewed package update | Model-invoked throwaway exploration |
| `research` | Vendored third-party | `mattpocock/skills` | Codex, Claude | Background-agent capability | Reviewed package update | Model-invoked primary-source research |
| `setup-matt-pocock-skills` | Vendored third-party | `mattpocock/skills` | Codex, Claude | Optional broader Matt workflows | Reviewed package update | Lock hash validated |
| `tdd` | Vendored third-party | `mattpocock/skills` | Codex, Claude | `codebase-design` vocabulary where used | Reviewed package update | Lock hash validated |
| `teach` | Vendored third-party | `mattpocock/skills` | Codex, Claude | None | Reviewed package update | Lock hash validated |
| `to-spec` | Vendored third-party | `mattpocock/skills` | Codex, Claude | Setup-provided tracker/domain docs | Reviewed package update | User-invoked spec publication |
| `to-tickets` | Vendored third-party | `mattpocock/skills` | Codex, Claude | Setup-provided tracker; optional `prototype`; ordinary Codex implementation | Reviewed package update | User-invoked tracer-ticket planning; `/implement` handoff replaced locally |
| `design-taste-frontend` | Vendored third-party | `Leonxlnx/taste-skill` | Codex, Claude | Node 22+, Chromium-family browser; optional ffmpeg | Reviewed tagged release | v2.5.1, including assets, scripts and Claude Stop hook |

## Runtime-only generated entry

| Name | Ownership | Source | Targets | Dependencies | Update method | Current status |
| --- | --- | --- | --- | --- | --- | --- |
| `framer-project-*` | Generated runtime | Framer project generation | Runtime Codex and Claude | `framer` | Regenerate through an authorized Framer workflow | Preserved outside Git |

## Recovery

Exact revisions and local changes are in `skills-manifest.json`. The Taste entry pins the official release commit.
Use [the agent maintenance guide](README.md) for acquisition and deployment,
[third-party records](THIRD_PARTY.md) for licenses, and
[external owners](external-skills.json) for native plugins.
