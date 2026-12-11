# Grok Bot — catalog README Showcase review

Handoff for **#proj-docs** Grok Bot (`profusion/projects`) after the skill lands in `barbieri/barbieri-playground`.

## Why

Catalog READMEs are portfolio pieces for hiring and client conversations. Lint and Compliance checks are necessary but not sufficient: a doc can pass markdownlint while selling the client's product instead of Profusion's server engineering. Human review feedback on `profusion/projects#493` (dotdash-people-app-api) defined the **Showcase** axis and a **backend-specific** rubric.

## Skill source (this repo)

| Artifact | Path |
|----------|------|
| Review skill | `.agents/skills/project-catalog-readme-review/SKILL.md` |
| Backend Showcase rubric | `.agents/skills/project-catalog-readme-review/references/backend-rubric.md` |
| Challenge antipatterns | `.agents/skills/project-catalog-readme-review/references/challenge-antipatterns.md` |
| Maintainer notes | `docs/agents/project-catalog-review.md` |

Install in `profusion/projects` after merge: copy the `project-catalog-readme-review` skill tree into that repo's `.agents/skills/`, or add a `skills-lock.json` entry pointing at this repository and run `npx skills update` (same pattern as other consumed skills).

## Grok Bot behavior change

Today section **2B** of `BOT_AUTOMATIONS.md` covers Compliance-style catalog review on third-party docs PRs. Extend it so every qualifying PR runs **two parallel sub-agents** (same pattern as `code-review`):

1. **Compliance** — existing checklist: frontmatter, commit subjects, validators, platform consistency.
2. **Showcase** — load `project-catalog-readme-review`, pick rubric by surface (`backend-rubric.md` for API/services), apply `challenge-antipatterns.md`.

### Merge signal

- **Do not** treat Compliance-only pass as ready for human `@profusion/project-catalog` merge.
- **Blocking** Showcase findings block the bot's "ready for human catalog review" Slack line (section 2B case 1), same as Compliance blockers.
- Re-review state transitions (resolved blockers / new blockers) stay as already defined in 2B; Showcase blockers count in both directions.

### GitHub review comment shape

Post one comment (or update the existing bot review) with:

```markdown
## Compliance

…

## Showcase

…

**Blocking:** N Compliance, M Showcase  
**Suggestions:** …

Human **project-catalog** review should wait: yes/no
```

### Showcase blockers to call out explicitly

- Frontmatter lists iOS/Android but the README body is API-only (or the reverse).
- Backend entry with no architecture diagram and no screenshots.
- Named capabilities (cache, rate limit, feed, metrics, subscription, ingestion) with no mechanism, tradeoff, or evidence (numbers or explicit "not documented").
- **Challenges** items that match `challenge-antipatterns.md` (hygiene ≠ challenge).
- Long client product pitch without transferable server engineering.

### Routing rubric

| Signal in README / frontmatter | Rubric file |
|--------------------------------|-------------|
| Backend, API, services, workers | `references/backend-rubric.md` |
| Primary iOS/Android | `references/mobile-rubric.md` |
| Else | `references/generic-showcase-rubric.md` |

### PR detection (unchanged)

Docs PRs: `**/README.md` under a project folder and/or commit prefix `updated(<slug>):`, `new(`, `media(` per `CONTRIBUTING.md`.

## `profusion/projects` edits (companion PR)

Suggested minimal diff for the catalog repo:

1. **`AGENTS.md`** — after existing code-review pointer, add:

   ```markdown
   For catalog project README pull requests, load
   `.agents/skills/project-catalog-readme-review/SKILL.md` (see
   `docs/agents/project-catalog-review.md` in barbieri-playground or the vendored copy).
   ```

2. **`BOT_AUTOMATIONS.md` §2B** — add a paragraph: on docs PR reviews, load `project-catalog-readme-review` instead of generic `technical-writing`-only review; post Compliance + Showcase sections; Showcase blocking items prevent "pronto para review humana" until cleared.

3. **`.agents/skills/`** — vendor the skill directory from this repo's default branch.

4. **Optional:** link this handoff from `docs/agents/project-catalog-review.md` in the catalog repo (short pointer file).

## Regression example

Apply the skill to `dotdash-people-app-api/README.md` at `profusion/projects#493` head. Expected Showcase blockers include: missing scale/SLO/observability numbers, shallow cache and rate-limit mentions, feature-list tone, weak Challenges, simplified architecture diagram for a multi-service system.

## Owners

- Skill content: `barbieri-playground` (this repository).
- Grok Bot wiring: `#proj-docs` bot maintainers (`BOT_AUTOMATIONS.md`, skills install) — coordinate with <@U09F558G7C0> for catalog human review policy.