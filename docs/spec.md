# a11y-audit-action — specification

## Goal
This tool is a GitHub Action that audits a web project against WCAG success criteria. The report is grouped by RGAA (Référentiel général d’amélioration de l’accessibilité, the French framework for evaluating whether a digital service can be used by people with disabilities) themes ("thématiques"), and is readable by both humans and AI agents.

## Use cases
- As a developer, I want each pull request to be audited on a local build, so that I don't merge accessibility regressions.
- As a developer, I want a real audit report based on the deployed build, so that I can see what breaks in a deployed environment (staging or production): fonts, server headers, real content, etc.

## Inputs

### Common inputs
| Input | Required | Default | Allowed values | Purpose |
|---|---|---|---|---|
| url | yes | — | URL | Base URL of the site to audit (e.g. `http://localhost:3000`, `https://staging.example.com`). `paths` and `sitemap` are added to it, and its subpath is kept, with or without a trailing `/`: with `https://x.github.io/project/`, `/about` means `https://x.github.io/project/about`. |
| paths | no | — | Paths starting with `/`, one per line; query strings are allowed, full URLs are not | Pages to audit. When set, the sitemap is ignored. Use it to audit one representative page per template. |
| sitemap | no | `/sitemap.xml` | Path | Sitemap (or sitemap index) read when `paths` is empty. |
| max-pages | no | `50` | Positive integer | Maximum number of page addresses to request, from `paths` or from the sitemap. The first ones are kept, in the order they are listed. |
| fail-on | no | `serious` | `critical`, `serious`, `moderate`, `minor`, `none` | Lowest axe impact level that fails the build. `none` never fails on violations; a page that cannot be audited still fails (see Outputs). |
| wcag-version | no | `2.1` | `2.0`, `2.1`, `2.2` | WCAG version to check against. Versions are cumulative: 2.1 includes 2.0. |
| wcag-level | no | `AA` | `A`, `AA` | WCAG conformance level. Levels are cumulative: AA includes A. |
| summary-language | no | `en` | `en`, `fr` | Language of the human-readable summary. The messages that come from axe stay in English. |
| cookies | no | — | `name=value`, one per line | Cookies set before the audit, e.g. to pass an access gate (staging) or to record a cookie consent choice. Pass access cookies from a GitHub secret, never in plain text in the workflow. Values shorter than 8 characters are not masked in the reports: use a longer value for an access cookie. |
| wait-timeout | no | `120` | Seconds | How long to wait for `url` to respond before failing, with or without `start-command`. |
| artifact-name | no | `a11y-audit` | Artifact name | Name of the artifact that contains the JSON report. Change it when the action runs more than once in the same workflow run. |

### Local build inputs
| Input | Required | Default | Allowed values | Purpose |
|---|---|---|---|---|
| start-command | no | — | Shell command | Starts the site in the background before the audit (e.g. `npm run preview`). Leave empty when the site is already running. |

## Outputs
- The build fails when at least one violation is at or above the `fail-on` impact level, or when a page cannot be audited.
  - A violation is one rule broken by one element on one page: 10 images without a text alternative on a page are 10 violations.
  - A page that cannot be audited fails the build regardless of `fail-on`, including `none`: even in report-only mode, a broken page must never produce a clean report.
  - A page cannot be audited when anything prevents a complete audit: an HTTP error (4xx or 5xx), a page that does not load within 30 seconds, a browser crash, a redirect to another host, an invalid certificate, a DNS or connection error, an error in axe, etc.
  - The build also fails when every requested page ends up at the same unexpected URL, such as a login page (see Pages to audit).
- A human-readable report, shown on the GitHub run page as a Markdown summary. It contains:
  - a line at the top summing up the results;
  - a warning, placed above the results, that an automated audit does not prove RGAA conformance;
  - the violations grouped by RGAA themes, each with the elements and pages concerned, the RGAA tests according to axe, and a link to the rule's documentation;
  - the themes without any detected violation, to be checked manually;
  - the pages that could not be audited, with the reason;
  - the addresses skipped because they are not HTML;
  - the number of third-party iframes whose content was not audited;
  - the number of pages left out because of `max-pages`;
  - the RGAA version and the axe version.
