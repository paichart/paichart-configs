# Make an Arista switch, a Nokia switch and an FRR router exchange their loopbacks over BGP

One leg, three devices, three vendors. It is deliberately small.

## What must happen

ceos1 sits between srl1 and frr1. All three are cabled and addressed, and no routing protocol runs on any of them, so no switch
can reach another switch's router loopback. After this change each switch reaches the router loopback of the other two, from its
own router loopback, through external BGP (eBGP). Nothing else changes on any switch: interfaces, addresses, host names and
management access stay as they are. Anything on the switches that this change does not touch is left as it is; the leg corrects
nothing outside this change.

| switch | runs | AS number | router loopback | link to its neighbour |
|---|---|---|---|---|
| ceos1 | Arista EOS 4.32.2.1F | 65030 | `10.95.0.1/32` | Ethernet1 `10.0.31.1/30` to srl1, Ethernet2 `10.0.32.1/30` to frr1 |
| srl1 | Nokia SR Linux 26.7.2 | 65031 | `10.95.0.11/32` | ethernet-1/1 `10.0.31.2/30` to ceos1 |
| frr1 | FRRouting 10.7.1 | 65032 | `10.95.0.12/32` | eth1 `10.0.32.2/30` to ceos1 |

## Why this is one leg

A BGP session works only when both ends agree, and every value both ends need is stated here, so one leg writes all three devices
together.

## Approval gates

The plan gate sits first. After Pipeline 1 has produced its change package, a person loads the package into the containerlab lab, and the
lab test gate approves the result. Then one gate per vendor sits after the lab test gate, each with that vendor's specialist. All of
them sit before the program completes.

| gate | approves | runs after | blocks | approver |
|---|---|---|---|---|
| program plan | the plan, the leg type and the interface contract | the Program Architect | Pipeline 1 | Steve Terry, steve.terry@paichart.com |
| lab test | the recorded result of loading the package into the lab: what each device answered, the state of both sessions, and the loopback pings | Pipeline 1 producing its change package | the three vendor gates | Steve Terry, steve.terry@paichart.com |
| Arista change | the ceos1 section of the change package | the lab test gate | program completion only, not Pipeline 1's own work | Jerry Jones, jerry@example.com |
| Nokia change | the srl1 section of the change package | the lab test gate | program completion only, not Pipeline 1's own work | Rika Smith, rika@example.com |
| FRR change | the frr1 section of the change package | the lab test gate | program completion only, not Pipeline 1's own work | Brian Wilson, brian@example.com |

The lab is a copy made for testing. On any other network the package is applied by a person only after all five gates, ceos1 first,
then srl1, then frr1. This run applies nothing.

## Pipeline 1 objective — eBGP on ceos1, srl1 and frr1 (network-provisioning, change)

Pipeline 1 changes ceos1, srl1 and frr1, each in that switch's own configuration syntax, and applies these rules:

- There are two eBGP sessions for IPv4 unicast: ceos1 with srl1, and ceos1 with frr1. Each runs between the two addresses of the
  link that joins the switches. srl1 and frr1 have no session with each other.
- Each switch uses the AS number in the table above, and its own router loopback address as its BGP router ID.
- Each switch advertises router loopbacks only: addresses inside `10.95.0.0/24` with a /32 mask. ceos1 passes the loopback it
  learns from one neighbour on to the other. The link addresses are not advertised.
- Each switch accepts from a neighbour only addresses inside `10.95.0.0/24` with a /32 mask, and refuses everything else.
- Those two limits are written as explicit policy on every switch, in both directions, whatever that vendor's default is. A setting
  that lets a switch work without a policy is not used.
- Pipeline 1 chooses the names of the policies, prefix lists and peer groups, and uses the same names on all three vendors where
  the syntax allows it.
- On Nokia SR Linux a policy is attached to BGP as a list, in square brackets, even when there is one policy:
  `export-policy [ NAME ]` and `import-policy [ NAME ]`.
- The sessions carry no password. This is a lab, and the package says so.
- The package's apply order is ceos1 first, then srl1, then frr1.
- Pipeline 1 gives, for each switch, the commands that check the change once it is applied: the session state, the number of
  loopbacks received and accepted, and a ping from the switch's own router loopback to each of the other two.

The leg's task description carries this `## Device sources` block exactly:

```
## Device sources
ceos1: git-file — service github-service ; paichart/paichart-configs/network/bgp-three-vendors/ceos1-startup.cfg
srl1: git-file — service github-service ; paichart/paichart-configs/network/bgp-three-vendors/srl1-startup.cfg
frr1: git-file — service github-service ; paichart/paichart-configs/network/bgp-three-vendors/frr1-startup.conf
```

## Node C — integration review (facts only)

Check numbering is FIXED and referenced by number elsewhere. A new requirement APPENDS (7, 8, …).

1. The package configures exactly two eBGP sessions, ceos1 with srl1 and ceos1 with frr1, and on each session both ends name the
   other end's link address and AS number as the table in "What must happen" gives them.
2. Each switch's BGP router ID is its own router loopback address.
3. On every switch an explicit policy limits what is advertised, and what is accepted, to addresses inside `10.95.0.0/24` with a
   /32 mask.
4. ceos1's change is written in Arista EOS syntax, srl1's in Nokia SR Linux syntax and frr1's in FRRouting syntax.
5. Pipeline 1 makes no change on any switch beyond BGP and the policies and prefix lists it uses.
6. The package's apply order is ceos1, then srl1, then frr1.

## Validation shape

Governed by each leg's own active protocol, not by this file. This document does not restate, weaken or override a
protocol clause.

## Connection surfaces

Pipeline 1 reads the three switches only through the platform's Git file source, from the files named in its Device sources
block. It reaches no running switch. `topology.json` declares no endpoint, category or tools of its own.
