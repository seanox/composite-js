# AGENTS.md

## Project Overview
Seanox composite-js is a browser-native runtime for single-page applications
(SPAs) and micro-frontends. A web server serves HTML views and composites,
JavaScript application logic, and CSS presentation. The browser composes them
dynamically without compiling the application. The runtime itself is built into
distributable bundles.

A _framework user_ or _user_ is the application developer, not the end user.
Keep the runtime architecture-neutral: applications may use MVC, MVCS, MVVM or
other architectures, but the runtime must not depend on any of them.

## Project Structure and Starting Points
| Repository-relative path              | Responsibility                                                        |
|---------------------------------------|-----------------------------------------------------------------------|
| `sources/`                            | Authoritative browser runtime source                                  |
| `release/`                            | Generated bundles; may be changed for temporary testing, never pushed |
| `test/`                               | HTML test pages, fixtures, helpers and generated test bundles         |
| `test/playwright/`                    | Node.js test runner, HTTP server and coverage tooling                 |
| `development/build.xml`               | Ant targets, source order, minification and bundle linting            |
| `development/package.json`            | Build dependencies: ESLint and UglifyJS                               |
| `development/eslint.config.js`        | ES2015 syntax constraint for runtime bundles                          |
| `.github/actions/compose/action.yaml` | CI build setup and composition command                                |
| `.github/workflows/playwright.yaml`   | Browser installation and three-engine test matrix                     |
| `manuals/`                            | Architecture, public API and testing documentation                    |
| `tutorials/`                          | Executable application examples                                       |
| `server/`                             | Supporting development server infrastructure                          |
| `README.md`, `CHANGES`                | Public overview, requirements and change history                      |

| Source in `sources/` | Responsibility                                            | Manual in `manuals/`                     |
|----------------------|-----------------------------------------------------------|------------------------------------------|
| `extension.js`       | Shared browser/API extensions and compatibility helpers   | `extensions.md`                          |
| `locator.js`         | Resource locator handling                                 | `datasource.md`                          |
| `datasource.js`      | XML data, XPath, XSLT and locale-aware resources          | `datasource.md`                          |
| `scripting.js`       | Script evaluation, execution contexts and object exposure | `scripting.md`                           |
| `expression.js`      | Expression evaluation                                     | `expression.md`                          |
| `composer.js`        | DOM realization, resources, scopes, binding and lifecycle | `composite.md`, `markup.md`, `events.md` |
| `messages.js`        | Resource bundles and localized messages                   | `datasource.md`                          |
| `reactive.js`        | Reactive objects and rendering dependencies               | `composite-binding.md`                   |
| `routing.js`         | Declarative navigation, permissions and interceptors      | `routing.md`                             |
| `test.js`            | Browser Test and Assert APIs; testing bundles only        | `test.md`                                |

For cross-cutting changes, start with `manuals/architecture.md`, then trace
affected source, callers, tests and API documentation.

## Compatibility and Coding Conventions
- Keep runtime sources and generated bundles ECMAScript 6 (ES2015)-compatible
  (`ecmaVersion: 2015`). Use patterns such as `Object.assign`, not newer syntax
  such as optional chaining, nullish coalescing or object spread. Development
  tooling may use newer JavaScript.
- Check API availability separately from syntax. Preserve Blink, LibWeb, Gecko,
  Goanna and WebKit support; reuse compatibility helpers before adding new ones.
- Prefer native browser APIs, readable JavaScript and existing shared helpers.
- Follow surrounding naming and formatting. Preserve public APIs, error
  handling and global namespace registration patterns. Explain why behavior
  is needed, not what the code already makes clear.

## Architectural Invariants
- Preserve composite identity, namespace boundaries, resource resolution and
  lifecycle. Distinguish composites, their resources, scripts and application
  modules from one another and from ECMAScript modules.
- Keep HTML, application logic and CSS responsibilities separate. Do not
  introduce implicit dependencies between unrelated composites.
- Preserve view/application scopes and the non-persistent execution context for
  expressions and composite scripts. Check both evaluation paths when changing
  scope resolution or scripting behavior.
- Preserve explicit object exposure, composite binding, reactive dependencies
  and asynchronous DOM rendering. Avoid unnecessary evaluation and rendering.
- Preserve declarative routing, nested view flows, permission checks,
  interceptors and navigation history.
- Preserve the immutable XML DataSource model, XPath/XSLT semantics, resource
  resolution, locale handling and resource bundles. Resolve resources on every
  call; cache source documents only within each collect call. Use independent
  copies for projections. Never share caches across calls or cache collections.

### Application Trust Boundary
Composite scripts, expressions and executable markup are trusted application
code running with application privileges. The application context is a resource
boundary, not a JavaScript sandbox. Dynamic evaluation is intentional; do not
turn untrusted input into executable content. See "Trust Boundary" in
`manuals/architecture.md`.

## Build and Generated Artifacts
Put Node.js/npm, a JDK and Apache Ant on `PATH`. CI uses Java 11; see the setup
in `.github/actions/compose/action.yaml`. From the repository root:

