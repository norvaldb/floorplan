# Agent instructions

These are shared repository instructions for GitHub Copilot and other coding agents that read `AGENTS.md`. GitHub Copilot is the main integration target for future development. Claude Code and Codex are currently supported integrations and must keep working as Copilot support is added. These instructions complement, rather than replace, the existing agent-specific configuration and documentation.

## Project overview

Floorplan is a local-first codebase-mapping plugin. Its scripts use plain Node.js (Node 18+) with no runtime dependencies. The main implementation is under `skills/floorplan/`; regression tests and representative sample projects are under `tests/`. See [docs/development.md](docs/development.md) for the repository layout and component-specific guidance.

## Development requirements

- **Use TDD for all new code.** Before implementing behavior, add or update a focused test, run it to confirm it fails for the expected reason, then implement the smallest change that makes it pass. Run the relevant tests again and refactor while keeping them green. Bug fixes must include a regression test that fails before the fix.
- **Write clean, maintainable code and apply SOLID principles.** Prefer clear names, small cohesive functions, explicit responsibilities, and straightforward control flow. Keep abstractions proportionate to the problem; do not introduce unnecessary indirection or force object-oriented patterns into code that does not benefit from them.
- Follow existing patterns and preserve the project's supported Node.js versions and behavior.
- Do not add dependencies. Use Node.js built-ins and existing project utilities.
- Keep user-facing text plain-language and useful to non-engineers.

## Project-specific safeguards

- Never store, log, or display secret values. Health findings may identify locations and masked hints, but must not expose the value.
- Keep examples generic; do not put details from private projects in code, comments, tests, documentation, or screenshots. Build secret-looking test values at runtime.
- Preserve the local-first behavior and documented privacy and security guarantees.
- When changing the process shared between agent sessions and unattended use, keep `skills/floorplan/SKILL.md` and `skills/floorplan/workflow.json` in sync.
- When adding or changing an agent integration, follow the “Adding an agent” guidance in `docs/development.md`. Enforce read-only behavior through the agent's CLI where required, never accept a command to run from the page or saved settings, and add tests using the fake CLI fixtures.
- For GitHub Copilot support, use the same Node.js 18+ and no-dependency architecture as existing integrations. Keep shared workflow and script behavior agent-neutral; add Copilot-specific discovery and invocation separately. Do not assume that a Copilot CLI, skill format or read-only mode is available until it is implemented and verified.
- For agent integrations, add separate detection, invocation and fake-CLI coverage rather than changing Claude/Codex behavior through broad fallbacks. Update the relevant README, privacy, troubleshooting and development documentation.
- Viewer extensions under `skills/floorplan/assets/ui/` must use the shared `window.Floorplan` APIs. In particular, use its clipboard and window-opening helpers rather than browser APIs directly.

## Validation

- Run `npm test` for code and test changes. Tests use Node's built-in test runner and need no dependency installation.
- When changing Claude plugin structure or metadata, run `claude plugin validate . --profile directory` if Claude Code is installed and the change affects that integration.
- When adding GitHub Copilot support or changing shared agent integration code, run focused agent tests and `npm test`. Do not run Claude-specific validation as a substitute for Copilot integration tests.
- Update `CHANGELOG.md` under `Unreleased` when a change has user-visible behavior.
