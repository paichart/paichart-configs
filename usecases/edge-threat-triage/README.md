# edge-threat-triage — a security report pipeline (reference example)

**What it is.** The brief of a weekly threat triage: who did the Cloudflare edge block in the last seven days, what do three
threat-intelligence sources say about the busiest addresses, and which addresses should a person consider containing. A report
pipeline (protocol `artifact-synthesis`) runs it: an Acquirer fetches the data, a Harvester extracts the findings, a Writer
writes the report, a Reviewer checks it against the sources.

**Reference, not one-click.** This is how the hosted demo at paichart.app builds its triage. The brief calls four services by
name — `cloudflare-service` (Cloudflare's API through code the service runs), `greynoise-service`, `abuseipdb-service` and
`internetdb-service` — and relies on the shape of their answers. **These services are not part of the self-host install.** To
run the brief on your own install, register services with those names and the same tools, or adapt steps 1–3 to the services
you have. Read it for the method; copy the parts that fit.

**Licences.** The free tiers of GreyNoise and AbuseIPDB are for non-commercial use. Bring your own keys and check their terms.

## What the brief shows

| Part | What it does |
|---|---|
| `SOURCE DATA: platform-written` | the platform keeps every service result and shows it to each later agent; no agent copies data forward |
| NUMBERS RULE, PLAIN WORDS, SUMMARY RULE | every number is a returned value, quoted; no counting by hand, no adjectives the data does not state |
| Step 1 code | one call: code runs at Cloudflare and returns every total, group and ranking already computed, capped so the answer stays under the service's size limit |
| Step 2 | the three enrichment services, one batch call each, on the 10 enriched addresses only |
| Step 3 | five counts the hub computes over the enrichment answers (`aggregate`), so no agent tallies them |
| DOMAIN NOTES | what each field means, stated once, so the agents and the reviewer read them the same way |
| DISPOSITION SPEC | the team's rule table (R1 contain … R7 investigate); the platform applies it to the recorded results and writes the suggestions, the containment list and the email summary itself |

## How it connects

- **`PRIOR`** at the top of the step-1 code lists addresses already approved for containment; the report says which of them came
  back. Here it holds the two documentation addresses that [`contain-ips-edge`](../contain-ips-edge/) contains, so the two use
  cases form a loop: triage suggests, a person approves, a program writes the switch change, the next triage checks the result.
- The report changes nothing. Its containment suggestions go to a person.

## Running it (with the services in place)

1. Create a PIPELINE task whose title ends `(protocol: artifact-synthesis)` and paste `BRIEF.md` as its description.
2. Configure the Pipeline Harness agent on it and start it.
3. Read the released report; a report whose reviewer did not approve it is marked not released.

The method behind every part: [writing a report brief](https://github.com/paichart/paichart/blob/main/docs/WRITING-A-REPORT-BRIEF.md) ·
[how reports stay accurate](https://github.com/paichart/paichart/blob/main/docs/HOW-REPORTS-STAY-ACCURATE.md) ·
[running a report pipeline](https://github.com/paichart/paichart/blob/main/docs/PROJECTS-AND-SERVICES.md).

**Revision.** Triage brief v4.18 (2026-12-21), with the PRIOR list, the zone name and two example addresses replaced by
documentation values. Its run on 2026-12-21 was released: reviewer approved, 0 quote mismatches.