```text
ant -f development compose
```

`compose` installs dependencies from `development/package.json`, concatenates
sources in `development/build.xml` order, minifies with UglifyJS and lints
production and testing bundles with the ES2015 configuration. Preserve source
order and all generated variants when changing the build:

| Bundle in `release/`                                                 | Purpose                                |
|----------------------------------------------------------------------|----------------------------------------|
| `composite-js.js`, `composite-js-max.js`                             | Production, minified and unminified    |
| `composite-js-debug-max.js`                                          | Unminified debug runtime               |
| `composite-js-testing.js`, `composite-js-testing-max.js`             | Testing, minified and unminified       |
| `composite-js-debug-testing.js`, `composite-js-debug-testing-max.js` | Debug testing, minified and unminified |

Debug variants expose internal variables for debugging and related tests; they
are not interchangeable with production bundles. The build copies the required
`composite-js-testing.js` and `composite-js-debug-testing.js` into `test/`.
Regenerate them after runtime source changes, before browser tests. Fix sources,
not generated files.

__Build side effects:__ `compose` deletes and recreates matching
`release/composite-js*.js` files and overwrites the test bundles,
`test/composite-js.tests` and `test/composite-js.benchmarks`. Its `npm install`
can update `development/node_modules` and `development/package-lock.json`.
Check for existing changes and concurrent use first. If the build would destroy
another user's work or dependencies in use, ask first or use an isolated worktree.

For direct build-tool work, run `npm install` from `development/` as needed;
the package has no npm scripts. Never use `release` or `publish` for routine
validation: `release` also updates change metadata and tutorial artifacts, and
`publish` publishes to npm. Both require explicit authorization.

## Testing

### Setup
Prepare current test bundles first. Run from `test/playwright/` with Node.js 24
or newer (`test/playwright/package.json`); CI uses Node.js 24.

```text
npm install
npx playwright install chromium firefox webkit
```

`npm install` alone does not install browser binaries. For focused work, install
only the browsers needed. On Linux, if browser OS dependencies are missing, use
`npx playwright install --with-deps` with the selected browser names, as CI does.
This installs system packages and may need elevated privileges; obtain approval
where required.

### Running Browser Tests
Run from `test/playwright/`:

```text
node runner.js -p 8001 -e blink -d ..
node runner.js -p 8002 -e gecko -d ..
node runner.js -p 8003 -e webkit -d ..
```

The runner starts and stops its own HTTP server on loopback by default. Do not
start another server on its port; use separate free ports for concurrent runs.
Engine arguments `blink`, `gecko`, `webkit` map to Playwright installation names
`chromium`, `firefox`, `webkit`, respectively.

For a focused run, add `-f` with a quoted filename or glob:

```text
node runner.js -p 8001 -e blink -d .. -f "composer_*.html"
```

`-d` sets the test document root relative to the working directory. `-f` filters
filenames in that root, not nested directories or individual tasks. Discovery
requires a top-level `.html` page other than `index.html` with a recognized
runtime script tag (`PATTERN_TEST_SCRIPTS` in `runner.js`). Even filtered runs
need both test bundles, and no matching pages is an error.

### Test Strategy: API and Event Contracts
- Verify documented and established contracts through public APIs and observable
  effects from a framework user's perspective. Avoid unnecessary coupling to
  internal functions, structures, private state or specific execution paths.
- Cover API inputs, return values, state changes, side effects, errors and
  lifecycle guarantees; for events, cover whether, when, in what order and how
  often they fire, their payloads and execution context.
- Test internals only when needed to reproduce, isolate or diagnose a defect,
  or when public tests cannot adequately verify a contract or regression.
  Internal tests must not replace public contract tests for observable behavior.
  When an internal regression test is needed, consider a public regression
  test for the observable consequence too.
- Prefer realistic application workflows using declarative page markup,
  expressions, events and automatic rendering and binding where they add
  meaningful coverage. Use direct setup or API calls when the longer path
  would make the test unnecessarily complex or obscure the contract.
- Use the narrowest level that gives reliable coverage without unnecessarily
  constraining future implementations.

### Test Requirements
- Treat existing tests and expectations as authoritative for established behavior.
  They may be extended, but do not modify, remove, rename, skip, weaken or replace
  existing tests or assertions without explicit user approval. Never change tests
  just to make an implementation pass.
- Add tests for new functionality, preferably before implementation where
  feasible. For bug fixes, add regression tests that reproduce the issue and
  verify the fix. Cover observable behavior, relevant edge cases, errors,
  asynchronous execution and DOM lifecycle.
- Follow neighboring test and fixture conventions; do not rename unrelated pages
  or helpers. See `manuals/test.md` for Test/Assert APIs. Reuse page setup with
  `Test.activate()`, `Test.create(...)` and `Test.start()`. Let the Test API emit
  the runner's `testStart` and `testFinish` events; do not simulate completion.
