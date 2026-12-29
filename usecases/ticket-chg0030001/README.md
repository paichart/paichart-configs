# ticket-chg0030001: a ServiceNow ticket, turned into a program

**Domains:** network · **Features:** `held-edit` `program-gate` `git-only` · started from a change request

**Released:** `git-only/` 2026-12-30. The first program here that was started from a ticket. The ticket is an invented one, from our stand-in for
ServiceNow. All it said was: *"Deny 192.0.2.45 and 198.51.100.23 inbound on Ethernet3 of ceos1, and log the drops."* The engineer answered
nine questions, and this is the spec that came out. One leg, two approvals, 26 minutes from start to finish, waiting for the approver included. How to write a ticket that needs fewer: [Writing a ticket](../WRITING-A-TICKET.md).

The change itself is the one in [`contain-ips-edge`](../contain-ips-edge/), with the ticket number as the access list's remark.

**Git only.** There is no `git-live/` variant: it exists to show the step from ticket to spec, and `contain-ips-edge` has one.

## Before you launch

- Replace the approver with a person on your project's team list.
- You need only the pAIchart GitHub file source pinned to this repository (or your fork).

## What a successful run looks like

- One change leg on ceos1. Its package edits `network/base/ceos1-startup.cfg`: an access list `CONTAIN-EDGE` with the remark `CHG0030001`,
  deny and log for the two addresses, permit for everything else, applied inbound on `Ethernet3`, with a rollback and the checks to run.
- The integration review approves checks 1–3. A person attaches the package to the ticket and applies it after ServiceNow's own approval.

## What the run proved

- One sentence in a ticket, with nine confirmed answers, became a released change package. The lines, their order and the port are the spec's.
- Both files went back on the ticket through our ServiceNow connection (in development) and were read back unchanged.
- **Not shown yet:** a real ServiceNow (the ticket system was our stand-in), and the package applied to a switch. It is also the same change as
  `contain-ips-edge`, so the questions were asked by somebody who knew what good answers look like.
