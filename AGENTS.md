# SkellyLogs — Agent Guidance

Follow the containing workspace's `AGENTS.md` for Git policy, code comments policy, and continuity/skills.

## Ownership

SkellyLogs owns reusable logging configuration, handlers, and queue behavior. Application integration and relay orchestration belong to consuming applications—keep this package independently usable with zero imports from consumers.

## Entry points

- Package overview & usage: [README.md](README.md)
- Implementation & tests: `skellylogs/`, `tests/`
- Handler/queue vs. consumer relay lifecycle context: [notes/LOGGING_LIFECYCLE_HANDOFF.md](notes/LOGGING_LIFECYCLE_HANDOFF.md) (verify dated findings against current code before treating them as active failures)
