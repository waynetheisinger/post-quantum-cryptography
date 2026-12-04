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

## Knowledge base

This project's source material is the marketing PDFs in the repo root, digested under `knowledge/`. Both are gitignored (paid course content; the repo is public), so they exist only on this machine.

@knowledge/INDEX.md

- Before any marketing, copy, offer, pricing, follow-up or planning task, pick the relevant digests from the index above and read them in full. Use the source's own frameworks and vocabulary.
- For exact wording, numbers or detail a digest doesn't hold, grep `knowledge/raw/<slug>.txt`; don't read raw files whole.
- New sources: follow "Adding a source" in the index and `knowledge/_FORMAT.md`.
