# Tesla JD extraction prompt

Tesla uses Workday for careers (`tesla.wd1.myworkdayjobs.com`). The format is enterprise-standard with explicit Required / Preferred splits. Pattern resembles Microsoft's enterprise format more than startup formats like Sierra or Cursor.

---

```
Process the first 20 unprocessed tabs in this tab group. For each tab:

1. Read the page content
2. Extract these fields (use "N/A" if not found):
   - Job Title (capture full title verbatim including any team/program suffix)
   - Company: Tesla
   - Role/Job Number / Requisition ID (Workday format)
   - Team / Program (parsed from title or posting body — common Tesla
     programs: Autopilot, FSD, Optimus, Dojo, Energy, Charging, Vehicle
     Software, Manufacturing Engineering, Service, Sales)
   - Sub-team / Specialization (parsed from title)
   - Location(s) — verbatim, all listed
   - Employment Type (Full time / Contract / Intern)
   - Location Type (verbatim if listed; Tesla often omits and defaults
     to in-office at listed location — note as "N/A — assume in-office"
     if absent)
   - In-Office Requirement Signal (Tesla mandated 5-day in-office for
     most roles in 2022-2024; capture explicit in-office mandate
     language verbatim if present)
   - Pay / Compensation Range (verbatim — note Tesla often lists range)
   - Equity / Bonus Signal (verbatim — Tesla typically mentions RSU
     grants and discretionary bonuses)
   - Level / IC Band (Tesla uses internal levels but rarely surfaces
     them in titles — note as "N/A — not specified" if absent)
   - Date Posted / Application Deadline
   - Summary (1-2 sentences in your own words)

   - "What to Expect" / Role Overview section (VERBATIM — see rules
     below) — Tesla typically opens with a 1-2 paragraph role
     description
   - "What You'll Do" / Responsibilities section (VERBATIM)
   - "What You'll Bring" / Required Qualifications section (VERBATIM)
   - "Even Better" / Preferred Qualifications section if present
     (VERBATIM)
   - Compensation Range section (VERBATIM if separately listed at
     bottom — Tesla often repeats with additional context)
   - Benefits section (VERBATIM if you want it captured; many Tesla
     postings include a long benefits enumeration)
   - Visa Sponsorship Statement (VERBATIM if present, otherwise
     "N/A — silent on sponsorship")

   - Tech Stack / Languages Called Out (extracted from verbatim blocks)
   - Tesla-Specific Program / Product References (verbatim list, e.g.,
     "Autopilot, FSD, Dojo, Optimus, Powerwall, Megapack, Cybertruck,
     Supercharger")
   - Domain Mismatch Flag (auto-trigger if posting requires
     Tesla-specific gating skills not in candidate's background — see
     rule 11)
   - Visa Sponsorship Signal (three-state: BLOCKED / AMBIGUOUS / OPEN /
     N/A — assume Tesla sponsors but with case-by-case decisions; note
     as "N/A — silent, assume case-by-case" if absent)

VERBATIM EXTRACTION RULES — STRICT:

1. Copy every bullet and sentence word-for-word. No paraphrase, no
   summary, no merging or splitting bullets, no reordering.
2. Preserve every bullet — no skipping content perceived as redundant.
3. Preserve order exactly as posted.
4. Preserve section headers verbatim including casing.
5. Preserve Tesla-specific program references verbatim ("Autopilot",
   "Full Self-Driving", "Dojo", "Optimus", "Powerwall", "Megapack",
   "Cybertruck", "Supercharger Network").
6. Preserve YOE and degree gating exactly ("Bachelor's degree in
   Computer Science, Electrical Engineering, or related field",
   "Minimum 5 years of experience").
7. Preserve technical specificity verbatim. Tesla postings reference
   specific tools and stack components — every named technology must
   be retained.
8. Preserve "or equivalent" / "or similar experience" softening
   exactly.
9. Preserve in-office mandate sentences verbatim. Tesla postings often
   include explicit in-office requirement language — capture exactly.
10. No commentary inside verbatim blocks.
11. Domain mismatch flagging — auto-trigger conditions. If a Tesla
    posting requires any of the following as primary skills, populate
    Domain Mismatch Flag with the triggering verbatim phrase:
    - Computer vision, perception, sensor fusion as primary skill
    - Vehicle controls, motion planning, path planning
    - Embedded systems / firmware / ECU programming
    - Hardware-software integration
    - Safety-critical real-time systems / ISO 26262 / ASIL
    - Custom silicon / chip-level optimization / D1 / Dojo silicon
    - Mechanical / electrical / hardware design
    - Manufacturing process engineering
    - Battery cell / battery management as primary skill
    - C++ as primary on-vehicle language
    - Robotics / locomotion / manipulation (Optimus-specific)
    - Vision-only neural network architecture for FSD
    The flag does NOT trigger for general infrastructure / data /
    backend / cloud / observability / energy software roles even though
    they're at Tesla — capture only when Tesla-specific gating skills
    are required.
12. If extraction fails, write `[VERBATIM EXTRACTION FAILED — reason:
    ...]` rather than substituting paraphrase. Never fabricate.
13. Duplicate-company About handling: Tesla postings rarely include
    substantial company description (assumes brand recognition). If
    one is present, capture verbatim in first tab; subsequent tabs
    write `About Tesla: [Same as Tab #X]`.

Output format for each job:

[Tab #] Job Title | Tesla
Role #: ...
Team / Program: ...
Sub-team / Specialization: ...
Location: ...
Employment Type: ...
Location Type: ...
In-Office Requirement Signal: ...
Pay: ...
Equity / Bonus: ...
Level: ...
Posted / Deadline: ...
Tech Stack: ...
Tesla-Specific Program / Product References: ...
Domain Mismatch Flag: ...
Visa Sponsorship Signal: ...

Summary: ...

What to Expect (verbatim): [full verbatim prose]

What You'll Do (verbatim):
- [exact bullet]
- ...

What You'll Bring (verbatim):
- [exact bullet]
- ...

Even Better (verbatim, if present):
- [exact bullet]
- ...

Compensation Range (verbatim, if separately listed): [exact text]

Visa Sponsorship Statement (verbatim, if present): [exact text]

[Additional Named Sections] (verbatim): [header] [content]

After finishing all 20 tabs, end with:
`BATCH COMPLETE — processed tabs [X] through [Y]. Processed [N] roles.
Verbatim extraction failures: [count, with tab numbers]. Domain mismatch
flagged: [count, with tab numbers]. Ready for next batch.`

Do NOT create files. Output everything in chat. Tab by tab sequentially.
Do NOT score, rank, or comment on fit — extraction only.
```
