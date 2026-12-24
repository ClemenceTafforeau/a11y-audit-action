# Technical plan — a11y-audit-action v1

## Context
The repository only contains the specification (`docs/spec.md`), ADR 0001 (TypeScript run directly by Node 22.18.0 or later) and `AGENTS.md`. There is no code yet. This plan sets the modules, the dependencies, the test strategy and how each group of acceptance criteria is verified, before any code is written. The dependencies listed here need explicit approval (`AGENTS.md`, "Ask first").

## Working principles
- Keep version 1 small.
- Have CI check the work from the start.
- Write an ADR only for a decision that is hard to undo.
- For each postponed item, say what version 1 does instead.

## General approach
- A single Node run (`src/main.ts`) does the whole audit. The rest of the action is YAML in `action.yml`: OS and Node checks, installation, cache and artifact.
- No GitHub toolkit:
  - inputs come from `INPUT_*` environment variables. A composite action does not set these variables for its steps, so the audit step of `action.yml` maps each input through `env:`. Inputs never appear as `${{ }}` inside `run:`;
  - outputs are written to `$GITHUB_OUTPUT` and `$GITHUB_STEP_SUMMARY` with `node:fs`;
  - log masking uses `::add-mask::`, for the raw, URL-encoded and HTML-escaped forms of each cookie value of 8 characters or more.
- Every string the action writes goes through `mask()`: every field of the report, the summary, the log lines and the server output.
- All business logic lives in pure functions that can be tested without a browser. Only `audit.ts` uses Playwright.
- The JSON report is the single source: the Markdown summary is rendered from the same object, so the counts match by construction.

## Files and modules
```
action.yml           composite: guards, cache, install, audit, artifact
package.json         exact dependencies, scripts, engines.node >= 22.18.0
package-lock.json
tsconfig.json        noEmit, erasableSyntaxOnly, verbatimModuleSyntax, module nodenext, allowImportingTsExtensions
src/main.ts          orchestration and GitHub I/O
src/inputs.ts        reading and validating inputs; cookies; masking function
src/server.ts        start-command and waiting for url
src/pages.ts         URL resolution, sitemap, deduplication, max-pages, common-redirect detection
src/audit.ts         Chromium and axe, one page at a time; rule selection; iframes
src/report.ts        JSON report: RGAA and WCAG tags, blocking, totals, extracts
src/summary.ts       Markdown rendering in en/fr, including the pre-audit error summary
README.md            user documentation
test/unit/           unit tests (*.test.ts)
test/browser/        browser tests (*.test.ts)
test/fixtures/       node:http server and test HTML pages
.github/workflows/ci.yml
```

### Role of each module
- **`inputs.ts`** reads the `INPUT_*` variables mapped by the audit step (step 7 of `action.yml`) and returns either a validated `Settings` object or an error. The error names the input and its allowed values. The module also:
  - parses the cookies (`name=value`, split at the first `=`);
  - builds `mask(text)`, which replaces each value of 8 characters or more with `***`, in three forms: raw, URL-encoded and HTML-escaped;
  - produces the warnings for short values.
- **`server.ts`**:
  - starts `start-command` with `spawn(cmd, { shell: true, detached: true })`;
  - keeps the last lines of output (stdout and stderr, masked) in a ring buffer;
  - polls `url` every second, where any status below 500 counts as a response;
  - fails at once if the process exits, and after `wait-timeout` otherwise;
  - stops the process group with `process.kill(-pid)` in a `finally` block.
- **`pages.ts`** (pure functions, except reading the sitemap):
  - resolves `paths` against `url`, keeping its subpath;
  - rewrites a `<loc>` from another origin to the origin of `url`, with the same path and without the subpath;
  - follows a sitemap index;
  - removes identical addresses, ignoring the fragment, then cuts at `max-pages` and counts the pages left out;
  - merges two addresses whose final URLs, without the fragment, are the same;
  - applies the rule "all addresses end up at the same unexpected URL", only when every address has a final URL.

  Host comparisons use the host name without the port. Origin comparisons (for sitemap URLs) use the scheme, host name and port.

  The sitemap is downloaded with Playwright's `context.request`, which sends the cookies only to the host of `url`. It is parsed by `DOMParser` in Chromium, which reports invalid XML (see Dependencies).
