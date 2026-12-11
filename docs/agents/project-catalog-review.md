# Project catalog documentation review

AI and human reviewers for `profusion/projects` should treat catalog READMEs as **portfolio pieces**, not internal changelogs.

## Skill

Load `.agents/skills/project-catalog-readme-review/SKILL.md` for every catalog README pull request.

- **Compliance** — repo checklist, frontmatter, commit subjects, validators, platform consistency.
- **Showcase** — transferable technical depth for hiring and client conversations (the backend rubric lives under `references/backend-rubric.md`).

A PR that passes markdownlint and Compliance can still fail Showcase. Merge policy for automated review: **no merge signal until both axes have zero blocking Showcase and Compliance items** (human `@profusion/project-catalog` remains required).

## Bot changes (proposal)

Grok Bot (`profusion/projects`, `BOT_AUTOMATIONS.md` §2B): step-by-step handoff in
[`grok-bot-project-catalog-handoff.md`](grok-bot-project-catalog-handoff.md).

1. **Route by surface** — infer backend vs mobile from frontmatter and path; attach the matching rubric file to the Showcase sub-agent.
2. **Replace generic doc review** — do not use only `technical-writing` for catalog READMEs; always run the two-axis skill.
3. **Output shape** — GitHub comment with `## Compliance` and `## Showcase`, blocking counts, and explicit callouts for:
   - platform/frontmatter mismatch (for example iOS/Android named but body is API-only);
   - missing architecture diagram for backend entries without screenshots;
   - feature bullets without mechanism/evidence;
   - Challenges that match `challenge-antipatterns.md`.
4. **Evidence requests** — Showcase blockers should name missing quantities (traffic, p99, data volume, cache impact, deploy model) rather than accepting capability names alone.
5. **Merge signal** — Showcase blocking items gate the bot's "ready for human catalog review" message the same way Compliance blockers do.

## Human rationale (summary)

Readers are developers we may hire and clients evaluating our server experience. They map **scale, security, isolation, observability, and performance tradeoffs** to their own domains. Client product marketing belongs in a short context blurb only. Hard integrations (payments, feeds, metrics) deserve implementation and ops detail. Work we did not build (for example external release bots) must not dominate the story.

Origin: catalog review feedback on `profusion/projects#493` (dotdash-people-app-api), December 2026.