# 0001 — Source language

- Status: Accepted
- Date: 2026-12-19

## Context
The [specification](../spec.md) sets two constraints on the source code of the action:
- it runs directly with Node, with no build step and no committed bundle;
- it uses the Node version of the job and never changes it, so the minimum Node version must stay low.

`@axe-core/playwright` (4.14.1) already requires Node 22.12.0 or later, whatever the language. The choice of language can only raise the minimum above that.

The code is written with the help of AI agents. Errors that a tool can detect automatically should be caught before review.

## Options

### TypeScript, run directly by Node
Node removes the types when it loads the file, without checking them.
- For: `tsc --noEmit` finds type errors before the code runs, for people and for agents.
- For: it is the maintainer's main language.
- Against: the minimum is Node 22.18.0, the first Node 22 version that does this by default.
- Against: it needs a `tsconfig.json`, TypeScript as a development dependency and a CI step.
- Against: only erasable syntax is allowed, meaning syntax that Node can remove without generating code.
- Against: in Node 22, this feature is a [release candidate](https://nodejs.org/docs/latest-v22.x/api/typescript.html) (stability 1.2), not yet stable. It has shown no warning in the logs since 22.18.0. It is [stable](https://nodejs.org/api/typescript.html) from Node 24.12.0.

### JavaScript with JSDoc types and `// @ts-check`
- For: `tsc` checks the types, and the minimum stays at Node 22.12.0.
- Against: types written in comments are longer and harder to read.
- Against: it needs the same `tsc` setup as TypeScript.

### JavaScript
- For: no setup, and the minimum stays at Node 22.12.0.
- Against: type errors only appear in tests or at run time.

## Decision
The action is written in TypeScript and run directly by Node.

Type checking adds an automatic safeguard at a low cost. The higher minimum has little effect:
- A workflow that does not choose a Node version gets the default one of the runner. On `ubuntu-latest` (Ubuntu 26.04), it is [Node 24.24.0](https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2604-Readme.md) (image 20261214.36.1). On Ubuntu 24.04 and 22.04, it is a Node 22 version above 22.18.0.
- A workflow that asks for Node 22 without an exact version gets a recent one, already above 22.18.0.

We accept the risk of a feature that is not yet stable in Node 22: a later Node 22 release could still change it.

## Consequences
- The minimum is Node 22.18.0, as stated in the specification.
- CI runs `tsc --noEmit` on every pull request, and a type error fails it. This step is essential, because Node does not check types.
- Only erasable syntax is used: no `enum`, no parameter properties, no `namespace` containing code, no decorators. The `erasableSyntaxOnly` option of `tsconfig.json` enforces this.
- Type imports use `import type`, and relative imports include the `.ts` extension. Node requires both. In `tsconfig.json`, `verbatimModuleSyntax` enforces the first. For the second, `module: nodenext` rejects an import without an extension, and `allowImportingTsExtensions` allows `.ts`. `tsc` still accepts `./file.js` for a `file.ts`, which fails when Node runs it: only the tests catch that case.
- CI runs the tests on Node 22.18.0 (the minimum promised by the specification), on the latest Node 22 release, and on the default Node version of `ubuntu-latest`. A failure on any of them fails the CI.
- TypeScript is a development dependency. The action installs its dependencies without the development ones, so TypeScript is never installed in users' workflows.
