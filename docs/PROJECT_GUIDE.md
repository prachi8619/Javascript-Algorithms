# Project guide

## Architecture

```mermaid
flowchart TD
  CONSUMER[Reader or importing program] --> MODULES[JavaScript ES modules]
  MODULES --> CATEGORIES[Topic directories: sorting, graphs, maths, data structures, etc.]
  TESTS[Jest tests colocated by topic] --> MODULES
  CI[GitHub Actions on push to master and pull requests] --> INSTALL[npm ci]
  INSTALL --> JEST[npm test]
  INSTALL --> STYLE[npm run style: Standard]
  JEST --> RESULT[Automated checks]
  STYLE --> RESULT
```

This is a source collection, not a single application. Algorithms and data structures are organized in topic folders and are generally imported and exercised individually. Jest tests are grouped beside implementations (with some categories using `test`, `tests`, or `Test` folders). The CI workflow runs dependency installation, Jest, and Standard style checks.

## Technology decisions

- Plain JavaScript using ECMAScript modules keeps examples directly inspectable and avoids a framework/runtime abstraction.
- The topic-based directory layout makes independent implementations easy to find and test.
- Jest is the unit test runner; Standard is the configured style checker.
- GitHub Actions runs CI on pushes to `master` and pull requests. The workflow currently selects Node.js 14 and uses `npm ci`.
- This repository is an educational source collection: there is no application server, build output, or configured package publishing target.

## Setup

Requirements: Node.js 14 (the CI version) and npm.

```sh
git clone https://github.com/prachi8619/Javascript-Algorithms.git
cd Javascript-Algorithms
npm ci
```

Run the whole test suite and style check:

```sh
npm test
npm run style
```

To run a focused Jest test, pass a filename/pattern after `--`, for example `npm test -- BinarySearch`. See `CONTRIBUTING.md` for file naming, ES module, test, and style conventions.

## Automated test coverage

Jest unit tests exist across many topic areas, and `.github/workflows/Ci.yml` runs `npm test` plus `npm run style` on pull requests and pushes to `master`. The repository does not configure a coverage reporter, coverage threshold, or coverage badge, so a numeric coverage percentage is not defined here. Test files are not present for every implementation; some manual-test files are also outside normal automated coverage. Add focused tests with new or changed algorithms and use `npm test -- --coverage` to generate an ad hoc local report if supported by the installed Jest configuration.

## Deployment

There is no application to deploy and no release/package-publishing workflow configured. Use the repository as source code or copy individual modules into a consuming project while respecting the repository license and each module's expectations. If a distributable npm package is desired, define a supported entry point, export/API policy, package contents, versioning, and release workflow first.

## Known limitations and future enhancements

- Automated test presence varies by topic; no enforced coverage target or generated CI coverage report is configured.
- The GitHub Actions workflow targets Node.js 14 and uses older action versions; update and validate the supported runtime and workflow before broader distribution.
- The repository has no unified public API or package entry point, so consumers need to locate and import individual modules.
- Future work can add tests for untested implementations, enable an appropriate coverage report/threshold, modernize CI/runtime support, and document stable import examples or a package API.
