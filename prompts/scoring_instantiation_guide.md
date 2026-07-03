# Mid-flight prompt instantiation guide

How to build a per-company scoring prompt from the template in 15-30 minutes when you encounter a new target company.

## Step 1: Research checklist (10-15 min)

Gather these data points for the new company. The goal is to fill the 8-section context block in the template.

**Company profile:**
- Founded year, founders (and prior employers — signals technical DNA)
- Public or private, recent funding round + valuation, total raised, key investors
- Approximate employee count (matters for hire probability calibration)
- Headquarters and major office locations
- Recent major news in last 12 months (acquisition, layoffs, IPO, leadership changes, lawsuits)

**Core product:**
- What the company actually builds and sells
- Primary product lines (and which are revenue-generating vs. speculative)
- Customer base — enterprise, consumer, government, developers, mixed
- Direct competitors
- Distinctive technical or commercial positioning

**Technical surface:**
- Engineering organization layout (research vs. product vs. infra)
- Specific named teams or platforms (Atlas, Helix, Cursor-Fast, Glean Protect, etc. — these are recruiter-screen anchors)
- Tech stack signals from public posts (e.g., heavy Rust, mostly Python, OCaml at Jane Street)
- Hardware vs. software emphasis
- Open-source contributions and engineering culture (research-publishing vs. ship-fast)

