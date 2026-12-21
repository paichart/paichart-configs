# Block the addresses a threat report approved for containment, at the edge switch

One leg, one switch. The containment list comes from an edge threat triage report: a person read the report's containment
candidates and approved two of them. This program turns that approved list into a reviewed change package. The two addresses
below are documentation addresses standing in for the report's list.

## What must happen

On ceos1, traffic that arrives on `Ethernet3` (description `PARTNER-UPLINK`, the internet-facing port) from `192.0.2.45/32`
or `198.51.100.23/32` is denied and logged. All other traffic arriving on `Ethernet3` passes as it does today. The access list the
change adds carries the remark `CONTAIN-2026-12` as its first line.

Nothing else changes on ceos1: the `Ethernet1` link to ceos2 and its eBGP session, every route, the loopbacks, the HTTP API and
SNMP stay as they are. ceos2 is not changed and is not read. Anything on the switch that this change does not touch is left as
it is; the leg corrects nothing outside this change.

## Why this is a program with one leg

One switch gets one rule and no value passes between legs, so one leg is enough. It runs as a program so that the plan and the
change package each pass a gate and the integration review checks the package against this file. The containment list is
typed into this file by the person who approved it; no leg reads the threat report.

## Approval gates

| gate | approves | runs after | blocks | approver |
|---|---|---|---|---|
| program plan | the plan, the leg type and the interface contract | the Program Architect | Pipeline 1 | Plan Approver, plan.approver@example.com |
| containment change | the change package for ceos1 | Pipeline 1 producing its change package | program completion only, not Pipeline 1's own work | Security Approver, security.approver@example.com |

The package is applied by a person after the containment change gate. This run applies nothing.

## Pipeline 1 objective — containment rule on ceos1 (network-provisioning, change)

Pipeline 1 changes ceos1 only, from the sources its Device sources block declares, and applies these rules:

- Pipeline 1 binds an access list named `CONTAIN-EDGE` inbound on `Ethernet3`. Its lines, in order: the remark `CONTAIN-2026-12`,
  deny with logging all traffic from `192.0.2.45/32`, deny with logging all traffic from `198.51.100.23/32`, then permit all
  other traffic.
- If an access list is already applied inbound on `Ethernet3`, Pipeline 1 does not replace it: it states the existing list and
  stops with the change unmade, for a person to decide.
- The two addresses are taken from this file. Pipeline 1 cannot confirm from configuration that traffic from them arrives on
  `Ethernet3`; it goes ahead, and states that the list was taken from this file, not observed.
- Pipeline 1 adds no route, no BGP setting and no other access list.

The leg's task description carries this `## Device sources` block exactly:

```
## Device sources
ceos1: git-file — service github-service ; paichart/paichart-configs/network/base/ceos1-startup.cfg
ceos1: device-read — service https://raw.githubusercontent.com/paichart/paichart/main/descriptors/ceos-lab-readonly-descriptor.json
```

## Node C — integration review (facts only)

Check numbering is FIXED and referenced by number elsewhere. A new requirement APPENDS (4, 5, …).

1. ceos1 gets an access list `CONTAIN-EDGE` bound inbound on `Ethernet3` whose lines are, in order: the remark
   `CONTAIN-2026-12`, deny with logging from `192.0.2.45/32`, deny with logging from `198.51.100.23/32`, permit all other
   traffic.
2. The package adds no other access list, remark or binding.
3. Pipeline 1 makes no change on ceos1 beyond that access list and its binding, and changes nothing on ceos2.

## Validation shape

Governed by each leg's own active protocol, not by this file. This document does not restate, weaken or override a
protocol clause.

## Connection surfaces

Pipeline 1 reads the switch's configuration file through the platform's Git file source, and reaches the running switch only
through a self-provisioned read-only MCP service named by the descriptor URL in `topology.json` `readOnlyServices`.
`topology.json` declares no endpoint, category or tools of its own.
