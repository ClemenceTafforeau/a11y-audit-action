# a11y-audit-action

A GitHub Action that audits a web project against WCAG success criteria and groups the results by RGAA theme, in a report for humans and a JSON report for scripts and agents.

## Read first
- `docs/spec.md`: what the action does. Read it before planning any change.
- `docs/decisions/`: architecture decision records (ADR). Check them before proposing a technical choice.

## Stack and constraints
- TypeScript run directly by Node 22.18.0 or later. No build step, no committed bundle.
- Erasable syntax only: no `enum`, `namespace`, parameter properties or decorators.
- Composite action, run on Linux runners only.
- Development happens on Windows: npm scripts must work on Windows and Linux.

## Commands
- None yet. Add each command here as soon as it exists.

## Conventions
- Conventional Commits; one logical change per commit.
- When a behavior changes, update the specification in the same commit.
- Code, comments and documentation are in English.
- Run the verification commands, and make them pass, before saying a task is done.

## Ask first
- Adding a dependency.
- Changing a decision written in the specification or an ADR.

## Never
- Weaken a test, or the conformance warning of the report, to make the build pass.
- Read or commit a secret or a `.env` file.
- Interpolate `${{ }}` expressions inside a `run:` script: pass inputs and other values to shell steps through `env:`.