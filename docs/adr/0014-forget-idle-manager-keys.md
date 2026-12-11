# ADR 0014: Explicit cleanup of idle manager keys

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-11 |
| Deciders | Justus Perillieux |
| Supersedes | — |
| Related | FR-RECON-11, FR-RECON-13, FR-RECON-21 |

## Context

The manager retains a key's latest generation after the last reconciliation.
Long-running services that remove or replace resources need to release that
state. Aging out an idle key automatically would also remove its stale
generation guard while the resource is still registered.

## Considered options

- Evict each key as soon as its work finishes. This bounds retained state
  but admits stale updates for resources that still exist.
- Let the caller explicitly forget an idle key when its generation sequence
  should end. The caller must know when the old source will stop submitting.

## Decision

Provide `Manager.Forget(Key) bool`. Under the same mutex used for admission,
delete a known key only when neither active nor pending work exists. A
scheduled retry is pending. A successful forget opens a fresh generation
sequence for that key. Callers retire the old submission source before
forgetting a resource whose key may be reused.

## Consequences

The map can release retired resources while keeping stale generation
checks for live resources. In-flight futures and schedule timers retain
their existing ownership.
