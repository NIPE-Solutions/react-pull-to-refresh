# Changelog

All notable changes follow Keep a Changelog.

## [Unreleased]

## [1.0.2] - 2026-12-09

### Fixed

- Update the demo dependencies so contributors can install the full repository with strict engine checks on Node.js 24 and 26.
- Update React and React DOM together to keep the demo and browser tests on matching patch versions.
- Update the locked lint and test dependencies to resolve npm audit findings in contributor installs.

## [1.0.1] - 2026-12-07

### Fixed

- Allow Node.js 26 to install the package with strict engine checks and verify React 18 and 19 consumers on Node.js 24 and 26.

## [1.0.0] - 2026-09-29

### Added

- Verify packed ESM, CommonJS, TypeScript, CSS, and server-rendering contracts in isolated React 18 and React 19 consumers.
- Publish through a protected workflow that checks the exact tarball and SHA-512 manifest before npm provenance publishing.

### Changed

- Promote the established compound API and gesture lifecycle to the stable release channel.
- Run release policy checks alongside the existing unit, API, size, package, website, and three-engine browser suites.

## [0.1.0-alpha.1] - 2026-09-06

### Fixed

- Keep short website demos local with explicit scroll owners, including when the page is scrolled.

- Correct directional touch-action to pan-down and preserve pinch zoom.
- Add session-scoped touch compatibility handling with shared gesture mechanics.
- Ignore bubbled child capture loss when capture transfers to Root.
- Remove unintended root overflow and overscroll containment; preserve sticky and Window scrolling.
- Resolve actual scrollability and nested gesture-origin consumers at gesture start and claim.
- Keep explicit delayed refs unresolved until available.
- Validate finite positive thresholds and scale small-threshold hysteresis.
- Cap refresh hold by threshold and released distance.
- Settle rejected/thrown application refreshes without logging consumer errors.
- Protect editing controls; support data-pull-to-refresh-ignore surfaces.
- Expand browser regressions, touch evidence, fixtures, architecture and physical-device QA documentation.

### Changed

- Delayed pointer capture until downward intent and the scroll boundary are
  confirmed.
- Added live pull metrics, lifecycle stress controls, browser guidance, and
  published-package integration proofs to the documentation site.
- Documented explicit pointer ownership for Pull to Refresh inside a draggable
  bottom sheet.

## [0.1.0-alpha.0] - 2026-09-05

### Added

- Compound API with customizable indicator and content.
- Scroll arbitration, resistance, threshold hysteresis, and async lifecycle.
- ESM, CommonJS, TypeScript, and CSS package exports.
- Documentation site, browser guidance, package checks, and QA matrix.
