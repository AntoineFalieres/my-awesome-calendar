---
name: roadmap-planning
description: Run an on-demand council of the project specialists to set shared priorities in ROADMAP.md/TODO.md, derive per-agent roadmaps and todos, save per-agent Markdown reports, then open a planning-only PR reviewed by the Code Quality Challenger.
---

# Roadmap Planning Council

Use this skill when asked to run the agent planning council, re-prioritize the
roadmap, or refresh per-agent roadmaps and todos. It is separate from
`roadmap-todo-changelog-auto-updater`, which only appends role-tagged entries
from merged PRs.

## Participants

| Report file | Agent | Role plan directory |
|---|---|---|
| `pm.md` | `product.mvp-strategist` | `planning/agents/pm/` |
| `seo.md` | `seo.technical-strategist` | `planning/agents/seo/` |
| `ux-ui.md` | `ux.conversion-designer` | `planning/agents/ux-ui/` |
| `full-stack.md` | `engineering.fullstack-lead` | `planning/agents/full-stack/` |
| `code-quality.md` | `engineering.code-quality-challenger` | `planning/agents/code-quality/` |
| `ad-ops.md` | `ads.monetization-optimizer` | `planning/agents/ad-ops/` |
| `legal.md` | `legal-compliance-reviewer` | `planning/agents/legal/` |

Legal output is a risk assessment, not a compliance certification. The
coordinator facilitates and writes files; it never replaces a specialist.

## Required Behavior

- Planning only: never implement backlog tasks, change application code, or merge.
- Never modify `CHANGELOG.md` or any content between `AUTO-*:START` / `AUTO-*:END`
  markers (byte-for-byte unchanged). Keep manual planning content unless a
  decision explicitly supersedes it.
- Do not mark a task done without code/test evidence; planning text can lag
  or lead the implementation.
- If a specialist cannot be invoked or does not respond, do not role-play it.
  Save an explicitly incomplete report for it, label the run incomplete, and
  stop before the PR step unless the user approves continuing.
- Escalate unresolved scope/priority disputes to the user instead of claiming consensus.

## Workflow

1. **Preflight.** Read `ROADMAP.md`, `TODO.md`, `CONSENT_POLICY.md`, existing
   `planning/agents/**`, relevant code/tests, and agent definitions. Record a
   hash or copy of the planning inputs. Choose `<run-id>` = `YYYY-MM-DD-<session-id>`.
   Confirm sub-agent delegation works before editing anything.
2. **Independent proposals.** Invoke all seven specialists with the same evidence
   and a planning-only objective. Each returns priorities, rationale, acceptance
   criteria, dependencies, risks, and objections to other roles.
3. **Discussion (one round).** Draft a shared ranking; send the synthesis and
   cross-role objections back to each specialist for one response. PM resolves
   product trade-offs; keep dissent visible.
4. **Shared plan.** Update the manual sections of `ROADMAP.md` and `TODO.md`:
   ordered milestones/tasks with stable IDs, priority (P0-P2), one accountable
   owner, collaborators, dependency IDs, status, evidence, and verifiable
   acceptance criteria.
5. **Per-agent plans.** Send the final shared plan to each specialist; each
   authors `planning/agents/<role>/ROADMAP.md` and `TODO.md`. Role tasks link to
   shared IDs and cannot add product commitments or override global priorities.
   A role with no work says so. The shared plan owns cross-role status.
6. **Validate, then write.** Before writing, check role coverage, unique IDs,
   valid dependencies without cycles, consistent priorities/status, and that
   inputs have not changed since preflight (stop and reconcile if they did).
7. **Reports.** Write to `reports/roadmap-planning/<run-id>/`: `summary.md`
   (discussion, decisions, dissent, priority changes, handoffs, open items) and
   one specialist-authored report per participant using the filenames above.
   Each report: initial recommendations, discussion response, final priorities
   and rationale, roadmap/TODO changes, dependencies, evidence, unresolved
   concerns, links to its plan files and the summary. Never edit prior runs.
   Re-read the written files to verify them.
8. **Engineer PR.** Only when all seven reports and `summary.md` exist,
   `engineering.fullstack-lead` follows `pull-request-authoring-workflow` and
   `caveman-commit`: commit only planning docs and reports (include the Copilot
   co-author trailer), push, and open or update a PR targeting `dev`
   (dev -> main -> release; never target `main`). Use the repository PR template
   and verify the rendered PR.
9. **Challenger review.** `engineering.code-quality-challenger` reviews the opened
   PR diff per `.github/agents/engineering/COLLABORATION.md`: consistency between
   shared and role plans, unjustified complexity or duplication, broken
   links/IDs, untestable acceptance criteria. Its tools are read-only, so the
   coordinator posts its findings as comment-style PR review comments (same
   GitHub account: no formal approval) and saves its review as
   `code-quality-pr-review.md` in the run directory via a follow-up commit
   to the same PR (planning files only).
10. **Fix round.** The engineer addresses findings in one round; the Challenger
    re-checks and records an Approval Signal or remaining concerns. Further
    rounds need a user decision. Never merge; report PR link, outcome, and open items.

## Document Shapes

Task line (shared and role plans):

```markdown
- [ ] **RP-012 (P0, owner: Full-Stack; with: SEO)** Summary. Depends on: RP-003.
  Evidence: file/test/link. Done when: verifiable criterion.
```

Role plan files start with a link to the shared plan and the latest report, and
reference shared IDs (`RP-###`) for every task derived from them. Reuse existing
IDs on repeat runs; add new ones sequentially; never renumber.

## Review Checks

- Seven role plans and seven reports plus `summary.md` exist for a complete run.
- Auto-managed blocks and `CHANGELOG.md` are unchanged (`git diff` shows no hunks there).
- PR diff contains only `ROADMAP.md`, `TODO.md`, `planning/**`, `reports/roadmap-planning/**`.
- PR base is `dev`; no merge, approval, or application-code change occurred.
