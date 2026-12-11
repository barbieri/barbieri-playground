---
name: project-catalog-readme-review
description: "Review profusion/projects catalog README updates (docs PRs) on two axes: Compliance (frontmatter, CONTRIBUTING, checklist) and Showcase (technical portfolio depth for hiring and sales). Use when reviewing or authoring project documentation in the projects catalog, dotdash README PRs, project-catalog bot reviews, or when the user asks for backend/server catalog doc review."
---

Project catalog READMEs sell **Profusion's technical work**, not the client's product. The reader is a prospective developer or client mapping our experience to their problem.

Two-axis review of the README diff (and linked assets) in a `profusion/projects` PR:

- **Compliance**: does the change meet the catalog repo's documented rules?
- **Showcase**: does the prose foreground transferable server engineering (scale, security, performance, ops) with evidence?

Both axes run as **parallel sub-agents**, then this skill aggregates.

For writing or heavily rewriting a README, also apply **technical-writing** after Showcase findings are addressed.

## Process

### 1. Pin the change

Use the README path from the PR (for example `dotdash-people-app-api/README.md`). Diff with `git diff <base>...HEAD -- <path>` and read any new images or diagrams in the project folder.

Confirm the PR targets a catalog documentation update. If the diff is only tooling, skip Showcase and say why.

### 2. Classify the project surface

From frontmatter and README body, pick one primary rubric:

| Signal | Rubric |
|--------|--------|
| Backend, API, services, workers, data plane | `references/backend-rubric.md` |
| iOS or Android primary (frontmatter or README) | `references/mobile-rubric.md` (placeholder: Compliance + Showcase with screenshots/GIFs) |
| Else | `references/generic-showcase-rubric.md` |

If frontmatter names mobile platforms but the README describes backend work (or the opposite), Compliance must **block** until platform and body agree.

### 3. Load Compliance sources

In the catalog repo checkout, read what exists:

- Root or `CONTRIBUTING.md` (commit subject convention, for example `updated(<folder>):`)
- PR template checklist (challenges, achievements, value, media)
- `yarn catalog:*` or documented validators mentioned in the PR

Paste the checklist items the Compliance sub-agent must enforce.

### 4. Spawn both sub-agents in parallel

**Compliance sub-agent** brief:

- Diff and checklist from steps 1–3.
- Report only catalog-rule violations: frontmatter, commit messages, required sections, lint/format commands cited vs run, platform mismatch.
- Quote the rule or checklist line per finding. Label **blocking** vs **suggestion**.

**Showcase sub-agent** brief:

- Full README (not only the diff) plus the rubric file from step 2.
- Also read `references/challenge-antipatterns.md`.
- Audience: hiring and sales. Less client product pitch; more what we engineered and how it transfers.
- For each finding: quote the README passage, name the missing **showcase** dimension (see rubric), and say **blocking** vs **suggestion**. Blocking = reads like a feature list or changelog with no transferable tech, wrong Challenges content, or a named component (cache, rate limit, ingestion) with zero implementation depth.
- Ask for numbers or explicit unknowns: scale, latency percentiles, data volume, cache impact, deploy model. "Not documented" is a finding if the README claims the capability.
- Under 600 words.

If the repo is sparse-checkout and facts live only in Slack or runbooks, Showcase may flag **evidence gap** and list what authors should add; do not invent metrics.

### 5. Aggregate

Present `## Compliance` and `## Showcase` verbatim or lightly cleaned. Do not merge axes.

End with:

- Count of blocking vs suggestion per axis.
- Whether human **project-catalog** approval should wait on Showcase blockers (default: yes when any Showcase blocking item remains).

## Bot wiring (profusion/projects)

When automating review on docs PRs:

1. Detect catalog docs PRs (path `**/README.md` under a project folder, or `docs(` commit prefix).
2. Load this skill; set fixed point to PR base branch.
3. Post two sections to GitHub matching steps 5–5 (Compliance / Showcase).
4. Do not treat Compliance pass as merge-ready until Showcase has zero blocking items.

Details for maintainers: `docs/agents/project-catalog-review.md`.