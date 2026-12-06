# Add a local skill

## Objective and inputs

Create a user-authored skill in the canonical tracked package.

- Name: `<SKILL_NAME>`
- Purpose: `<PURPOSE>`
- Targets: optional `<TARGET_AGENTS>`; infer Codex and Claude compatibility
  from the content when omitted, and explain the choice.

Use a valid prior YAML handoff without repeating completed audits. Infer
repository conventions before asking for information.

## Authority and safety

- Creating/editing the local skill and its repository metadata is authorized.
- Do not run an installer, apply/remove Stow links, or alter real runtime
  paths.
- Do not stage, commit, push, pull, fetch, or change branches. Use the separate
  final-review prompt if staging/commit is later authorized.
- Preserve every pre-existing/unrelated change. Do not reset, restore, clean,
  or broadly delete.
- Never use global skill installation. This local workflow does not run
  `skills@latest`; a later third-party operation must use it only in project
  scope from `dotfiles/agents`.
- Do not include secrets, credentials, project-private generated data,
  session/history contents, databases, logs, caches, or application-managed
  `.codex`/Claude state.

## Discovery and canonical model

Find the repository root with Git, read applicable `AGENTS.md`, inspect branch,
HEAD, upstream, and complete staged/unstaged/untracked status. Read
`agents/skills.conf`, registry, provenance, package README, neighbouring local
skills, and `skills-maintainer`.

Create canonical source under:

```text
agents/.agents/skills/<SKILL_NAME>
```

Static Claude compatibility links belong under `agents/.claude/skills`.
Codex reads `$HOME/.agents/skills`. Runtime parents remain real and ordinary
`stow` must expose each managed skill as a directory symlink. Keep ownership categories
separate: local, local fork, approved vendored third party, generated runtime,
and application managed. This workflow creates only a local skill; it must not
import `framer-project-*` or broad `.codex` state.

## Workflow

1. Prepare a complete package in an isolated directory. Match the directory
   name and frontmatter name, document its purpose, and check collisions.
2. Follow the **Add a complete local package** section in `agents/README.md`.
   Use `scripts/agent-skills add` with truthful origin, license and clients.
   The manager creates the source, manifest entry and intended tracked links.
3. New entries have manifest ownership `imported`. They are already included
   by the wrapper. Adding the same name to a legacy ownership array would
   duplicate it. Review the registry and add usage guidance where needed.
4. Run `scripts/agent-skills check --source-only` and `scripts/agent-skills audit`.
   Simulate deployment. Apply live links only when separately authorized.

## Validation

```sh
git status --short --untracked-files=all
git diff --check
git diff --cached --check
bash -n scripts/agent-skills
scripts/agent-skills audit
stow --target="$HOME" --simulate --verbose agents
```

Verify frontmatter/name/description, all relative references, ownership-list
uniqueness, registry entry, lock exclusion, Claude-link target or Codex-only
classification, file modes, generated/private exclusions, and no unintended
`.codex` contents.

## Report and handoff

Report the skill design, target decision, every created/modified/symlinked
path, pre-existing changes, validation, runtime unchanged state, and any
follow-up. Do not report the worktree as clean when earlier changes remain.

```yaml
operation: add-local-skill
skill:
  name:
  purpose:
  ownership: local
  targets: []
  dependencies: []
files_created: []
files_modified: []
symlinks_created: []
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
