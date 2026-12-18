# zantarix/claude-code

Claude Code plugins for Zantarix projects.

## Usage

### Installing the plugins

Register this marketplace and enable the plugins you need in your project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "zantarix": {
      "source": { "source": "github", "repo": "zantarix/claude-code" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "zantarix@zantarix": true,
    "github@zantarix": true,
    "gitlab@zantarix": true
  }
}
```

Enable only the plugins relevant to the project — e.g. a Rust service adds `"rust@zantarix": true`; a ReScript app adds `"rescript@zantarix": true`. Enable the `github` or `gitlab` plugin for the project's forge and for its tracker. A project with a GitHub forge and a GitLab tracker needs both. Both plugins depend on `zantarix`, so they install it. Plugin keys are `<plugin>@zantarix` (the `@zantarix` suffix is the marketplace name).

### Rules

Each plugin ships its rules in `plugins/<plugin>/rules/` and the `rules` plugin, installed automatically as their dependency, loads them through a hooks module, so enabling the plugin is enough: unscoped rules join your instructions next to `CLAUDE.md`, and rules with `paths:` frontmatter attach when Claude reads (or you `@`-mention) a matching file. Run `/zantarix-rules` to see what each plugin loaded.

Rules loaded this way are **organisation rules** and should be treated as immutable; project-specific overrides go in plain `.md` files directly under `.claude/rules/`.

This relies on Claude Code's early-access function hooks ("mods"), because plugins have no native rules component yet (tracked upstream: [anthropics/claude-code#14200](https://github.com/anthropics/claude-code/issues/14200)). Needs Claude Code 2.1.304 or later. On Team/Enterprise plans or with managed settings, Claude Code does not offer user-installed plugins the instructions hook, so unscoped rules arrive with the first prompt after a turn has shown that, and on tool results; path-scoped rules are unaffected. If `/zantarix-rules` reports nothing loaded, hooks modules may be switched off for your installation. Don't disable the `rules` plugin: Claude Code then disables every plugin that depends on it, not only their rules.

#### Migrating from the submodule and symlinks

1. Update the plugins first (`/plugin` → update, or `claude plugin update <plugin>@zantarix`), then run `/reload-plugins` so the new `rules` dependency is installed, and check `/zantarix-rules` lists the rules.
2. Delete the `.claude/rules/<plugin>` symlinks and the `.claude/shared` submodule. Until you do, each plugin warns at session start that its rules are duplicated.

### Model recommendations

- **Session model:** use `opusplan` — Opus does the planning, Sonnet executes. For work that runs deep in a 1M-token window, the `opus[1m]` / `sonnet[1m]` overrides keep the same tiers while accommodating the larger context. The plugin content is authored against a **Sonnet-at-high-context-fill** floor, so it stays reliable on the executing tier.
- **Subagents:** each agent declares its own `model:` (and, where supported, `effort:`) — you don't need to tune these per-session; the tier is baked into the agent for the judgment it requires.

## Plugins

### `zantarix`

General-purpose skills, agents, and rules for all Zantarix projects.

| Type | Name | Description |
| ------ | ------ | ------------- |
| Skill | `accept-adr` | Human-invoked ratification gate: mark a Proposed ADR Accepted, recording who ratified it (`verified`) and any constraint-ledger entry |
| Skill | `adopt-architecture` | One-time, human-invoked adoption of the architecture-documentation regime — converts an ADR corpus into a `docs/architecture` bundle with a constraint ledger; must be run by the `architecture-curator` agent |
| Skill | `architecture-vocabulary` | The ubiquitous language of the architecture-documentation regime (decision, constraint, current truth, conformance gap, living-tier terms); preloaded into the curator and reviewer, never invoked |
| Skill | `capture-eval-case` | Human-invoked: capture the current session (transcript, repo state, edits, environment, instructions) as a raw private bundle for building an eval case, cut at the point of invocation; read-only on every repo |
| Skill | `commit` | Verify and commit staged/unstaged changes with a well-crafted Conventional Commit message |
| Skill | `create-work-item` | Check a request against the code, explore it with the user via `deep-dive`, then create the work item through `write-work-item` |
| Skill | `deep-dive` | Interview the user one question at a time to reach a shared understanding of an ambiguous topic, decision, or finding; used by `plan-adr` and `review` |
| Skill | `domain-modelling` | Build and sharpen a project's domain model — pin down terminology and ubiquitous language as the design evolves |
| Skill | `get-work-item-context` | Read-only: fetch a work item from any tracker with its comments, fields, and linked items, and report the context to the caller; used by `implement-work-item` and `rescope-work-item` |
| Skill | `implement-work-item` | Take a work item reference to completion — fetch the work item, clarify intent, then plan or implement; plan names the work item so PR/MR creation can add the tracker's closing text |
| Skill | `implement-ticket` | Deprecated alias for `implement-work-item`; hidden from the model and kept so existing `/zantarix:implement-ticket` calls work |
| Skill | `init` | Audit the repository, record its forge and tracker in `.claude/rules/project-hosting.md`, and write or update `CLAUDE.md` so future runs start with project context |
| Skill | `materiality-gate` | Shared materiality test for architecture-regime bundles — decides whether a change newly constrains the project (ADR) or proceeds as specification work; preloaded into the curator and reviewer |
| Skill | `memory-reconciliation` | Triage accumulated project memories into discard / keep / promote-to-project-rule / promote-to-org-rule |
| Skill | `okf-curate` | Author or revise one OKF concept, keeping its `index.md` and the bundle `log.md` in sync in one operation |
| Skill | `okf-guide` | Canonical OKF format reference and Zantarix house style; loaded by the other `okf-*` skills and preloaded into OKF-aware agents |
| Skill | `okf-index` | Rebuild a directory's `index.md` from its concepts' frontmatter — the bulk-reindex counterpart to `okf-curate` |
| Skill | `okf-init` | Scaffold a new OKF bundle — root `index.md` with the `okf_version` marker plus a directory skeleton |
| Skill | `okf-migrate-adr` | One-time, human-invoked migration of an existing ADR library into an OKF bundle; must be run by the `architecture-curator` agent |
| Skill | `okf-validate` | Read-only OKF conformance check — reports frontmatter/`type`, reserved-file, and broken-link issues; makes no changes |
| Skill | `plan-adr` | Enter planning mode to scope a decision with the user (routing spec-work via the materiality gate), then delegate to `architecture-curator` to write the ADR |
| Skill | `rescope-work-item` | Gather an existing work item's context and the relevant code, explore it with the user via `deep-dive`, then rewrite it through `write-work-item` |
| Skill | `review` | Run all `*-reviewer` agents over the current changes — each proposes a partition suited to its own remit, then reviews its slices in parallel via a dynamic workflow — then fix critical/major findings in a single pass; stores all output under `.reviews/` |
| Skill | `upstream` | Commit changes, push the branch, and open a change request in one flow, through the forge's `change-requests` skill |
| Skill | `write-work-item` | Hidden: shared back half of `create-work-item` and `rescope-work-item` — owns the work item template, drafts, gets approval, and writes to the tracker |
| Workflow | `review-fanout` | Reviewer fan-out driven by the `review` skill: each reviewer partitions the diff, reviews its slices, and the findings are collated into one report; not run directly |
| Agent | `architecture-curator` | Sole writer of `docs/adr/` and `docs/architecture/` — ADRs plus, under the architecture-documentation regime, overviews, specifications, and the constraint ledger |
| Agent | `architecture-reviewer` | Forward-facing review of architectural trajectory and the architecture-regime materiality gate; reads all project specifics from the bundle |
| Agent | `documentation-reviewer` | Review code changes and identify project documentation that needs updating |
| Rule | `adr` | Instructs Claude to delegate architecture-library changes to the `architecture-curator` agent; ADR statuses and human-gated acceptance |
| Rule | `adr-errata` | Errata ownership, and how reviewers flag drifted ADRs without suggesting errata |
| Rule | `adr-exemptions` | When to skip an ADR, and why ADR-only commits need no changeset |
| Rule | `architecture-review` | Mandates a pre-acceptance `architecture-reviewer` review of every ADR (arms the curator's rule-mandated review step) |
| Rule | `agent-role` | Defines Claude's role as an adversarial pair-programming partner |
| Rule | `changesets` | Changeset policy: always add a changeset for any releasable change |
| Rule | `child-work-items` | Record a work item's pre-work as child work items, not prose, through the tracker's `work-items` skill |
| Rule | `git-workflow` | Prefer cherry-pick over merge commit when integrating a finished branch into `main` |
| Rule | `hosting` | Find the tracker and the forge (reference form, project statement such as `.claude/rules/project-hosting.md`, remote or single plugin, ask); send work item operations to the tracker's `work-items` skill and change request operations to the forge's `change-requests` skill |
| Rule | `investigation` | Never claim "known issue" without evidence — bisect first to rule out self-introduced regressions |
| Rule | `memory-feedback` | Write feedback memories as generalized rules, not session-specific notes; reframe narrow entries rather than discarding them |
| Rule | `nix` | Nix flakes and direnv guidance for development environments, including dev shell lifecycle |
| Rule | `non-functional` | Non-functional requirements |
| Rule | `plans` | Implementation plan conventions (verification, review, commit behaviour, surfacing real alternatives, and scope discipline) |
| Rule | `preserve-multiphase-contracts` | Preserve observable multi-phase contracts rather than collapsing them into single atomic calls |
| Rule | `refine-proposed-adr` | Fold a refinement of a Proposed ADR into that ADR via `architecture-curator`; don't spawn a new ADR (it's not errata) |
| Rule | `rules` | Project vs. organisation rule ownership, the 50-line cap, and `paths:` scoping conventions |
| Rule | `ste` | Simplified Technical English writing conventions (word choice, verb forms, voice, sentence and paragraph limits) |
| Rule | `testing` | Test conventions |
| Rule | `work-item-auto-close` | Get closing text and the mention rule for commits and PRs/MRs from the tracker's `auto-close` operation; never write `Closes #N` from habit |
| Rule | `work-item-links` | Record relationships between work items as native links, not prose, through the tracker's `work-items` skill |
| Rule | `work-item-stages` | Keep a work item's stage matched to the work, in tracker-neutral stage names; never move backwards; `wont-do` only on user direction |
| Rule | `tmp` | Prefer `.tmp/` inside the repo over `/tmp` for scratch artefacts |
| Rule | `workflow` | Coding discipline |
| Hook | `register` | Hands the plugin's `rules/` to the `rules` plugin at session start |