- **`audit.ts`**:
  - It launches Chromium with a single context: 1280x720 viewport, `colorScheme: 'light'`, `locale: 'en-US'` and `reducedMotion: 'reduce'`. The cookies are set with `url` equal to the origin of `url` followed by `/`. They are host-only cookies with the path `/`, never sent elsewhere. Set through `url` itself, a subpath `url` would give them the subpath as their path, and the sitemap or the assets served from `/` would get no cookie.
  - Each address gets a new page:
    1. `goto` with `waitUntil: 'load'` and a 30-second limit, then `networkidle` with a 2-second limit whose expiry is ignored;
    2. checks of the HTTP status, the `content-type` and the final host. An address is skipped as non-HTML only when a response with a non-HTML `content-type` was actually seen (main response or download event). Any other aborted navigation, `ERR_ABORTED` included, makes the page not audited;
    3. a run of `AxeBuilder` with the computed list of rules.
  - The content of third-party iframes is excluded by an axe context that targets the frame (`exclude: [[iframeSelector, 'html']]`). The `iframe` element itself is still audited.
  - A same-host frame where axe cannot be injected, or fails, makes the page not audited, because `@axe-core/playwright` may skip such a frame silently. How to detect it is a prototype item, for example by comparing the frames that returned results with the frames Playwright lists.
  - `selectRules(axeMetadata, version, level)` is a pure function:
    - it keeps the rules tagged RGAA without any WCAG tag, whatever the version and level;
    - every other rule, RGAA-tagged or not, runs only if one of its `wcag2{0,1,2}{a,aa}` tags is within the requested version and level;
    - it removes `experimental` rules and rules disabled by default, except `target-size` with 2.2 AA.
  - Each error (goto, crash, certificate, DNS, axe) becomes a short reason in English. There is no second attempt.
- **`report.ts`** (pure):
  - turns the axe results into one violation per node and per page;
  - reads the RGAA theme and tests from `RGAA-x.y.z` (lowest theme, other themes mentioned), and the WCAG criteria from `wcag(\d)(\d)(\d+)`;
  - computes `blocking` from `fail-on`;
  - applies `mask()` to every string field (URLs, selectors, extracts, reasons), then cuts the HTML extract to at most 300 characters, ending with `…`;
  - computes the totals and writes `formatVersion`, the settings (cookie names only), RGAA 4, the axe version and the warning;
  - uses empty arrays, never missing fields.

  The TypeScript type of the report describes the format.
- **`summary.ts`** (pure) renders the Markdown from the report, with two dictionaries, `en` and `fr`, in the same file. It also renders the pre-audit error summary: the error and the suggested fix. That summary follows `summary-language` too, and falls back to English when `summary-language` itself is invalid. `inputs.ts` therefore reads `summary-language` on its own, before the other inputs. Logs stay in English.
- **`main.ts`** runs the steps in order:
  - It launches Chromium before reading the sitemap, which needs `context.request`. A browser that does not start is an error before the audit.
  - On an error before the audit, it writes the summary, produces no JSON, sets no outputs and exits with code 1.
  - Once the audit has started, it always writes the JSON, the summary and the outputs. It then exits with code 1 if the build must fail.
  - The JSON goes into a new directory created with `fs.mkdtemp` under `$RUNNER_TEMP`. Two runs in the same job never share a path, and a run that fails before the audit never leaves an earlier report at the path a script would read.
  - Every log line goes through `mask()`.