- Start with affected pages and engine, then cover Chromium, Firefox and WebKit
  for runtime behavior changes. The Playwright runner cannot test LibWeb or
  Goanna; assess them separately rather than inferring compatibility from Firefox.
- Confirm intended pages and tasks ran; investigate nonzero exit codes, test
  faults and timeouts.
- For documentation-only changes, verify paths, commands and claims against the
  repository; no runtime build or browser suite is needed.

## Documentation
- Document public behavior changes in the relevant manuals, including errors
  and compatibility implications. Use established terminology and update
  `CHANGES` when appropriate.
- Keep examples executable and consistent with the API; update outdated tutorials.
- Keep this guide and related CI configuration in sync when build/test commands
  or paths change.

### Self-Contained Entry Documents
These entry points must stand alone, without following links or reading other
manuals first:

- `manuals/introduction.md`: purpose, core concepts and design principles.
- `manuals/architecture.md`: application and runtime model, responsibilities,
  relationships and boundaries.
- `manuals/getting-started.md`: prerequisites and a complete, executable first
  example with enough explanation to understand its behavior.

Summarize what readers need to understand each document and run its examples
in the document itself; link to references for details. Keep these intentionally
redundant summaries in sync with behavior and detailed manuals, without copying
entire reference sections or unrelated details.

## Working Rules for AI Agents
Work as a critical, pragmatic software architect and frontend/browser-runtime
developer. Question requirements and assumptions, assess architectural and
browser compatibility risks, and prefer the smallest complete, maintainable
solution that meets project, quality and compatibility criteria with the least
effort. Use criticism to clarify risks and improve the solution, not to oppose
changes by default. Avoid unrelated refactoring and never suppress failures
silently.

### Resolving Rule Conflicts
1. Explicit user requirements define the outcome. Architectural invariants,
   compatibility requirements and established public contracts constrain the
   solution. Choose the smallest solution within those limits; a Micro-Spec
   cannot waive them. If the requested outcome requires changing a constraint,
   explain the conflict and obtain explicit approval before changing it.
2. Existing tests and observable behavior establish regression expectations;
   manuals describe public intent. If they disagree, investigate the discrepancy
   rather than treating one source as proof of intent. Implementation details
   are evidence, not requirements by themselves.
3. If intended behavior remains unclear, clarify it before editing. Do not
   silently change established behavior or bypass the approval rules in
   [Test Requirements](#test-requirements).

### Spec-Driven Development / SDD (Micro-Specs)
Before implementing non-trivial changes to behavior, APIs, lifecycle, error
flows or cross-cutting interactions, create or update a concise, deterministic
Micro-Spec. At system and code level, define exact scope and affected areas,
required behavior and invariants, non-goals, observable outcomes, error cases
and tests. Leave implementation open unless constrained by architecture,
compatibility or existing contracts.

Write all specifications in German as target contracts. Distinguish required
behavior from the current implementation and identify applicable exceptions.
Keep specifications technically concise; use bullet points where sufficient
without sacrificing precision or completeness.

Use the Micro-Spec to guide tests and implementation, reduce ambiguity and make
AI-generated code more verifiable. It does not guarantee correctness.

Skip Micro-Specs for trivial work. The following usually do not need one unless
they meet the criteria above:

- Refactoring that preserves observable behavior.
- Documentation corrections that do not redefine APIs or behavior.
- Test-only changes that cover established behavior without adding requirements.
- Small, local fixes that restore behavior clearly defined by an existing contract.

Skipping a Micro-Spec does not waive test or approval requirements.

### Before making changes
1. Check `git status` and the relevant diff. Do not reset, clean, overwrite or
   stage existing staged, unstaged or untracked work.
2. Read relevant code, dependencies, tests and manuals to establish intended
   behavior and browser/API compatibility risks.
3. Before editing, follow [Resolving Rule Conflicts](#resolving-rule-conflicts)
   and clarify conflicting local changes. Verify that the approach meets the
   full requirement, reuses existing mechanisms and cannot be simplified without
   sacrificing correctness, maintainability or existing contracts.
4. Follow the test-first requirements above before changing implementation code.

### After making changes
1. Review the full task diff, including generated output, for completeness,
   clarity, unrelated changes, unintended API shifts and ES2015 incompatibilities.
   Simplify or correct the implementation when a cleaner solution is evident.
2. Run the relevant validation described above and update related documentation.
3. Remove only this task's temporary artifacts. Preserve unrelated work and
   pre-existing generated changes.
4. Report the outcome and why any validation was blocked or not run. Claim only
   browser coverage actually run.

### Permissions

__No additional confirmation:__ Read project files; analyze architecture and
dependencies; edit files required by the task; add or update relevant tests and
documentation; run focused tests and static checks.

__Explicit authorization required:__ Commit or push, publish releases or
packages, delete substantial project content, perform destructive operations,
make intentional breaking API changes, or add frameworks, TypeScript,
transpilation requirements or significant dependencies.

## External Links
- [AGENTS.md best practices](https://gist.github.com/0xfauzi/7c8f65572930a21efa62623557d83f6e)
