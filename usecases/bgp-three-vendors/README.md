# bgp-three-vendors: Arista, Nokia and FRR exchange loopbacks over BGP

**Domains:** network · **Features:** `held-edit` `program-gate` `git-only` · three vendors in one change

One change leg sets up eBGP between an Arista switch, a Nokia SR Linux switch and an FRR router, as edits to their configuration files in
this repository: `srl1 (AS 65031) — ceos1 (AS 65030) — frr1 (AS 65032)`. Before the change no device reaches another's loopback; after
it, each one does.

**Run once, on 2027-01-01: approved by both reviewers, then refused by the Nokia.** Arista EOS accepted the package as written, and FRR's
own test listed only added lines. SR Linux refused two lines: `export-policy` and `import-policy` take a list, `[ NAME ]`, and the package wrote
the bare name. The package had listed that form as untested and asked for `commit validate` first, which refused it before anything changed.
With those two lines corrected by hand, both sessions came up in the lab and every loopback ping worked.

The spec now states the bracket form. That revision has not been run yet. The run used commit `e420ba8`. The two-vendor version,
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
