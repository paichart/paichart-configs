# bgp-three-vendors: Arista, Nokia and FRR exchange loopbacks over BGP

**Domains:** network · **Features:** `held-edit` `program-gate` `git-only` · three vendors in one change

One change leg sets up eBGP between an Arista switch, a Nokia SR Linux switch and an FRR router, as edits to their configuration files in
this repository: `srl1 (AS 65031) — ceos1 (AS 65030) — frr1 (AS 65032)`. Before the change no device reaches another's loopback; after
it, each one does.

**Prepared, not yet released.** No pAIchart run has written FRR configuration yet. The two-vendor version,
[`bgp-arista-nokia`](../bgp-arista-nokia/), is released.

**Git only.** There is no `git-live/` variant yet: pAIchart has no read-only service for SR Linux or FRR.

## Before you launch

- **Approvers are placeholders.** Replace each `…@example.com` approver with a person on your project's team list.
- You need only the pAIchart GitHub file source pinned to this repository (or your fork).

## What a successful run looks like

- One change leg with three Git file sources and no device service.
- Its package edits the three files in `network/bgp-three-vendors/`, each in its own vendor's syntax, with a rollback and the checks to
  run after applying.
- The integration review approves checks 1–6. You apply the package: ceos1, then srl1, then frr1.
