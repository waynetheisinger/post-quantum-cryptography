## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues for waynetheisinger/post-quantum-cryptography, using the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Pull requests

- Always write PR bodies with the `pr` skill (Summary / Evidence / Merge Danger template). Load it before every `gh pr create` or `gh pr edit --body-file`.
- "Push" means push the branch **and** open a PR (or refresh the existing PR's body to match the current diff).

## The plan

This repo is one area of the plan kept in the private hub, `~/Herd/orchid-hq`. Decisions that cross areas are made there; build work for this area is ticketed here. The hub file below carries the repo map and the marketing knowledge-base rules.

@~/Herd/orchid-hq/PLAN.md
@~/Herd/orchid-hq/SHARED.md

- This repo is **public**: never copy the plan, the knowledge base, pricing or contacts into it.
