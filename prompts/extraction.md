# JD extraction methodology

This is the meta-template for JD extraction. Each target company has a slightly different JD format, so build a per-company extraction prompt calibrated to each format (see "Company-specific extraction prompts" below).

## Universal extraction skeleton

Process tabs in batches of 20. For each tab:

1. Read the page content
2. Extract the standard fields:
   - Job Title
   - Company
   - Role/Job Number / Requisition ID
   - Team / Org / Sub-team / Specialization
   - Location(s)
   - Employment Type, Location Type, Pay range, Equity/Bonus signal
   - Level / IC band
   - Date Posted / Application Deadline
   - Summary (1-2 sentences in your own words)
3. Extract the company-specific narrative sections VERBATIM (see verbatim rules below)
4. Extract structured side-fields: Tech Stack, Named Tools/OSS, Named Customers/Investors, Visa Sponsorship Signal, Domain Mismatch Flag, etc.

## Verbatim extraction rules — STRICT

These narrative sections (Responsibilities, Required Qualifications, Preferred Qualifications, "What You'll Do", "What You'll Bring", "Example Projects", "Why [Company]", etc.) are the load-bearing inputs for downstream resume tailoring, cover letter drafting, and NIW scoring. They MUST be captured exactly as posted.

1. Copy every bullet and every sentence word-for-word. No paraphrase, no summary, no "cleaning up" grammar, no merging or splitting bullets, no reordering.
2. Preserve bolded lead-ins exactly (e.g., `**Performance Benchmarking:**`).
3. Preserve every bullet — no skipping content perceived as redundant or boilerplate.
4. Preserve order exactly as posted.
5. Preserve section headers verbatim including casing and punctuation. Do not normalize "What You'll Do" to "Responsibilities."
6. Preserve parenthetical examples and named references verbatim.
7. Preserve "OR equivalent experience" / "or similar" softening clauses exactly.
8. Preserve YOE and degree gating exactly ("Minimum of 4 years of professional, full-time experience").
9. Preserve technical specificity (every named technology, framework, benchmark).
10. No commentary inside verbatim blocks. Observations go in a separate scoring pass.
11. Render formatting faithfully in markdown (bold, italics, em-dashes, smart quotes, trademark symbols).
12. If extraction fails (truncated, paywalled, behind interaction), write `[VERBATIM EXTRACTION FAILED — reason: ...]` rather than substituting paraphrase. Never fabricate.

## Visa sponsorship handling

Capture the visa sponsorship statement VERBATIM when present. Three-state classification:

- **BLOCKED** — explicit "we do not sponsor visas" language (e.g., Boston Dynamics)
- **AMBIGUOUS** — "must have authorization to work in the US" without explicit sponsorship language (technically permits H1B but doesn't commit to future support; e.g., Agility Robotics)
- **OPEN** — explicit sponsorship offered
- **N/A — not specified** — silent on the topic (default to standard policy assumption)

This three-state field is decision-critical and must be surfaced as a structured flag, not buried in verbatim prose.

## Deduplication (when applicable)

When the same role appears across multiple tabs differing only by location, dedupe with this priority: {{LOCATION_PRIORITY}} (an ordered list of the candidate's preferred locations, e.g., `[preferred state] → [secondary state] → any US → Remote`). When deduping, note `Deduplicated from: [list of dropped locations]`. Roles are "the same" only if Job Title + Job Number + Responsibilities all match.

For startup-style postings that list multiple cities in a single tab (e.g., "San Francisco, CA; New York, NY; Atlanta, GA"), this is NOT a dedup case — it's one posting with location flexibility. Capture all locations in the Location field.

## Company-specific extraction prompts

Build a dedicated extraction prompt per target company once you have surveyed its JD format. Examples of format quirks worth calibrating for:

Microsoft (enterprise format, OR-chain quals), Sierra AI (bolded lead-ins, founder bios, values lists), Harvey AI (multi-level role spans, "Why Harvey" narrative, representative projects), Baseten (ALL CAPS sections, fresher-friendly signals, customer/investor logos), Cursor (short JDs, brevity flag, smart quotes), Glean (tenure-stacked quals, awards list, AI exercise interview signal), Figure AI (in-office mandate flag, robotics domain mismatch flag), Boston Dynamics (visa hard-block flag, cross-industry encouragement clause, title-vs-URL level discrepancy), Aurora Innovation (internal P-codes, acronym glossary, nested bullet structure), Agility Robotics (ambiguous visa flag, multi-office signal, cross-industry translation surface), Nuro (research-vs-engineering flag, PhD/publication signals).

Use the company-specific prompt when extracting JDs for that company.

## Output format

```
[Tab #] Job Title | Company
Role #: ...
Team / Sub-team: ...
Location: ...
Employment Type / Location Type: ...
Pay / Equity: ...
Level: ...
Tech Stack: ...
Visa Signal: ...

Summary: [your own words, 1-2 sentences]

[Company-specific section name] (verbatim):
- [exact bullet text]
- ...

[next section] (verbatim):
- [exact bullet text]
- ...
```

After all tabs processed:
`BATCH COMPLETE — processed tabs [X] through [Y]. Verbatim extraction failures: [count]. Visa hard-blocked: [count]. Domain mismatch flagged: [count]. Ready for next batch.`

Output everything in chat. No file creation. No scoring during extraction — strategic scoring happens in a separate pass.
