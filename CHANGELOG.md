# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
While the major version is `0`, a minor release may break the API.

## [Unreleased]

## [0.3.1] - 2026-12-11

### Changed

- Requires `github.com/justusperillieux/concurrency` v0.4.0 and
  `github.com/justusperillieux/lifecycle` v0.2.1.

## [0.3.0] - 2026-12-11

### Added

- `Manager.Forget` releases an idle key's generation record when a resource
  is retired.

## [0.2.0] - 2026-12-11

### Changed

- The module path is now `github.com/justusperillieux/reconciliation`. Update imports
  from `github.com/justusschock/reconciliation`.
- Requires `github.com/justusperillieux/concurrency` v0.2.0 and `github.com/justusperillieux/lifecycle` v0.2.0, their first releases at the new path.

## [0.1.0] - 2026-10-18

First public release.

### Added

- Action graphs: `Plan[A]` actions declare dependencies; `ValidatePlan`
  and `Ordered` reject invalid graphs and produce a stable topological
  order.
- `Engine[S, O, A, U]` (`NewEngine`): observes, plans, validates the whole
  plan before mutating, applies through a domain `Adapter`, and verifies
  with a fresh observation.
- Classified retries: errors wrapped with `Transient` or `Conflict` are
  retried with capped, optionally jittered exponential backoff per
  `Policy`; `Permanent` and unclassified errors are not.
- Dependency-safe rollback of completed reversible actions in reverse
  order, under a bounded cleanup deadline.
- `Manager[S, O]` (`NewManager`): one call per key at a time, a bound on
  active keys, generation coalescing and supersession (`ErrSuperseded`),
  delayed requeues and graceful shutdown.
- Pluggable time sources: `Clock` with `WithClock` and `ManagerClock` with
  `WithManagerClock`.
- Non-blocking status events through `WithStatusSink`,
  `WithManagerStatusSink` and `EventStream`, with `StatusDropped` for
  lagging subscribers.
- Package `handoff`: `NewExporter` and `NewAdopter` move pending desired
  state and absolute retry deadlines between processes as
  integrity-checked `lifecycle` artifacts.
- Requirements and architecture decision records under `docs/`.

Requires Go 1.25 or newer.

[Unreleased]: https://github.com/justusperillieux/reconciliation/compare/v0.3.1...HEAD
[0.3.1]: https://github.com/justusperillieux/reconciliation/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/justusperillieux/reconciliation/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/justusperillieux/reconciliation/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/justusperillieux/reconciliation/releases/tag/v0.1.0