### Steps of `action.yml`
1. If `runner.os != 'Linux'`, the step writes `::error::` and stops.
2. A `node -e` check in JavaScript tests the Node version, because an old Node cannot read `.ts`. It requires both a version of at least 22.18.0 and a truthy `process.features.typescript`: Node 23.0 to 23.5 are above 22.18.0 but do not strip types by default. The message gives the minimum version.
3. The cache key combines `runner.os`, `runner.arch` (both passed through `env:`) and `sha256sum "$GITHUB_ACTION_PATH/package-lock.json"`.
   - `hashFiles()` cannot see outside the workspace, hence `sha256sum`.
   - A Chromium cached on an x64 runner does not run on an arm64 runner, hence the architecture.
4. `actions/cache` covers the action's `node_modules` and `~/.cache/ms-playwright`.
5. On a cache miss, run `npm ci --omit=dev --ignore-scripts`, then `npx playwright-core install chromium`.
6. On every run, whether or not the cache was hit, run `install-deps` if the end-to-end slice shows it is needed (see ADR B). The system packages are not in the cache, and each job starts on a fresh runner.
7. `node src/main.ts` runs with `id: audit`. Its `env:` maps each input explicitly, e.g. `INPUT_MAX_PAGES: ${{ inputs.max-pages }}`.
8. `actions/upload-artifact`, pinned by SHA, runs with:
   - `if: always() && steps.audit.outputs.report-path != ''`;
   - `continue-on-error: true`;
   - `if-no-files-found: error`.
9. If the upload failed, a step writes an `::error::` that names the input without claiming it is the cause, since a missing file or a service outage also fails the upload. For example: "The report upload failed. The name given in `artifact-name` may already be used in this run." The step then runs `exit 1`. It reads the value of `artifact-name` from `env:`.
10. `outputs:` maps `steps.audit.outputs.*`.

## Dependencies

| Dependency | Kind | Why | Alternative without a dependency |
|---|---|---|---|
| `playwright-core` (exact version) | runtime | Drives Chromium: context (viewport, language, color scheme, reduced motion), host-only cookies, frames, crashes, requests with cookies. The `-core` package does not download a browser at install time; only Chromium is installed. | Start the Chromium binary and speak CDP over Node 22's built-in `WebSocket`. Browser download, waiting for `load` and network idle, frames and cookies would all have to be rewritten: thousands of lines. Rejected. |
| `@axe-core/playwright` (exact version) | runtime | Injects axe into every frame, including frames from another origin, and merges the results (`runPartial`/`finishRun`). Already implied by ADR 0001. | `axe-core` alone, with `page.addScriptTag` and `axe.run`. Same-host iframes from another origin are no longer audited, unless about 150 lines of cross-frame orchestration are rewritten. |
| `axe-core` (exact version, 4.11 or later) | runtime | The specification requires an exact axe version. An exact direct dependency makes this choice visible and testable. | Let the lockfile pin the transitive version. It is exact in practice, but invisible in `package.json` and easy to change by mistake. |
| `typescript` | development | `tsc --noEmit` (ADR 0001). | None: the decision is already made. |
| `@types/node` | development | Types for `node:fs`, `node:child_process`, `node:http` and `node:test`. | Write the declarations by hand. Rejected. |

Ruled out, because the standard library or the platform is enough:
- **`@actions/core`**: writing to `$GITHUB_OUTPUT` and `$GITHUB_STEP_SUMMARY`, and emitting `::error::` and `::add-mask::`, takes about ten lines.
- **`@actions/artifact`**: replaced by the `actions/upload-artifact` step.
- **`fast-xml-parser`**: replaced by `DOMParser` in Chromium, which is already there.
- **`tree-kill`**: replaced by `process.kill(-pid)`, which is Linux only, like the action.
- **`vitest` and `jest`**: replaced by `node:test` and `node:assert`.
- **`express`**: replaced by `node:http` for the fixtures.
- **ESLint and Prettier**: not requested. Version 1 relies on `tsc` alone.

