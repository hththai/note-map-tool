## Git workflow
- NEVER merge into or push to `main` unless I explicitly say so. The default deliverable is a separate feature/release branch pushed to origin, not a PR or merge.
- Use Conventional Commits (feat:, fix:, chore:, docs:).
- Before creating a branch, check that the name doesn't collide with an existing branch (e.g. `release` vs `release/v1.3.0`).

## Artifacts & verification
- Save screenshots, mockups and diagrams inside the project folder (e.g. `docs/screenshots/`), never in a scratchpad or temp directory.
- Docs must render on GitHub: use Mermaid in Markdown, not standalone HTML.
- Mockups must reuse existing branding assets (dog/paw icons, favicon) from the repo.
- Run and test any generated script (e.g. Blender Python) headlessly before handing it to me.

## Agent skills
- Plan by Opus, implement by Sonnet and Haiku.
- Approach Test cases first by Opus.

### Issue tracker

Issues and specs are local Markdown files under `.scratch/<feature>/`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default labels (needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix), recorded as a `Status:` line in each file. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the project root. See `docs/agents/domain.md`.
