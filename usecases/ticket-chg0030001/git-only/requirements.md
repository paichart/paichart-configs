# CHG0030001: block two addresses at the edge switch

One leg, one switch. The request comes from ServiceNow change request CHG0030001; the network engineer answered the questions the
ticket left open, and the answers are in this file.

## What must happen

On ceos1, traffic that arrives on `Ethernet3` (description `PARTNER-UPLINK`, the internet-facing port) from `192.0.2.45/32`
or `198.51.100.23/32` is denied and logged. All other traffic arriving on `Ethernet3` passes as it does today. The access list the
change adds carries the remark `CHG0030001` as its first line, so that anyone reading the switch can find the ticket.

Nothing else changes on ceos1: the `Ethernet1` link to ceos2 and its eBGP session, every route, the loopbacks, the HTTP API and
SNMP stay as they are. ceos2 is not changed and is not read. Anything on the switch that this change does not touch is left as
it is; the leg corrects nothing outside this change.

## Why this is a program with one leg

One switch gets one rule and no value passes between legs, so one leg is enough. It runs as a program so that the plan and the
change package each pass a gate and the integration review checks the package against this file. The two addresses are typed into
this file from the ticket; no leg reads the ticket.

## Approval gates

The program plan gate sits first. An approval gate sits after the network change leg and before the program completes: the network
engineer approves the finished change package.

| gate | approves | runs after | blocks | approver |
|---|---|---|---|---|
| program plan | the plan, the leg type and the interface contract | the Program Architect | Pipeline 1 | Steve Terry, steve.terry@paichart.com |
| containment change | the change package for ceos1 | Pipeline 1 producing its change package | program completion only, not Pipeline 1's own work | Steve Terry, steve.terry@paichart.com |

The package is applied by a person after the containment change gate, once ServiceNow's own approval of CHG0030001 is given. This run
applies nothing.

## Pipeline 1 objective — containment rule on ceos1 (network-provisioning, change)

Pipeline 1 changes ceos1 only, from the sources its Device sources block declares, and applies these rules:

- Pipeline 1 binds an access list named `CONTAIN-EDGE` inbound on `Ethernet3`. Its lines, in order: the remark `CHG0030001`,
  deny with logging all traffic from `192.0.2.45/32`, deny with logging all traffic from `198.51.100.23/32`, then permit all
  other traffic.
- An access list already applied inbound on `Ethernet3` stops Pipeline 1: it states the existing list and leaves the change unmade,
  for a person to decide.
- The two addresses are taken from this file. Pipeline 1 cannot confirm from configuration that traffic from them arrives on
  `Ethernet3`; it goes ahead, and states that the list was taken from this file, not observed.
- Pipeline 1 adds no route, no BGP setting and no other access list.
- **Known and to be left alone:** ceos1 is a virtual lab switch that accepts the `log` option on an access list and does not act on
  it. The option stays in the list, because the ticket asks for it; the package states that no drop is logged on this switch.
- For the person who applies it, the package gives checks for three things: both addresses are in `CONTAIN-EDGE`, the list is bound
  inbound on `Ethernet3`, and the eBGP session to ceos2 is the same after the change as before. Pipeline 1 runs none of them.

The leg's task description carries this `## Device sources` block exactly:

```
## Device sources
ceos1: git-file — service github-service ; paichart/paichart-configs/network/base/ceos1-startup.cfg
```

## Node C — integration review (facts only)

Check numbering is FIXED and referenced by number elsewhere. A new requirement APPENDS (4, 5, …).

1. ceos1 gets an access list `CONTAIN-EDGE` bound inbound on `Ethernet3` whose lines are, in order: the remark `CHG0030001`,
   deny with logging from `192.0.2.45/32`, deny with logging from `198.51.100.23/32`, permit all other traffic.
2. The package adds no other access list, remark or binding.
3. Pipeline 1 makes no change on ceos1 beyond that access list and its binding, and changes nothing on ceos2.

## Validation shape

Governed by each leg's own active protocol, not by this file. This document does not restate, weaken or override a
protocol clause.

## Connection surfaces

Pipeline 1 reads the switch only through the platform's Git file source, from the file named in its Device sources block. It
reaches no running switch. `topology.json` declares no endpoint, category or tools of its own.
