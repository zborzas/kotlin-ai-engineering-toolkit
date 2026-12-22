# Proposed Git commit plan

Status: proposed
Repository / branch / revision:
Approved scope / repository policy:

| Order | Commit subject | Purpose | Exact files / paths | Verification / dependency |
| --- | --- | --- | --- | --- |
| [n] | [subject] | [coherent change] | [reviewed paths] | [actual checks] |

Exclude unrelated user changes, generated build output, local settings and secrets. Check whether configuration is approved for version control.

Keep tightly coupled changes together. Do not create intermediate broken snapshots when avoidable. Inspect the staged diff and staged paths before each authorized commit. Do not stage or commit without approval.
