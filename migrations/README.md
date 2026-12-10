# self-hosted-ui-studio Migration Guide

This is a living guide: a Lucidworks release engineer adds one `## Migration from vX.Y.z to vX.Y.z`
section here, before publishing, whenever a release includes a breaking change (see the main
repository's README, "Prepare a shipment" checklist). Customers upgrading between two versions with
no section here can go straight to `helm upgrade` with no extra steps.

## Migration from vX.Y.z to vX.Y.z (template — not a real migration)

This section is a template showing the expected shape of a real entry, not an actual migration.
Copy it, fill in the real `Prerequisites`/`Manual steps`/`Verification`, and delete this line.

### Prerequisites

What must already be true before starting (e.g. a minimum starting version, a healthy database, a
maintenance window) — state it as a condition to check, not as narrative.

### Manual steps

The exact, ordered steps an operator runs — shell commands, config edits, or both — to move from the
old version to the new one. Note anything that cannot be undone.

### Verification

How an operator confirms the migration actually worked (a command to run and the output that means
success), separate from `helm upgrade` simply exiting 0.

---

No migrations have been required between any released versions yet.
