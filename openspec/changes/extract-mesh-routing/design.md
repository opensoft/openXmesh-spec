# Design

## Context

The public pilot examples exercise two modes and four address types.
An address names a binding. It cannot authenticate its caller.

## Goals / Non-Goals

Support reproducible local routing with no parent or sibling at runtime.
Leave authentication, approval, scheduling, execution, durable delivery,
live transports and policy with their existing owners.

## Decisions

1. Bundle only the synthetic read-only and durable profiles with their
   schemas and inventories. Record upstream bytes and changes. These
   are executable examples, not a new shared contract distribution.
2. Accept credentials only through the host's prior authentication.
   The host supplies the resulting caller context, current observations,
   permitted operations and field rights, separately from the wire.
   Resolve one exact request in that caller's inventory. Never follow a
   caller-supplied URL or import a receiver by name.
3. Pass an immutable reference to an injected local receiver. Map its
   result using the selected binding. Send evidence only on an authorized
   evidence read and only for the addressed subject. A receipt carries
   no power to act. Deliver a decision packet through a separate parked
   path that cannot approve it.
4. Suppress retries within one router instance. Recheck scope on every
   attempt and retain only a receipt, never the receiver's evidence.
   Keep ambiguous failures reserved so callers cannot retry an effect
   on a lost response. Bound the ledger and fail closed at capacity.

## Risks / Trade-offs

- A stopped process loses replay history. A downstream effect requires
  the owner's own idempotency and authorization checks.
- A reference snapshot can drift. Compare bytes and behavior in the
  consuming assembly before pinning. Roll back the assembly gitlink
  and manifest together if parity fails.