**Recent product launches and strategic pivots:**
- Anything announced in the last 12 months that reshapes the company. (E.g., Nuro's Sept 2024 pivot to licensing; Stability AI's 2024 rescue; Cursor's April 2026 xAI acquisition deal.)

## Step 2: Build the candidate fit assessment (5-10 min)

This is the single most important section and the one that varies most per company.

For each company engineering domain, classify candidate fit:
- **STRONG**: candidate's shipped work directly maps; would be among top applicants for the role
- **MODERATE**: production experience transfers but with domain gap that requires ramp
- **POOR**: candidate would be auto-rejected; do not target these roles

Then build the transfer map showing each company domain ← which candidate project, classified as DIRECT / STRUCTURAL / CONCEPTUAL / NO PARALLEL.

Build the candidate's anchor list once from their resume, then reuse it across companies. Illustrative format:
- **[Candidate's RAG project]** → RAG products, anti-hallucination work, schema-aware retrieval, response validation, query rewriting
- **[Candidate's multi-agent framework]** → agent orchestration, tool-use platforms, multi-model coordination
- **[Candidate's data-governance / compliance project]** → multi-region data governance, regulatory compliance, data isolation
- **[Candidate's latency-optimization work]** → performance engineering, latency-critical work
- **[Candidate's ML platform work]** → ML platforms, training infra, GPU queue management, evaluation harnesses
- **[Candidate's large-scale inference work]** → production inference, ML serving at scale, multi-region reliability
- **[Candidate's on-call / operations track record]** → operational excellence, observability, SRE
- **[Candidate's systems-language work (e.g., Rust)]** → systems-heavy infra companies (Modal, Baseten, Cursor)
- **[Candidate's independent side projects]** → personal projects, not production — useful as signals of interest, not as production credentials

Map each company's distinct domains against this list, classifying every match by transfer type.

## Step 3: NIW implications (5 min)

Identify the framings available:

Strong NIW framings (when applicable):
- US AI competitiveness (frontier labs, AI infrastructure)
- Public safety with concrete numbers (Waymo: 40K traffic deaths; Abridge: $4.6B physician burnout cost; Aurora: 80K driver shortage)
- Congressional or regulatory mandate (companies created by or operating under a statutory requirement)
- Defense / national security (Scale AI defense roles)
- Critical infrastructure (CoreWeave: AI compute)
- Healthcare / public welfare (Abridge)
- Open-source ecosystem (Hugging Face, partial Together AI)

Weak NIW framings (caveat heavily):
- Generic "enterprise productivity" or "developer productivity"
- Pure consumer entertainment
- Pure commercial trading (Jane Street: replace with comp dimension)
- Generic "frontier AI company" without specific safety / infrastructure framing

Rate role hooks per role type at this company. The pattern is consistent: safety/governance roles get 7-9, core infra gets 6-8, generic backend gets 5-6, internal tooling gets 4-5.

## Step 4: Identify company-specific FP / FN triggers (5 min)

Beyond the universal FP-1 through FP-5 and FN-1 through FN-4, every company has 1-2 specific over-scoring or under-scoring patterns. Examples from prior calibrations:

| Company | FP-6 | FN-5 |
|---------|------|------|
| Waymo | "AV domain inflation — ML infra ≠ AV systems" | "Don't ignore Waymo cloud platform surface" |
| Glean | "RAG ≠ enterprise search" | "Don't miss multi-dimensional fit (RAG + agents + governance)" |
| Cursor | "USED Cursor ≠ BUILT Cursor; IDE engineering blindspot" | "Don't miss agent platform parallel" |
| Microsoft Copilot | "Big company brand inflation" | "Don't miss the [candidate's RAG project] → Copilot direct mapping" |
| Boston Dynamics | "Robotics domain inflation" | "Don't ignore cross-industry encouragement clause" |
| Pinecone | "RAG experience ≠ vector DB internals" | "Don't anchor on [candidate's RAG project] (positions candidate as customer)" |

Extract the equivalent traps for the new company by asking: "What would I most likely over-score? What would I most likely under-score?"

## Step 5: Triage rules and narrative anchoring (5 min)

Triage rules: which role types at this company go to Bucket C immediately. Common patterns:
- PhD-required research → C
- Hardware / embedded / firmware → C
- Sales / PM / design → C
- Specific deep-domain specialist roles the candidate can't bridge → C

Narrative anchoring: which 2-3 candidate stories carry the day at this company. Always pick anchors that DIRECTLY map to the company's product. Avoid anchoring on the same flagship project everywhere — e.g., a RAG project is relevant at RAG companies, less relevant at AV/robotics/trading firms like Waymo or Jane Street.

## Step 6: Pipeline comparison and "Why [Company]?" narrative (5 min)

Where does this company sit in the candidate's pipeline ranking? Maintain a tier list built from the candidate's actual pipeline and slot each new company into it:
- **Top tier (combined hire+NIW)**: [companies where both hire probability and the NIW dimension score high]
- **Strong combined**: [companies solid on both dimensions but not standout]
- **Lottery tickets (high NIW, low hire)**: [e.g., an AV/robotics cluster for a candidate without domain experience]
- **Caution**: [companies with acquisition uncertainty, funding risk, recent instability, a hard domain gap, or an NIW tradeoff]

Write the "Why [Company]?" narrative as 4-5 sentences connecting specific shipped work to the company's specific engineering challenges. Test: would this answer feel genuine in a recruiter screen, or would it sound like a generic "I want to work in AI"?

## Step 7: Validate against the QC framework

Before using the prompt, run a sanity check:
- Are the FP-6/FP-7 and FN-5/FN-6 triggers genuinely specific to this company, not just restatements of universal rules?
- Does the transfer map honestly classify NO PARALLEL where the candidate genuinely lacks experience? (Common drift: classifying NO PARALLEL as CONCEPTUAL to soften the gap.)
- Does the NIW framing rest on concrete data points, or on hand-waving "frontier AI is important"?
- Are the calibration anchors specific enough that two different scoring runs would produce the same numbers for the same role?

## Time budget per company

- Quick instantiation (familiar pattern company, similar to one already calibrated): 10-15 min
- New domain (different industry, different NIW surface): 25-35 min
- Edge cases (acquisition uncertainty, recent crisis, narrow specialization): 30-45 min + research

The Tesla worked example in `companies/tesla.md` demonstrates a full instantiation.