## Test strategy
Three levels, all with `node:test`:

1. **Unit tests** (`npm test`, on Windows and Linux, without a browser) cover `inputs`, `pages` (except reading), `selectRules`, `report`, `summary` and `mask`. They cover most of the criteria.
2. **Browser tests** (`npm run test:browser`) need Chromium. CI runs them on Linux, on the Node matrix of ADR 0001, from the end-to-end slice on. They also run locally on Windows.
   - A `node:http` fixture server serves the test pages under two hosts, `localhost` and `127.0.0.1`. This gives "another host" without a network.
   - The server records each request (host, path, `Cookie` header, start and end times) for the checks.
   - Some tests run `src/main.ts` as a child process, with temporary files for `GITHUB_OUTPUT` and `GITHUB_STEP_SUMMARY`. They check the summary, the outputs and whether a JSON was written.
   - The 30-second page limit is an internal parameter of `auditPage`, set to 1 second in the tests. It is not an input of the action.
   - The process-group tests of `server.ts` are skipped outside Linux; CI runs them.
3. **End-to-end tests** (`.github/workflows/ci.yml`) use `uses: ./` against the fixture server, started by `start-command`.
   - Failing cases use `continue-on-error: true`. A later step then checks `steps.x.outcome`, the outputs and the JSON with `jq`.
   - Node matrix (ADR 0001): 22.18.0, the latest 22 and the default Node of `ubuntu-latest`.

npm scripts, which work with both cmd.exe and sh:
- `typecheck`: `tsc --noEmit`
- `test`: `node --test "test/unit/**/*.test.ts"`
- `test:browser`: `node --test "test/browser/**/*.test.ts"`

The tests check the behavior criterion by criterion with targeted assertions, without snapshots. `--experimental-test-snapshots` is not stable in Node 22.

## How each group of acceptance criteria is verified