- A report readable by a script or an agent: a JSON file, downloadable from the GitHub run as an artifact, so that the agent knows what to fix. It contains:
  - the version of the report format, the audit settings (without any cookie value), the RGAA version, the axe version and the conformance warning;
  - totals at the top: the number of violations, how many of them block the build, the number of third-party iframes whose content was not audited, and the number of pages left out because of `max-pages`;
  - for each violation: the rule and its impact, the link to its documentation, the RGAA theme, the RGAA tests according to axe, the WCAG success criteria, the page where it occurred, the CSS selector of the element, an extract of its HTML, and whether it blocks the build;
  - the pages audited, with the requested and the final URL when they differ;
  - the pages that could not be audited, with the reason;
  - the addresses skipped because they are not HTML.
- Action outputs, for the next steps of the workflow: the number of violations, the number of blocking violations, the number of pages that could not be audited, and the path of the JSON file on the runner.

## Acceptance criteria
In this specification, the host of a URL is its host name, without the port, because cookies ignore the port. The origin of a URL is its scheme, host name and port.

### Build result
- With `fail-on: serious`, a page with at least one `serious` or `critical` violation fails the build.
- With `fail-on: serious`, a page whose violations are all `moderate` or `minor` passes; those violations still appear in both reports.
- With `fail-on: none`, violations never fail the build, whatever their impact.
- A page that cannot be audited fails the build, whatever the value of `fail-on`, including `none`.
- An invalid input value (e.g. `fail-on: high`, `max-pages: 0`, a full URL in `paths`) fails the build before any page is audited, with a message naming the input and its allowed values.
- When the build fails before the audit starts (invalid input, missing sitemap, site that does not respond, browser that does not start), the summary shows the error and how to fix it, and no JSON report is produced: no JSON means no audit.
- If Chromium cannot start, the build fails before the audit starts: no page has been audited, and the cause is the environment, not a page.

### Pages to audit
- When `paths` is set, only those pages are audited and the sitemap is not read.
- When `paths` is empty, pages come from the sitemap; a sitemap index is followed to the sitemaps it lists.
- With `url: https://x.github.io/project/`, the path `/about` is audited at `https://x.github.io/project/about`, and the default sitemap is read at `https://x.github.io/project/sitemap.xml`.
- A `url` without a trailing `/` is treated as if it had one: with `url: https://x.github.io/project`, the path `/about` is audited at `https://x.github.io/project/about`.
- A sitemap URL with another origin than `url` (e.g. a production URL in a staging build) is audited at the origin of `url`, with the same path. The subpath of `url` is not added to it. With `url: http://localhost:4173`, the sitemap URL `http://localhost:4321/about` is audited at `http://localhost:4173/about`.
- A missing sitemap, or a sitemap with no URL, fails the build with a message suggesting the `paths` input.
- A sitemap that is not valid XML, or a sitemap index in which one sitemap cannot be read, fails the build before any page is audited, with a message naming the file.
- A page listed twice is audited once. Two addresses are the same page when their final URLs are identical, ignoring the fragment (`#…`) and keeping the query string. Both reports list the requested addresses that led to it.
- When there are more addresses than `max-pages`, exactly `max-pages` addresses are requested, the first ones in the order listed, and the others are counted as left out in both reports. Identical addresses are removed before counting, ignoring the fragment, which is never sent to the server: `/a` and `/a#x` are the same address; redirected duplicates, non-HTML content and pages that cannot be audited count towards the limit.
- A page that returns an HTTP error (4xx or 5xx), does not load within 30 seconds, makes the browser crash, or cannot be fully audited for any other reason is reported as not audited, with the reason, never as clean.
- A page that fails is not tried again.
- An address that returns something other than HTML (e.g. a PDF) is skipped and listed separately in both reports, without failing the build.
- Redirects are followed and the final page is audited. When the final URL differs from the requested one, both reports show the requested and the final URL.
- A page that redirects to another host cannot be audited.
- The port is not part of the host: a page at `localhost:3000` that redirects to `localhost:4000` is audited, and the content of an iframe on `localhost:4000` in that page is audited with it.
- When at least two different addresses are requested, and all of them end up at the same final URL, and that URL is not one of the requested addresses, the build fails, with or without `cookies`. Both reports are still produced, and the reason appears right after the first line of the summary. The message suggests checking the cookies only when `cookies` is set.
- With `paths` set to `/` and `/fr`, and `/` redirecting to `/fr`, the previous rule does not fail the build: `/fr` is audited once.
- The rule on a common final URL applies only when every requested address has a final URL, i.e. the server answered it, after redirects. An address that returns something other than HTML has a final URL and counts. When an address has no final URL (e.g. a DNS error), the rule does not apply; that address is reported as not audited, which fails the build.