### `github`

Skills, agents, and rules for GitHub projects.

| Type | Name | Description |
| ------ | ------ | ------------- |
| Skill | `create-pull-request` | Create a GitHub PR for the current branch; adds the tracker's closing text when the work implements a work item; posts the review as one inline review through `change-requests` if the session folder is known |
| Skill | `change-requests` | Hidden reference skill: GitHub forge mechanics for pull requests (open, review-comments, post-review); replaces `pr-review-comments` |
| Skill | `work-items` | Hidden reference skill: GitHub tracker mechanics for issues (fetch, create, update, types, links, comments, status, auto-close) |
| Rule | `github-actions` | Requires pinning GitHub Actions to commit SHAs |
| Rule | `pr` | Always invoke the `github:create-pull-request` skill rather than calling `gh pr create` directly |
| Hook | `register` | Hands the plugin's `rules/` to the `rules` plugin at session start |

### `gitlab`

Skills, agents, and rules for GitLab projects. Uses the [GitLab MCP server](https://gitlab-mcp.sw.foundation/guide/quick-start) — a local MCP that exposes browse/manage tool pairs (`mcp__gitlab__browse_*` / `mcp__gitlab__manage_*`) for work items, merge requests, pipelines, and more.

| Type | Name | Description |
| ------ | ------ | ------------- |
| Skill | `create-merge-request` | Create a GitLab MR for the current branch; adds the tracker's closing text when the work implements a work item; posts the review as a batched draft-note review through `change-requests` if the session folder is known |
| Skill | `change-requests` | Hidden reference skill: GitLab forge mechanics for merge requests (open, review-comments, post-review), one file per operation; replaces `post-mr-review` and `mr-review-comments` |
| Skill | `work-items` | Hidden reference skill: GitLab tracker mechanics for work items (fetch, create, update, types, links, comments, status, auto-close), one file per operation; replaces `create-child-task`, `custom-work-item-types`, `link-work-items`, and `set-work-item-status` |
| Rule | `gitlab-ci` | Requires pinning GitLab CI includes/components and Docker images to immutable SHAs |
| Rule | `glab-api-gotchas` | `glab api` needs `--field`, not `-f`, for an `@file` body |
| Rule | `mr` | Always invoke the `gitlab:create-merge-request` skill rather than reaching for MCP or `glab` directly |
| Rule | `prefer-gitlab-mcp` | Use `mcp__gitlab__*` tools for all GitLab operations; send work item operations to `gitlab:work-items`; never raw `curl` |
| Rule | `ref-notation` | Honour GitLab reference sigils: `#N` = issue, `!N` = MR, `&N` = epic |
| Hook | `register` | Hands the plugin's `rules/` to the `rules` plugin at session start |

### `rescript`

Skills, agents, and rules for ReScript frontend projects.

| Type | Name | Description |
| ------ | ------ | ------------- |
| Skill | `verify-code` | Format (`pnpm format`), build (`pnpm build`), and test (`pnpm test`) |
| Agent | `code-reviewer` | Thorough frontend code review covering ReScript, React, TailwindCSS, rescript-relay, and FFI bindings |
| Rule | `rescript` | ReScript language and project conventions |
| Rule | `ffi-bindings` | FFI binding organisation, interface file requirements, and colocating reusable domain helpers |
| Rule | `named-type-aliases` | Prefer named `type t` aliases over inlined primitives for domain-semantic collections |
| Rule | `react-optional-props` | Required annotation asymmetry for optional props with no default: `T=?` in `.resi`, `option<T>=?` in `.res` |
| Hook | `register` | Hands the plugin's `rules/` to the `rules` plugin at session start |

### `rust`

Skills, agents, and rules for Rust projects.

| Type | Name | Description |
| ------ | ------ | ------------- |
| Skill | `analyse-mutations` | Analyse `cargo mutants` output and orchestrate parallel subagent fixes for under-tested code paths |
| Skill | `verify-code` | Lint (`cargo clippy`), test with coverage (`cargo make coverage`), and format (`cargo fmt`) |
| Agent | `code-reviewer` | Thorough code review covering correctness, safety, style, coverage, and architecture |
| Rule | `clippy` | Valid reasons to suppress Clippy lints and how to read clippy output |
| Rule | `mutants` | No mutation-test exclusions — prefer adding tests or simplifying code over suppressing results |
| Rule | `coverage` | Coverage tooling (`cargo llvm-cov`), cfg registration, and `coverage(off)` attribute usage |
| Rule | `coverage-cache` | Unexplainable coverage fluctuations: run `cargo clean` and re-run before investigating |
| Rule | `dependencies` | Dependency management: ask before adding, run `cargo deny check`, and `cargo clean` on proc-macro cache errors |
| Rule | `docs` | Use `docs.rs/<crate>/latest/` URLs rather than version-pinned links |
| Rule | `error-handling` | Prefer `anyhow::Result<Outcome>` over enums with a `Failure` variant |
| Rule | `modules` | Module organisation conventions |
| Rule | `non-functional` | Non-functional requirements (performance, reliability, etc.) |
| Rule | `style` | Code style conventions |
| Rule | `test-modules` | Tests must live in dedicated `tests` submodule files — inline `#[cfg(test)] mod tests { ... }` blocks in production source files are forbidden |
| Rule | `workflow` | Prefer `cargo make` tasks over README runbooks for repeatable maintenance steps |
| Hook | `register` | Hands the plugin's `rules/` to the `rules` plugin at session start |

### `rules`

Loads the rules the other plugins ship. It is a dependency of every plugin above, so it is installed and enabled with them and you never enable it yourself.

| Type | Name | Description |
| ------ | ------ | ------------- |
| Hook | `register` | Loads each plugin's `rules/` that was handed over through `$.rules.add`: always-on rules as instruction files, `paths:` rules on matching reads, with a prompt/tool-result fallback where instruction files are out of reach |
| Command | `/zantarix-rules` | Lists the rules each plugin loaded and how always-on rules are being delivered |
