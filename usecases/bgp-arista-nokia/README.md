# bgp-arista-nokia: one Arista and two Nokia switches exchange loopbacks over BGP

**Domains:** network · **Features:** `held-edit` `program-gate` `git-only` · two vendors in one change

One change leg sets up eBGP between an Arista switch and two Nokia switches, as edits to their configuration files in this
repository: `srl1 (AS 65021) — ceos1 (AS 65020) — srl2 (AS 65022)`. Before the change no switch reaches another's loopback; after
it, each one does.

**Prepared, not yet released.** It is the first use case with a second vendor: no pAIchart run has written Nokia SR Linux
configuration yet.

**The catch it is built around.** SR Linux refuses every eBGP route, in both directions, until a policy allows it; Arista EOS does
not. With the sessions alone, both sides show BGP as established and no ping gets through. Seen in the lab on 2026-12-28.

**Git only.** There is no `git-live/` variant yet: pAIchart has no read-only service for SR Linux.

## Before you launch

- **Approvers are placeholders.** Replace each `…@example.com` approver with a person on your project's team list.
- You need only the pAIchart GitHub file source pinned to this repository (or your fork).

## What a successful run looks like

- One change leg with three Git file sources and no device service.
- Its package edits `network/bgp-arista-nokia/{ceos1,srl1,srl2}-startup.cfg`, each in its own vendor's syntax, with a rollback and
  the checks to run after applying.
- The integration review approves checks 1–5. You apply the package: ceos1, then srl1, then srl2.

## Try it on a lab

The three files start a [containerlab](https://containerlab.dev) lab: kinds `arista_ceos` (image from Arista, free account) and
`nokia_srlinux` (`ghcr.io/nokia/srlinux:26.7.2`, public), cabled `ceos1:eth1`–`srl1:e1-1` and `ceos1:eth2`–`srl2:e1-1`.
