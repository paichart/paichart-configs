# bgp-three-vendors-gated: a lab test, then one approval per vendor

**Domains:** network · **Features:** `held-edit` `program-gate` `git-only` · five gates, each with a named approver

The same change as [`bgp-three-vendors`](../bgp-three-vendors/), with its approval gates designed differently. In that run two reviewers and a person
approved the package, and then the Nokia refused two lines. Here a person loads the package into a containerlab lab first, and the result of
that test is approved before anyone is asked to approve a vendor's section. Each section then goes to that vendor's specialist.

`plan → package → lab test → Arista | Nokia | FRR → complete`

**Prepared, not yet run.** Three gates behind a test gate is a new shape.

## Before you launch

- **Approvers must be on the project's team,** or their gates are not assigned to them. Replace the names and addresses with your own people.
- The assignment shows who is expected to decide. Any member of the project's team can release a gate; each release is recorded.
- The lab test is done by a person. pAIchart does not load anything into the lab.
