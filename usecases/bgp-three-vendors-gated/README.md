# bgp-three-vendors-gated: one approval gate per vendor specialist

**Domains:** network · **Features:** `held-edit` `program-gate` `git-only` · four gates, each with a named approver

The same change as [`bgp-three-vendors`](../bgp-three-vendors/), with its approval gates designed differently. In that run two reviewers and a person
approved the package, and then the Nokia refused two lines. Here each vendor's section goes to that vendor's
specialist, through a gate of its own. While the gate waits, the specialist can test the package in a containerlab lab before approving it.

`plan → package → Arista | Nokia | FRR → release`

**Prepared, not yet run.** Three independent gates after one change package is a new shape.

## Before you launch

- **Approvers must be on the project's team,** or their gates are not assigned to them. Replace the names and addresses with your own people.
- The assignment shows who is expected to decide. Any member of the project's team can release a gate; each release is recorded.
- The lab test is done by a person and is not a step in the graph. pAIchart does not load anything into the lab, and does not check that a test was done.