### Page conditions
- Pages are audited in Chromium, one at a time.
- Every page is audited with a 1280x720 viewport, the light color scheme, the `en-US` browser language and `prefers-reduced-motion: reduce`.
- A page is audited once its `load` event has fired and its network is idle. A page whose network never goes idle is still audited 2 seconds after `load`, without failing.
- A cookie banner is audited like the rest of the page. A site that records consent in a cookie can be audited without its banner by passing that cookie in `cookies`.
- The content of an iframe on the same host as `url` is audited with the page.
- For an iframe on another host, only the `iframe` element itself is audited (e.g. its title), not its content. Both reports show the number of these iframes, including when it is 0.
- A violation inside the content of a third-party iframe never appears as a violation and never fails the build.

### Starting and reaching the site
- The audit starts only once `url` responds, with or without `start-command`. Any HTTP status below 500 counts as a response.
- If `url` does not respond within `wait-timeout` seconds, the build fails. With `start-command`, it shows the last lines of the server output.
- If the process started by `start-command` exits before `url` responds, the build fails immediately and shows the last lines of its output. A command that detaches its server and exits (e.g. `docker compose up -d`) is not supported. Start such a server in an earlier step and leave `start-command` empty.
- The process started by `start-command` is always stopped at the end of the audit, including when the build fails.
- With `cookies`, the cookies are sent with every request to the host of `url`, including the sitemap, and never to another host.
- The values of 8 characters or more passed in `cookies` never appear in the logs or the reports, including inside HTML extracts and URLs: they are replaced by `***`. Shorter values (e.g. `true`) are not masked, because masking them would make the reports unreadable.
- When a value passed in `cookies` is shorter than 8 characters, the logs show a warning naming the cookie (never its value) and saying that this value is not masked in the reports.

### Rules checked
- By default (`wcag-version: 2.1`, `wcag-level: AA`), the audit runs the rules tagged WCAG 2.0 A, 2.0 AA, 2.1 A and 2.1 AA, plus the rules tagged RGAA without any WCAG tag (currently `region`, `skip-link` and `table-duplicate-name`), and no others.
- The rules tagged RGAA without any WCAG tag run whatever the values of `wcag-version` and `wcag-level`, and `fail-on` applies to them as to any other rule. Other axe best-practice rules never run.
- A rule tagged RGAA that has a WCAG tag follows `wcag-version` and `wcag-level` like any other rule: when its only WCAG tag is level AAA, or a later version than `wcag-version`, it does not run.
- Rules that axe marks as experimental never run, even when they are tagged WCAG or RGAA (e.g. `focus-order-semantics`, `td-has-header`).
- With `wcag-version: 2.2` and `wcag-level: AA`, the `target-size` rule runs, although axe disables it by default. The other rules that axe disables by default stay disabled.
- Results that axe cannot decide ("needs review") are not reported. The action's documentation says so.

