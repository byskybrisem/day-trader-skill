# Claude Code model router
This rule applies only to Claude Code development sessions in this fork. Keep existing project guidance, permissions, required tests and approvals. It does not configure the application, an external provider, or a deployment.

When the main session is Opus 5.5 High, keep acceptance criteria and final review there. Choose a route directly from the task, with no separate classifier call:

- **Haiku + low** for narrow read-only summaries or well-defined mechanical work.
- **Sonnet + low** for scoped, reversible implementation with known verification.
- **Sonnet + medium** for multi-component work, debugging or test design.
- **Opus + high** for architecture, high-risk decisions, migrations, signing and releases. Model choice grants no new authority.

Use the repository's existing worker agent when suitable, otherwise a built-in agent; choose read-only tools for read-only work and pass only relevant context. Use no more than one worker concurrently for routing, subject to stricter project guidance. Set `model` and, when the tool supports it, `effort`. If a setting is unavailable, do not change global settings or claim the setting took effect.

Run the narrowest relevant verification plus required project checks. If it passes, do not escalate. If a check reveals a real defect, allow at most one focused attempt at a higher worker tier, then return to Opus if still unresolved. Do not escalate for permission, environment or configuration failures. Record the decision and verification briefly, without credentials, personal data, or raw session logs.
