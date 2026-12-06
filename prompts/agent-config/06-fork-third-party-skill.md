# Fork a third-party skill

## Objective and inputs

Make an intentional, reviewed local fork authoritative in this repository.

- Skill: `<SKILL_NAME>`
- Upstream: `<UPSTREAM_SOURCE>`
- Reason: `<REASON_FOR_FORK>`

Do not classify unexplained drift as a fork. Establish provenance and the
deliberate local delta first.

## Authority and safety

- Repository edits needed to create/reclassify the fork and its documentation
  are authorized. No installer or real runtime/Stow change is authorized.
- Do not stage, commit, push, pull, fetch, or change branches.
- Preserve existing/unrelated changes and evidence. Do not reset, restore,
  clean, or broadly delete.
- Never use global skill installation or overwrite a local/fork name through
  an installer. This workflow does not run `skills@latest`; a separately
  authorized third-party operation must run it only from `dotfiles/agents`.
- Do not inspect/copy secrets, private generated data, or broad
  application-managed `.codex`/Claude contents.
- If a valid handoff exists, continue from it and reconfirm only mutable
  safety-critical state.

## Discovery and canonical model

Find the Git root, read applicable `AGENTS.md`, inspect branch, HEAD, upstream,
and staged/unstaged/untracked status. Read the skill, `agents/skills.conf`,
`skills-lock.json`, registry, provenance, licences, package README, and
`skills-maintainer`.

Canonical tracked content belongs under `agents/.agents/skills`; static
Claude links belong under `agents/.claude/skills`. Keep runtime parents real;
ordinary `stow` must create directory-level managed skill links. Distinguish local, intentional local fork,
approved vendored third party, generated runtime, and application-managed
content. Generated `framer-project-*` and broad `.codex` state cannot become
fork source.

## Workflow

1. Identify the upstream package, exact revision, license and reason for the
   fork. Review the proposed differences in an isolated copy.
2. Follow `agents/README.md` for acquiring a new package or updating an
   existing one. Record the fork's actual origin, upstream revision and local
   adaptations. Preserve the license and list future manual update steps.
3. Reconcile manifest ownership (`fork`), the fork allowlist, lock entry if
   previously vendored, and any former imported or upstream selection.
   Keep the name in one ownership class. Review the manifest digest and use
   `record-patch` only for an explained, reviewed local change.
4. Confirm the registry, third-party record and intended Claude link agree.
   Run the source check, audit and Stow simulation before any live deployment.

## Validation

```sh
git status --short --untracked-files=all
git diff --check
git diff --cached --check
bash -n scripts/agent-skills
scripts/agent-skills audit
stow --target="$HOME" --simulate --verbose agents
```

Verify frontmatter, references, licence/provenance, exact documented delta,
fork/allowlist disjointness, lock reconciliation, dependencies, modes, Claude
targeting, generated exclusions, and absence of broad `.codex` content.

## Report and handoff

```yaml
operation: fork-third-party-skill
skill:
  name:
  ownership: local-fork
  upstream:
  upstream_revision:
  reason:
  local_delta: []
  targets: []
license:
allowlist_changes: []
lock_changes: []
files_created: []
files_modified: []
files_deleted: []
symlinks_changed: []
pre_existing_changes: []
validation:
  passed: []
  failed: []
installer_ran: false
runtime_changed: false
staged: false
committed: false
pushed: false
unresolved_blockers: []
```
