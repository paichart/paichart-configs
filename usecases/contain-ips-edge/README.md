# contain-ips-edge: block the addresses a threat report approved, at the edge switch

**Domains:** network · **Features:** `held-edit` `program-gate` · `git-only` or `live-read` · access change

One change leg binds an access list `CONTAIN-EDGE` inbound on the edge switch's internet-facing port (`ceos1` `Ethernet3`,
`PARTNER-UPLINK`): deny and log the two addresses on the containment list, permit everything else, with the remark `CONTAIN-2026-12`. The list stands for the
containment candidates of an edge threat triage report, approved by a person; the addresses here are documentation addresses
(`192.0.2.45`, `198.51.100.23`), not the report's real ones.

**Released:** `git-only/` 2026-12-21. The leg and the integration review approved: `CONTAIN-EDGE` (remark `CONTAIN-2026-12`, deny
and log `192.0.2.45` and `198.51.100.23`, permit the rest) bound inbound on ceos1 `Ethernet3`, nothing else changed, the two
addresses stated as taken from the spec, not observed. The run followed an edge threat triage in the same project whose report
suggested two addresses for containment; a person approved them, and the documentation addresses here stood in for them.

The package's stanza was loaded on the running ceos1 in a configuration session, shown as a diff and discarded: the switch
accepted the list and its binding on `Ethernet3`. On the lab's virtual switch (cEOS) the `log` option is accepted but not
enforced in the data plane ("logging not supported … ignored by hardware"); the deny itself applies. Not shown yet: traffic from
a listed address refused on a running switch (the package was not applied).

A person carries the approved list from the report into this program's spec. A program in which the report itself is the first
leg and hands its list to this leg is not built yet: a report pipeline has never run as a program leg.

`git-live/` has not run yet.

## Pick a variant

| | [`git-only/`](git-only/) | [`git-live/`](git-live/) |
|---|---|---|
| Reads | `network/base/ceos1-startup.cfg` in this repository | the same file, plus the running switch |
| You need | the pAIchart GitHub file source pinned to this repository | that, plus ceos1 running this file and a read-only device service |
| Limit | the package is designed against the committed file only; it says so | none beyond the spec |

## Before you launch

- **Approvers are placeholders.** Replace each `…@example.com` approver with a person on your project's team list.
- **The containment list is yours to set.** Replace the two documentation addresses with the list your report's reader
  approved, and the port with your own internet-facing interface.
- **git-live only:** point the Device sources line and `readOnlyServices` at your own read-only device service's descriptor.
- Launch as a `pov-program` task naming this variant's raw `topology.json` and `requirements.md` URLs, in a project that is
  not marked as a demo.

## What a successful run looks like

- One change leg on ceos1, with no change to ceos2.
- The package edits `network/base/ceos1-startup.cfg`: an access list `CONTAIN-EDGE` (deny and log each listed address, then
  permit all) bound inbound on `Ethernet3`, its first line the remark `CONTAIN-2026-12`, with a rollback and a statement that the
  list was taken from the spec, not observed.
- The integration review approves checks 1–3. You apply the package after the containment change gate.
