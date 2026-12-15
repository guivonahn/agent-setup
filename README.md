# Agent Setup

Four reusable skills for Codex.

- [Ponytail](skills/ponytail/SKILL.md) keeps code changes small and complete. [Upstream](https://github.com/DietrichGebert/ponytail)
- [Caveman](skills/caveman/SKILL.md) makes responses concise while preserving technical detail. [Upstream](https://github.com/JuliusBrussee/caveman)
- [Codex Council](skills/codex-council/SKILL.md) gathers independent reviews and synthesizes their findings. The CLI requires the [upstream plugin](https://github.com/ercoledevs/codex-council).
- [Discrete Math Testing](skills/discrete-math-testing/SKILL.md) turns contracts and invariants into executable checks using exhaustive, formal, and property-based methods where appropriate.

## Install

Copy the skill folders you want from `skills/` to `~/.codex/skills/` or
`$CODEX_HOME/skills/` if you use a custom Codex home. Start a new Codex session
and invoke a skill by name, for example `$ponytail`.
