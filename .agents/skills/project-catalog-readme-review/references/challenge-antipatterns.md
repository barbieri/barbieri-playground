# Challenges — antipatterns

The catalog **Challenges** section is for problems that needed real engineering judgment. Do not pad it with routine project friction.

## Not challenges (Compliance or Showcase should flag)

- Missing or unclear business rules from the client
- Weak formatting, lint, or documentation standards on the client side
- Insufficient QA capacity or manual test burden
- Communication gaps, turnover, or staffing notes without a technical consequence
- "Hard to understand legacy code" without a concrete technical remediation story

## Weak challenge (suggest rewrite)

- Domain-only backfill stories ("badge X for campaign Y") with no data-volume, idempotency, downtime, or verification angle
- One-line challenges with no outcome or learning

## Strong challenge (target shape)

State the **constraint**, the **approach**, and the **residual risk or lesson**:

- "Games service schema migration with zero-downtime deploy: expand-contract across N services; backfill job idempotent on `(user_id, game_id)`; replay queue for rows failing validation."
- "Vault-backed secrets for Firebase functions: removed repo keys; cold-start latency budget required regional secret cache with TTL and rotation runbook."

Showcase review should ask authors to reframed weak items into this shape or move hygiene items out of Challenges entirely.