| Group | Verification |
|---|---|
| Build result | **Unit:** `blocking` for each `fail-on`, and the exit decision (violations, failed pages, `none`). Each invalid input gives a message that names the input and its allowed values. **Browser, `main.ts` as a child process:** an invalid input, a missing sitemap, a site that does not respond and a browser that does not start (`PLAYWRIGHT_BROWSERS_PATH` set to an empty directory) each write the error and its fix in the summary, set no outputs and write no JSON. **End-to-end:** `fail-on: serious` and `none` on fixture pages. The same three failures before the audit fail the step, with no artifact. |
| Pages to audit | **Unit:** subpath of `url`, `url` without a trailing `/`, rewriting of sitemap URLs by origin (including another port on the same host name), deduplication (`/a` and `/a#x` are one address), cut at `max-pages` and pages left out, common-redirect rule (including the `/` to `/fr` case, and an address without a final URL, which disables the rule). **Browser:** with `paths` set, the server log shows no sitemap request; sitemap index; sitemap index in which one sitemap returns 404 fails before the audit, naming the file; invalid XML; missing or empty sitemap; 404 and 500; page too slow; PDF skipped; connection reset reported as not audited, not skipped; redirect followed; redirect to `127.0.0.1` refused; redirect to another port of `localhost` audited (the fixture server listens on a second port); a single request per failed page (server log). **Browser, `main.ts` as a child process:** for a common redirect, the reason comes right after the first line of the summary, and the hint about cookies appears only when `cookies` is set. |
| Page conditions | **Browser, black box:** a fixture page inserts a faulty element only if `innerWidth === 1280`, the scheme is light, the language is `en-US` and `reduced-motion` is `reduce`. The expected violation proves the context. Pages are audited one at a time: in the server log, the requests of two pages never overlap. A page with a request that never ends is audited about 2 seconds after `load`. A violation in a same-host iframe is reported, including when the iframe is on another port of `localhost`. A same-host iframe where axe cannot run makes the page not audited (the fixture comes out of the prototype). In an iframe on `127.0.0.1`, a violation inside its content does not appear, the iframe count is 1, and the `iframe` element without a title is reported. A page without iframes gives a count of 0. |
| Starting and reaching the site | **Browser or integration, on Linux:** server that starts late; `url` that returns 404 counts as a response, while 503 keeps the wait going until `wait-timeout`; command that exits (`exit 3`), with its last lines shown; `wait-timeout` exceeded; process stopped after a success and after a failure (port closed, PID gone). The server log shows the cookies sent to `localhost`, sitemap included, and never to `127.0.0.1`. With a subpath `url`, the cookies also reach `/sitemap.xml` and the assets served from `/`. A cookie value appears in a page's HTML, in its URL, in a selector (an `href`) and in a failure reason (a 404 URL that contains it). The value appears neither in the JSON, nor in the Markdown, nor in the captured output, in any of its three forms. The warning for a short value names the cookie without its value. |
| Rules checked | **Unit, with the real metadata of the pinned axe:** exact default set; `region`, `skip-link` and `table-duplicate-name` present; no `experimental` rule; `target-size` only with 2.2 AA; no other rule disabled by default. **Unit, with fake metadata:** a rule tagged RGAA whose only WCAG tag is AAA, or a later version than `wcag-version`, does not run. A fake axe result with `incomplete` does not appear in the report. |
| RGAA themes and tests | **Unit:** tag parsing; lowest theme, with the others mentioned; counts per theme add up to the total; "no theme" group; "according to axe" label; RGAA 4 and axe version. |
| Human-readable report | **Unit, on `summary.ts`:** first line; warning above the results, even for a clean audit; theme order; line of themes to check manually; one entry per rule; blocking violations visibly marked; selector listed once with all its pages; counters shown at 0; a clean audit says "No automatically detectable violation." The `en` and `fr` dictionaries have the same keys, and the `fr` rendering contains no `en` string outside axe messages. A pre-audit error summary is in French with `summary-language: fr`, and in English when `summary-language` is invalid; the matching log lines stay in English. A report larger than 1 MiB renders without error and does not change the exit code. **End-to-end:** a fixture page with enough violations to exceed 1 MiB. The build result follows the violations, and the JSON holds every violation. |
| Report for scripts and agents | **Unit:** `JSON.parse` of the written report; same totals as the first line of the summary; identical JSON in `en` and `fr`; `formatVersion`, conformance warning and totals always present; empty, not missing, values; one entry per page; extract of at most 300 characters, with the mark. **End-to-end:** artifact present even after a failure; two runs with the same `artifact-name` fail, with a message naming the input. |
| Action outputs | **End-to-end:** a `jq` step compares the outputs with the JSON totals, including when the build fails. |
| Distribution | **End-to-end:** jobs with `setup-node` 22.17.0 and 23.5.0 must fail with the minimum-version message. A `windows-latest` job must fail with the OS message. A second run must hit the cache (`cache-hit`). **Unit:** the injected axe version equals the one in `package.json`. |
| Documentation | **Review, at the README step:** the README lists every input of `action.yml` with its default. It states that "needs review" results are not reported, that access cookies must come from a secret, that values shorter than 8 characters are not masked, and that a server that detaches itself is not supported. |

Final check before saying "done": `npm run typecheck`, `npm test` and `npm run test:browser`, then green CI. Add these commands to the "Commands" section of `AGENTS.md` as soon as they exist.

## ADRs to write
- **A. Browser automation:** `playwright-core` with `@axe-core/playwright`, against Puppeteer with `@axe-core/puppeteer`, or raw CDP. Also decides the exact pin of `axe-core` as a direct dependency. To write before the end-to-end slice.
- **B. Composite layout.** To write from the results of the end-to-end slice. It covers:
  - Chromium installation and cache: `chromium` or `chromium-headless-shell`, `install-deps` or not, and the cache key computed in the shell;
  - the failure path: the audit exits with code 1, and the artifact upload runs with `if: always()`;
  - the name conflict: `continue-on-error` followed by a message step, against `@actions/artifact`.
