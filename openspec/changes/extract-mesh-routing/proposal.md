# Extract communication and routing

## Why

[The component decision](https://github.com/opensoft/openXfactory/pull/1395)
assigns versioned message and evidence routing to xMesh. Today a local
integration needs the entire reference checkout to check a binding,
translate an outcome or select the evidence a recipient may see.

## What Changes

- Package the public headless routing checks, example inventories and
  field projection independently. Add an in-process adapter interface
  and exercise HTTP, RPC, adapter and scheduled addresses offline.
- Deliver reference-only messages to local receivers. Keep decisions
  parked until their owner acts. Keep the reference paths intact.

## Capabilities

### New Capabilities

- `mesh-routing` — deliver scoped references and return filtered evidence.

## Impact

The spec and code legs feed one openXmesh assembly. The parent can
qualify it against unchanged examples and an existing worker. No
network service, domain adoption, contract release or authority change.