### RGAA themes and tests
- The theme of a rule is the first number of its axe RGAA tag: `RGAA-1.1.2` belongs to theme 1.
- The number in an axe RGAA tag is an RGAA test, not a criterion: `RGAA-1.1.2` is test 1.1.2, which belongs to criterion 1.1. Both reports show these tests as "according to axe" (e.g. "RGAA test 1.1.2, according to axe").
- A rule tagged with several themes appears once, under the lowest theme number, with a mention of the others. The counts per theme therefore add up to the total.
- Both reports name the RGAA version used (RGAA 4) and the axe version.

### Human-readable report
- The first line sums up the results: number of pages audited, number of violations, number of blocking violations.
- The conformance warning appears above the results, including when the audit is clean.
- A clean audit says that no violation was detected automatically, without suggesting the site is accessible (e.g. "No automatically detectable violation.").
- Violations are grouped by RGAA theme, in numerical order (1, 2… 13). A rule that matches no theme is listed in a separate group, never dropped.
- Themes without any detected violation are listed together on one line, which says they must be checked manually (e.g. "No violation detected automatically in themes 2, 4, 5. To be checked manually.").
- Within a theme, each rule has one entry with its impact, its RGAA tests and a link to its documentation. Blocking violations are visibly marked.
- Each entry has a collapsible block listing the elements by CSS selector, with the pages where each one occurs. The same selector on several pages (e.g. in a shared header) is listed once, with all its pages. The totals still count one violation per page.
- Pages that could not be audited are listed with their reason; when there are none, the report says so (e.g. "Pages that could not be audited: 0").
- The number of pages left out because of `max-pages` is shown, including when it is 0.
- With `summary-language: fr`, every heading, label and the warning are in French. The rule messages that come from axe stay in English.
- The summary follows `summary-language`, including when it shows an error before the audit. When `summary-language` itself is invalid, the summary is in English.
- GitHub does not display a summary larger than 1 MiB. In that case, the JSON report is still complete and the build result does not change.

### Report for scripts and agents
- The report is valid JSON, and its counts match the human-readable report.
- The report is always in English, whatever the value of `summary-language`. So are the logs, including the error messages written to them.
- The version of the report format is always present.
- Totals are always present, including when they are 0.
- Each violation contains its rule, impact, documentation link, RGAA theme, RGAA tests, WCAG success criteria, page, CSS selector, HTML extract and whether it blocks the build. A rule with no RGAA theme or no WCAG criterion has an empty value, not a missing one.
- A violation that occurs on several pages has one entry per page.
- The HTML extract is at most 300 characters long; when it is cut, a visible mark shows it.
- Pages that could not be audited are listed with their reason; when there are none, the list is empty, not missing.
- Once the audit has started, the report is available as an artifact of the run, including when the build fails.
- The artifact is named after `artifact-name`. When that name is already used in the run, the build fails with a message naming the input. The artifact is kept for the duration set in the repository.

### Action outputs
- The number of violations, of blocking violations and of pages that could not be audited match both reports.
- The outputs are set once the audit has started, including when the build fails.

## Distribution
- The action is a composite action. It runs its source code with Node, with no build step and no committed bundle.
- It installs its dependencies and Chromium during the run, and caches them.
- It uses the Node version available in the job and never changes it, so that `start-command` is not affected. The minimum is Node 22.18.0. With an older version, the build fails with a message giving the minimum version.
- The minimum Node version is only raised in a major release, so that a workflow using `v1` keeps working.
- It runs on Linux runners only. On another system, the build fails with a clear message.
- Each version of the action pins an exact axe version, so results only change when the action is updated. The minimum is axe 4.11, the first version with RGAA tags.
- Releases follow semantic versioning, with exact tags (e.g. `v1.2.0`) and a moving `v1` tag. An axe update is a minor release, announced in the release notes because it can change the results.

## Edge cases
The known edge cases are described in the acceptance criteria. A new one is added there when it is found.