- **F. Excluding the content of third-party iframes:** an axe context that targets the frame (`[[iframe, 'html']]`), against filtering the results afterwards, against `iframes: false`.
- **H. JSON report format and versioning policy:** what breaks compatibility, and how `formatVersion` relates to the action's semantic version. To write before the `report.ts` step.

Decisions recorded in this plan only, without an ADR:
- **No `@actions/*` toolkit:** GitHub I/O written by hand.
- **Sitemap read with `DOMParser`** in Chromium.
- **Test tools:** `node:test` and a fixture server with two hosts (`localhost` and `127.0.0.1`).
- **Rule selection computed at run time.** This needs no ADR, on one condition: a unit test compares the exact list of default rules with the pinned axe. An axe update then fails this test, which makes the rule change visible in the diff.

## Changes to the specification
The maintainer approved these changes; they are written in `docs/spec.md`, each with an acceptance criterion.

1. **Host means the host name, without the port,** because cookies ignore the port. The term is defined at the top of the acceptance criteria. A redirect or an iframe to `localhost:4000`, in a site at `localhost:3000`, is on the same host.
2. **Sitemap URLs are rewritten by origin** (scheme, host name and port), e.g. `http://localhost:4321/about` with `url: http://localhost:4173` is audited at `http://localhost:4173/about`.
3. **A `url` without a trailing `/`** is treated as if it had one.
4. **Common redirect:** the rule applies only when every address has a final URL. A non-HTML address has a final URL and counts. An address without a final URL is not audited, which fails the build anyway.
5. **RGAA rules:** rules tagged RGAA without any WCAG tag always run. Every other rule follows `wcag-version` and `wcag-level`, so an RGAA-tagged rule whose only WCAG tag is AAA, or a later version, does not run.
6. **Language of the summary:** the summary follows `summary-language`, including for an error before the audit. It is in English when `summary-language` itself is invalid. Logs, including error messages, stay in English.
7. **Chromium that does not start** is an error before the audit, with no JSON.
8. **Identical addresses before `max-pages`** ignore the fragment: `/a` and `/a#x` are the same address.

## Implementation order (one logical commit each)
1. **Skeleton and CI:**
   - `package.json` with development dependencies only, `tsconfig.json`, scripts and one trivial unit test;
   - `ci.yml`: typecheck and unit tests, Node matrix 22.18.0, latest 22 and default Node of `ubuntu-latest`;
   - the "Commands" section of `AGENTS.md`.
2. **Local prototypes,** throwaway and kept out of `main`:
   - detecting a non-HTML response behind the `ERR_ABORTED` of `goto`, from the response or the download event;
   - reading the `enabled` metadata of axe rules in Node, or else in the browser;
   - detecting a same-host frame where axe did not run, and building a fixture for it.

   The results go into this plan or into ADR F.
3. **Minimal end-to-end slice:** one page audited and a simple JSON, through the whole composite (guards, cache, installation, artifact, outputs).
   - It adds `test:browser` and a first end-to-end job to CI, on the same Node matrix as the unit tests.
   - It also clears two risks: Playwright support for Ubuntu 26.04, and `continue-on-error` in a composite.
   - It needs approval for the runtime dependencies and ADR A, and leads to ADR B.
   - Its simple JSON is not the format: ADR H sets the format.
4. **Then the modules, each with its tests:**
   1. `inputs.ts`;
   2. ADR H, then `report.ts` and `summary.ts`;
   3. `pages.ts`;
   4. ADR F, then `audit.ts`;
   5. `server.ts`;
   6. complete `main.ts`;
   7. `README.md`;
   8. complete end-to-end CI.
