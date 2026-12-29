# bgp-arista-nokia: one Arista and two Nokia switches exchange loopbacks over BGP

**Domains:** network · **Features:** `held-edit` `program-gate` `git-only` · two vendors in one change

One change leg sets up eBGP between an Arista switch and two Nokia switches, as edits to their configuration files in this
repository: `srl1 (AS 65021) — ceos1 (AS 65020) — srl2 (AS 65022)`. Before the change no switch reaches another's loopback; after
it, each one does.

**Released:** 2026-12-29 — the leg and the integration review approved, on the first run. It is the first use case with a second
vendor, and the first Nokia SR Linux configuration a pAIchart run has written.

**Applied to a lab the same day, exactly as written.** Both sessions established, all six loopback pings (each switch to the other
two) went from no reply to no loss, and nothing outside the package's own lines changed on the Nokia switches.

**Two flaws the reviewers did not catch,** both in the instructions, neither in the configuration:
- Two of the sixteen checks use `show network-instance default route-table ipv4-unicast summary`, which SR Linux 26.7.2 refuses. The
  run read files only, so it had no device to try a command on. `info from state network-instance default route-table ipv4-unicast`
  shows the same routes.
- The package applied ceos1 last; the spec said first. It made no difference here. The spec now states the order as a rule for the leg
  and as integration check 6. The released run used the revision before that (commit `9f200b4`).

**The catch it is built around.** SR Linux refuses every eBGP route, in both directions, until a policy allows it; Arista EOS does
not. With the sessions alone, both sides show BGP as established and no ping gets through. Seen in the lab on 2026-12-28. The spec asks
for explicit policy on every switch, and the package had it, in both directions.

**Git only.** There is no `git-live/` variant yet: pAIchart has no read-only service for SR Linux.

## Before you launch

- **Approvers are placeholders.** Replace each `…@example.com` approver with a person on your project's team list.
- You need only the pAIchart GitHub file source pinned to this repository (or your fork).

## What a successful run looks like

- One change leg with three Git file sources and no device service.
- Its package edits `network/bgp-arista-nokia/{ceos1,srl1,srl2}-startup.cfg`, each in its own vendor's syntax, with a rollback and
  the checks to run after applying.
- The integration review approves checks 1–6. You apply the package: ceos1, then srl1, then srl2.

## Try it on a lab

The three files start a [containerlab](https://containerlab.dev) lab: kinds `arista_ceos` (image from Arista, free account) and
`nokia_srlinux` (`ghcr.io/nokia/srlinux:26.7.2`, public), cabled `ceos1:eth1`–`srl1:e1-1` and `ceos1:eth2`–`srl2:e1-1`.