## Out of scope
- Certifying RGAA or WCAG conformance, producing an accessibility statement ("déclaration d'accessibilité") or a conformance rate.
- Manual checks: keyboard navigation, focus order, screen reader output, relevance of text alternatives.
- Interactions and states: the audit sees each page as loaded. It does not click, open menus or dialogs, submit forms, or scroll to load more content.
- Signing in through a login form: only a cookie can give access to a protected site.
- Fixing violations: the action reports them; fixing is a separate step, by a person or an agent.
- Non-HTML content: PDF and office documents, video and audio content, native mobile apps.
- Building or deploying the site: the action audits a site that is built, or already running.
- Browsers other than Chromium.
- macOS and Windows runners.
- Performance and SEO checks.
- Sustainable design checks: they belong to a sibling project that reuses the same report principle (human-readable summary + JSON for scripts and agents).

## Later versions
These decisions are made, but postponed. Each one says what version 1 does instead.

- **Results to review.** The results that axe cannot decide ("needs review") are listed in a separate section of both reports, outside the number of violations, and never fail the build. In version 1, they are not reported.
- **RGAA 5.** The report moves to RGAA 5 once axe provides RGAA 5 tags. In version 1, it uses RGAA 4.
- **Disabling rules.** A `disable-rules` input takes one `rule-id: reason` per line, to handle false positives across the whole site. The reason is required: an unknown rule or a missing reason is an invalid input. Both reports list the disabled rules and their reasons. In version 1, no rule can be disabled.
- **Baseline.** Runs are compared over time, and the build fails only on new violations. In version 1, every violation counts; a site that already has violations can start with `fail-on: none`.
- **Excluding pages.** An `exclude-paths` input takes one URL pattern per line (e.g. `/blog/page/*`). It applies to the pages of the sitemap, before `max-pages`, and not to `paths`. Both reports show the number of excluded pages. When every page is excluded, the build fails with a message. In version 1, use `paths` to choose the pages.
- **Viewport.** A `viewport` input (default `1280x720`) sets one screen size per audit, shown in both reports. To cover desktop and mobile, run the action twice. In version 1, the viewport is always 1280x720.
- **Color scheme.** A `color-scheme` input (`light` by default, or `dark`) sets one color scheme per audit, shown in both reports. To cover both, run the action twice. In version 1, the color scheme is always light.
- **Browser language.** A `locale` input (default `en-US`, e.g. `fr-FR`) sets the language announced by the browser, independently of `summary-language`. In version 1, it is always `en-US`.
- **Page timeout.** A `page-timeout` input sets the time allowed for a page to load, in seconds (default `30`). In version 1, it is always 30 seconds.
- **Second attempt.** A page is tried once more after a timeout, a 5xx error, a network failure or a browser crash, but not after a 4xx error such as a 404. Both reports mention a page that succeeded on the second attempt. In version 1, a page is tried once.
- **Large summaries.** When the summary would exceed GitHub's limit of 1 MiB, it lists fewer elements per rule, with "and N more in the JSON report". The totals, the warning, the pages that could not be audited and every rule are kept. In version 1, GitHub does not display a summary that is too large.
- **axe messages in French.** With `summary-language: fr`, the summary uses axe's French locale, and English for any message that is not translated. In version 1, axe messages are always in English.
- **Results on the pull request.** An option, off by default, posts the results as a comment on the pull request. An annotation was ruled out: it is meant to point to a line of code, which the audit does not know. In version 1, the results are shown by the check status and the summary of the run.
  - Each audit has one short comment, updated on every push. It contains the totals, the blocking rules and a link to the summary of the run.
  - Without write permission (the default for pull requests from forks), no comment is posted, the logs say so, and the build result does not change.
  - The documentation advises against using `pull_request_target` to get around the fork limit: `start-command` would run the code of the pull request with access to the secrets.
- **GitHub Marketplace.** The action is published on the Marketplace. In version 1, it is used directly from its repository.

## Open questions
None.
