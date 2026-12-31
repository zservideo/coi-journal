# A data model for project requirements

White paper R-39, COI Journal Resource Center. Requirements that live in a PDF can be read differently by each reviewer. Requirements stored as data get checked the same way every time, by a person, a spreadsheet, software or an AI agent.

Structure project insurance requirements as records: the project, every party that must be named, tiers, one record per coverage line with limits, endorsements, durations, carrier floor and source clause, and notice rules. Keep what's required apart from what each trade has shown, so every certificate is checked against the same interpretation.

Question: How should a general contractor structure project insurance requirements as data so certificates can be checked against them consistently, by people or software?

By COI Journal News Staff. December 1, 2026. Docket COIJ-26-0040. Published by Forsured.

## Key findings

- Store requirements as structured records: project, tier, coverage line, limit, endorsements, parties and duration.
- Every line carries its source clause, so any reviewer can answer 'says who?'
- Separate what the contract requires from what a trade has shown. Keep them as two records joined by the check.
- The same model works for a spreadsheet, a COI platform or an AI agent. The structure matters more than the tool.

## Why structure project insurance requirements as data?

A long insurance exhibit has to be interpreted each time someone checks a certificate against it, and different reviewers can read the same clause differently. Turn the exhibit into data once, and every later check starts from the same interpretation.

## What records make up a project's insurance requirements?

**Project.** Name, address, owner, prime contract reference, delivery method, wrap-up or not.

**Party.** Every entity that must be named: owner, GC, lender, architect, others. Exact legal names. Which endorsements each must appear on, such as [additional insured](https://coijournal.com/dictionary/additional-insured/) and waiver of subrogation.

**Tier.** Some requirements scale by contract value or trade risk. [Sonoma County's template](https://sonomacounty.gov/administrative-support-and-fiscal-services/human-resources/divisions-and-units/liability-and-insurance/insurance/insurance-requirements-for-contracts-and-agreements/view-all-insurance-requirement-templates/template-1), which we covered in [public owner requirements compared](https://coijournal.com/reports/public-owner-requirements-compared/), sets general liability limits by project value: for example, $2,000,000 per occurrence and a $4,000,000 general aggregate, applying separately to each project, for projects from $1,000,000 to $4,999,999.

**Coverage line.** One record per line per tier. [Sonoma County's template 2](https://sonomacounty.gov/administrative-support-and-fiscal-services/human-resources/divisions-and-units/liability-and-insurance/insurance/insurance-requirements-for-contracts-and-agreements/view-all-insurance-requirement-templates/template-2) shows why the evidence belongs on the record: under general liability it lists "Required Evidence of Insurance" as additional insured endorsements, primary and noncontributory language, a subrogation waiver endorsement and a certificate of insurance.

*One coverage line record, with example values*
| Field | Example |
|---|---|
| Line | General liability |
| Per occurrence | $2,000,000 |
| Aggregate | $4,000,000, per project |
| Endorsements | CG 20 10 or equivalent; CG 20 37 or equivalent; primary and noncontributory; waiver of subrogation |
| Completed operations duration | 3 years after final completion |
| Carrier floor | A- VII (an [AM Best rating and size category](https://coijournal.com/reports/carrier-ratings-in-requirements/)) |
| Deductible cap | $25,000 |
| Source | Prime contract, Exhibit D, section 2.1 |

**Notice and delivery.** Who receives certificates and renewals, notice of cancellation requirements, and deadlines.

## Why keep required and shown records separate?

Keep what's **required** separate from what's been **shown**. The shown record holds each policy as the [ACORD 25](https://www.tdi.texas.gov/certificates/documents/s735694.pdf) lists it: carrier, NAIC number, policy number, dates, limits, and the endorsements received with their form numbers and schedules. The check compares the two, line by line, and records the result with a date.

That separation is what lets a renewal update one record and re-run every project the trade works on. See [one set of rules per project](https://coijournal.com/reports/per-project-requirements-and-renewals/).

## How does structured data help AI review of COIs?

A structured list gives an AI agent, like a person, one interpretation of the requirements to check against, instead of a PDF exhibit to reinterpret each time. Our [COI review skill](https://coijournal.com/resources/agents/) is built around that idea: requirements as a list, findings as a table, people making the decision.

## Can a GC structure requirements without software?

You don't need software to do this. A spreadsheet with one tab per project, one row per line, and a source column is a big step up from a folder of PDFs. Pick the structure first. The tool can come later.

## Common questions

### How should a GC structure project insurance requirements?

As records rather than a PDF exhibit: the project, every party that must be named with exact legal names, tiers, one record per coverage line per tier, and notice and delivery rules. Each coverage line holds limits, required endorsements, completed operations duration, carrier floor, deductible cap and the contract clause it came from.

### What fields belong in a coverage line record?

The line, per occurrence and aggregate limits (and whether the aggregate applies per project), required endorsements by form, completed operations duration, carrier rating floor, deductible cap, and the source clause in the prime contract or exhibit. The source field lets anyone trace each requirement back to the paper that created it.

### Why separate required records from shown records?

Because a renewal should update one record and re-run every project the trade works on. The required record holds what the contract asks for. The shown record holds each policy: carrier, NAIC number, policy number, dates, limits and the endorsements received. The check compares them line by line and records the result with a date.

### Does structured requirements data help AI review certificates?

It can. A structured list gives an AI agent, like a person, one interpretation of the requirements to check against, instead of a PDF exhibit it has to reinterpret each time the review runs. COI Journal's COI review skill is built that way, with requirements as a list, findings as a table and people making the decision.

### Do you need software to structure insurance requirements?

No. A spreadsheet with one tab per project, one row per coverage line and a source column is a big step up from a folder of PDF exhibits. Pick the structure first, so every reviewer reads requirements the same way. The tool can come later and inherit the structure.

## How we wrote this

A proposed structure from COI Journal News Staff, based on the public owner requirements and ISO and NCCI forms reviewed in our earlier reports. It's a starting point, not a standard. General information, not legal or insurance advice.

## Sources

- [One set of rules per project](https://coijournal.com/reports/per-project-requirements-and-renewals/), COI Journal
- [Public owner insurance requirements compared](https://coijournal.com/reports/public-owner-requirements-compared/), COI Journal
- [COI review skill for AI agents](https://coijournal.com/resources/agents/), COI Journal
- [Insurance Requirement Template 1](https://sonomacounty.gov/administrative-support-and-fiscal-services/human-resources/divisions-and-units/liability-and-insurance/insurance/insurance-requirements-for-contracts-and-agreements/view-all-insurance-requirement-templates/template-1), County of Sonoma
- [Insurance Requirement Template 2](https://sonomacounty.gov/administrative-support-and-fiscal-services/human-resources/divisions-and-units/liability-and-insurance/insurance/insurance-requirements-for-contracts-and-agreements/view-all-insurance-requirement-templates/template-2), County of Sonoma
- [ACORD 25 Certificate of Liability Insurance (2025/12), as filed with the Texas Department of Insurance](https://www.tdi.texas.gov/certificates/documents/s735694.pdf), ACORD / Texas Department of Insurance
