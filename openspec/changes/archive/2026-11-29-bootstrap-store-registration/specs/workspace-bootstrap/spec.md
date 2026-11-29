## MODIFIED Requirements

### Requirement: Store registration
`bootstrap.sh` SHALL register `repos/specs` as the OpenSpec store named by its own metadata (`repos/specs/.openspec-store/store.yaml`, id `ai-os`). When that id is registered at another path, bootstrap SHALL move the registration to `repos/specs`. It SHALL NOT set a global `defaultStore`, and SHALL remove one that names this store. The workspace and every service repo SHALL carry `openspec/config.yaml` with `store: ai-os`.

#### Scenario: OpenSpec from the workspace
- **WHEN** `openspec list` runs in `~/ai-os` after bootstrap
- **THEN** it reports `Using OpenSpec root: ai-os (<path>/repos/specs)`

#### Scenario: Stale registration
- **WHEN** `ai-os` is registered at a path other than `repos/specs` (after resolving symlinks)
- **THEN** bootstrap unregisters it and registers `repos/specs` under the same id

#### Scenario: Matching registration
- **WHEN** `ai-os` is already registered at `repos/specs`, directly or through a symlink
- **THEN** bootstrap leaves the registration unchanged

#### Scenario: Default store from an older bootstrap
- **WHEN** the global `defaultStore` is `ai-os`
- **THEN** bootstrap removes it, and `openspec list` in a directory without its own `openspec/` no longer resolves to the product store

#### Scenario: Someone else's default store
- **WHEN** the global `defaultStore` names a different store
- **THEN** bootstrap leaves it unchanged
