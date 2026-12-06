# Skills operating guide

Start with the [workflow index](prompts/README.md) to select a skill or prompt.
The [registry](SKILLS_REGISTRY.md) and [third-party records](THIRD_PARTY.md)
document ownership, source, hashes and licenses.

Invoke **user** entries explicitly. For **model** entries, the tool can also
select a relevant skill. Claude Code controls this with
`disable-model-invocation` in `SKILL.md`; Codex uses
`policy.allow_implicit_invocation` in `agents/openai.yaml`.
[Codex skills](https://developers.openai.com/codex/skills) · [Claude Code skills](https://code.claude.com/docs/en/skills)

The inventory below covers 21 tracked skills. “Light” setup
means no durable project setup, “moderate” means project files or a toolchain
may be needed, and “heavy” means account, network, external publication, or
multi-artifact setup may be involved. Requirement states are `SATISFIED`,
`OPTIONAL`, `PROJECT-SPECIFIC`, `ACCOUNT-SPECIFIC`,
`AGENT-CAPABILITY-SPECIFIC`, `MISSING`, or `UNKNOWN`. All 21 managed skills target Codex and Claude Code. Check the selector for the active workspace or client.

## Inventory and selection

| Skill | Type / invocation | Invoke when | Avoid when | Requirements and current state | Outputs, writes, risk | Update source |
| --- | --- | --- | --- | --- | --- | --- |
| `bug-triage` | Local; model; frequent; light | A normal reproducible bug needs diagnosis and a focused fix | The failure is hard, flaky, or performance-related | Project test/run command: PROJECT-SPECIFIC | May edit code/tests; medium | Local edit |
| `code-review` | Matt; model; occasional; heavy | Review a branch since an explicit fixed point against both standards and a spec | Only staged changes need review, or no fixed point exists | Git: SATISFIED; parallel sub-agents: SATISFIED in Codex, host-dependent elsewhere; tracker doc/spec: PROJECT-SPECIFIC | Report only by default; low | Matt installer allowlist |
| `codebase-design` | Matt; model; occasional; moderate | Design a deep module, interface, seam, or testable architecture | A tiny local edit has no design choice | Optional parallel agents for “design it twice”; project code: PROJECT-SPECIFIC | Advice/design; may guide code; medium | Matt installer allowlist |
| `design-taste-frontend` | Taste; website design | Build or redesign a company site, product site or portfolio | Backend-only changes | Node 22+, Chrome/Edge/Chromium; optional ffmpeg | Writes site assets and runs browser checks; Claude Stop hook invokes the finish gate | Official Taste release |
| `diagnosing-bugs` | Matt; model; frequent for hard bugs; heavy | A bug is difficult, flaky, slow, or lacks a tight feedback loop | A simple known fix needs only focused triage | Test/CLI/browser harness: PROJECT-SPECIFIC; Playwright/browser: OPTIONAL; `GLOSSARY.md`/ADRs: OPTIONAL | May create harnesses and edit code/tests; medium | Matt installer allowlist |
| `domain-modeling` | Matt; model; occasional; moderate | Resolve domain language or record a durable architectural decision | The task has no domain ambiguity or durable decision | Writable repo: PROJECT-SPECIFIC; `GLOSSARY.md` and `docs/adr/` are created lazily | Writes glossary/ADRs; medium | Matt installer allowlist |
| `dsa-solution-review` | Local; model; frequent for practice; light | Review correctness, complexity, edge cases, and alternatives for a DSA solution | The request is ordinary application code review | Problem statement and solution: PROJECT-SPECIFIC | Review/explanation; no commit; low | Local edit |
| `grill-with-docs` | Matt; user; occasional; heavy | Interactively clarify a design while capturing glossary/ADRs | A short question has no ambiguity to resolve | `grilling` and `domain-modeling`: SATISFIED; writable project docs: PROJECT-SPECIFIC | May write `GLOSSARY.md`/ADRs; medium | Matt installer allowlist |
| `grilling` | Matt; model; occasional; moderate | Requirements need a rigorous question-by-question interview | The conversation already contains enough detail | User availability: PROJECT-SPECIFIC | Conversation output; low | Matt installer allowlist |
| `handoff` | Matt; user; occasional; light | Prepare a compact continuation handoff for a fresh task/agent | Work is complete or the same context is healthy | None | Handoff text/file if requested; no implicit commit; low | Matt installer allowlist |
| `improve-codebase-architecture` | Matt; user; rare; heavy | Produce an evidence-backed architecture improvement report | A small refactor or isolated design question | `codebase-design`, `domain-modeling`, `grilling`: SATISFIED; browser for HTML preview: OPTIONAL | May produce HTML/report and proposals; medium | Matt installer allowlist |
| `prototype` | Matt; model; occasional; moderate | A cheap throwaway experiment will answer a technical uncertainty | The implementation path is already known | Project toolchain: PROJECT-SPECIFIC | Temporary prototype files; must not silently become production; medium | Matt installer allowlist |
| `repo-onboarding` | Local; model; frequent in unfamiliar repos; light | Quickly map structure, commands, conventions, risks, and entry points | The repository is already understood | Git/read access: SATISFIED; repo docs: PROJECT-SPECIFIC | Read-only report; low | Local edit |
| `research` | Matt; model; occasional; heavy | Primary-source technical research or a question needing parallel investigation | Stable facts already available locally | Network: REQUIRED AT USE; background agents: SATISFIED in Codex, host-dependent elsewhere | Research report/citations; low | Matt installer allowlist |
| `setup-matt-pocock-skills` | Matt; user; setup-only; moderate | Enable tracker/spec/ticket/domain conventions in an application repo | Dotfiles installation alone, or a repo not using these flows | Writable application repo; `gh` SATISFIED, `glab` MISSING/OPTIONAL, local tracker available | Creates `docs/agents/*`; may update `AGENTS.md`/`CLAUDE.md`; medium | Matt installer allowlist |
| `skills-maintainer` | Local; model; maintenance-only; heavy | Audit or maintain this repository’s tracked skills and links | Ordinary application development | `scripts/agent-skills`, Git, Stow: SATISFIED; installer/network only for separately authorized updates | May edit tracked skill metadata/docs; no implicit install/commit; high | Local edit |
| `staged-diff-review` | Local; model; frequent before commit; light | Review exactly `git diff --cached` in either Codex or Claude | Branch/spec review needs `code-review` | Git and staged diff: SATISFIED | Read-only findings; low | Local edit |
| `tdd` | Matt; model; frequent for behavior changes; moderate | Build in red-green tracer-bullet slices at agreed seams | Spikes, docs-only work, or trivial changes | Project test command: PROJECT-SPECIFIC; optional `GLOSSARY.md`/ADRs | Writes tests/code; no implicit commit; medium | Matt installer allowlist |
| `teach` | Matt; user; occasional; heavy | Build a structured learning mission for Java/Spring, system design, Flutter, or another subject | A single factual answer is enough | Writable learning directory and optional network/community research: PROJECT-SPECIFIC | Creates mission, lessons, glossary, notes; medium | Matt installer allowlist |
| `to-spec` | Matt; user; occasional; heavy | Synthesize an already-discussed feature into a tracker-ready spec | More interviewing is still needed or the task is small | `docs/agents/issue-tracker.md`, labels/domain docs: PROJECT-SPECIFIC; tracker credentials/network for remote publish | Publishes issue/spec; external write; high | Matt installer allowlist |
| `to-tickets` | Matt; user; occasional; heavy | Split an approved plan/spec into dependency-aware vertical slices | A normal Codex plan is enough | Tracker setup: PROJECT-SPECIFIC; `gh` SATISFIED, `glab` optional/missing, local `tickets.md` supported | Writes tickets or creates issues; external write; high | Matt installer plus documented local adaptation |

No skill grants install, commit, push, publish, issue-creation, or remote-write
authority by itself. Those remain separate user permissions.

The type/invocation column also records setup burden. Skills marked medium or
high may create or edit the artifacts named in their row, but none may commit
without separate authority. User-invoked skills are `grill-with-docs`,
`handoff`, `improve-codebase-architecture`, `setup-matt-pocock-skills`,
`teach`, `to-spec`, `to-tickets`;
`skills-maintainer` is maintenance-oriented and the remaining skills are
model-invoked.

## Important overlaps

- `bug-triage` is the short reproduce–fix–verify path;
  `diagnosing-bugs` builds a feedback harness for hard, flaky, slow, or poorly
  isolated failures.
- `staged-diff-review` is the shared staged-only review and change-summary workflow.
- `grilling` is conversation-only pressure-testing; `grill-with-docs` also
  maintains glossary and ADR artifacts.
- `prototype` is disposable uncertainty reduction; normal implementation is
  for a known production path and needs production-quality verification.
- `to-spec` creates a durable tracker-ready specification; a small task
  description should stay in the task. `to-tickets` publishes dependency-aware
  slices; a normal plan is enough without tracker artifacts or coordination.
- `skills-maintainer` owns this repository's inventory, links, locks, and
  lifecycle.
- `code-review` compares a branch with a fixed point, standards, and a spec;
  the local staged reviewer inspects only the Git index.

## Practical examples

- Node.js/TypeScript: `repo-onboarding`, then `tdd` for an API behavior change;
  use `prototype` first only if the state model is uncertain.
- Flutter: `diagnosing-bugs` for a flaky widget/navigation failure and
  `codebase-design` for a testable seam.
- Java/Spring Boot: `domain-modeling` for Order/Invoice vocabulary and `tdd`
  for a vertical controller-to-repository slice.
- DSA: `dsa-solution-review` for Java correctness, dry run, edge cases, and
  brute/better/optimal comparison.
- System design: `grill-with-docs` for decisions that should update context or
  ADRs; use plain `grilling` when no files should change.
- Personal websites: use `design-taste-frontend` for a portfolio or landing page.
- Dotfiles: `skills-maintainer` for this package and `staged-diff-review`
  before an authorized commit.

## Project setup boundary

Run `setup-matt-pocock-skills` separately inside each application repository
only when its spec/ticket workflow is wanted. It may create
`docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`, and
`docs/agents/domain.md`, and add pointers to existing agent instructions.
`GLOSSARY.md` and `docs/adr/` are optional and created lazily by domain work.
