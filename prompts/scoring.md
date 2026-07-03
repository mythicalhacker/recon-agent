# Scoring methodology

This is the meta-template underlying every company-specific scoring prompt. It captures the structure that's common to all of them. The actual prompt for each company adds company-specific calibration on top of this skeleton.

## Scoring dimensions (the constants)

Every role is scored on TWO dimensions, each on a 1-10 scale, scored INDEPENDENTLY:

1. **Hire Probability** — realistic odds of getting to an offer given the candidate's actual profile vs. the JD's actual requirements.
2. **EB2-NIW Petition Value** — how much this role + employer strengthens the EB-2 National Interest Waiver self-petition under the Dhanasar three-prong test.

**Composite = (0.6 × Hire) + (0.4 × NIW)** for the standard case.

Exception: for compensation-acceleration plays (e.g., Jane Street), NIW is replaced with **Compensation-Adjusted Strategic Value** and the weights become 50/50.

## Phase structure (the skeleton every company prompt follows)

**Phase 0 — Quality Control Framework.** Inline the FP/FN triggers (see `guardrails.md`) at the top of every prompt. Specifically:
- FP-1 USED vs BUILT
- FP-2 ADJACENT ≠ DIRECT
- FP-3 PREFERRED = SOFT REQUIRED
- FP-4 HALO EFFECT (NIW must be independent of Hire)
- FP-5 RESUME SKILL ≠ INTERVIEW DEPTH
- FP-6 [domain-specific inflation rule, varies per company]
- FN-1 OVER-PENALIZING DOMAIN GAP for general infra
- FN-2 MISSING REFRAME
- FN-3 IGNORING EQUIVALENT LANGUAGE
- FN-4 OVER-WEIGHTING COMPETITION
- FN-5 [company-specific parallel that's commonly missed]

**Phase 1 — Internalize the candidate.** Build a capability map with explicit DEPTH CLASSIFICATION for every skill (BUILT/OWNED, CONTRIBUTED TO, USED AS INFRASTRUCTURE, LISTED ONLY). Build a company-specific TRANSFER MAP showing each company domain ← which candidate experience, classified as DIRECT / STRUCTURAL / CONCEPTUAL / NO PARALLEL.

**Phase 2 — Triage.** Sort all roles into Bucket A (strong fit, both dims ≥ 6), Bucket B (partial, one dim ≥ 6 + other ≥ 4), Bucket C (skip — disqualifier). Triage rules are company-specific but follow consistent patterns: PhD-required research → C, deep domain-specialist → C, sales/PM/design → C, etc.

**Phase 3 — Deep scoring (Bucket A & B only).** For each role:
- a) Required quals mapping with depth + transfer type
- b) Preferred quals mapping (apply FP-3 cap if < 50% match)
- c) Match ratios
- d) Narrative coherence (which resume stories carry the day for THIS company; e.g., [candidate's RAG project] for Perplexity, [candidate's ML-platform project] for Modal, [candidate's multi-agent project] for LangChain)
- e) Competitive position (against what kind of applicant pool)
- f) Mandatory Quality Verification — apply FP-1 through FP-6 and FN-1 through FN-5 explicitly, log adjustments

**Phase 4 — Per-role output.** Standard fields: Hire/NIW/Composite scores, Required/Preferred quals maps with depth classification, Hire reasoning (5-7 sentences), NIW reasoning (4-6 sentences) verifying independence from Hire, Quality Verification Log listing checks applied + adjustments, Strategic Verdict (Strong Apply / Apply / Conditional Apply / Skip), Flag if Hire and NIW differ by ≥ 3.

**Phase 5 — Post-scoring audit.**
- Distribution check (flag 3+ consecutive identical scores)
- Halo check (every Hire ≥ 6 AND NIW ≥ 8 must be re-verified for independence)
- Overcorrection check (if all Bucket A roles cluster at 5-6, differentiate; if all score ≤ 4, check for FN-5 domain paranoia)
- Adjustment log

**Phase 6 — Strategic synthesis.**
- Composite ranking table
- Top priority applications with company-specific narrative anchoring
- Strategic dilemma roles (Hire vs NIW differ by 3+)
- Company vs. rest of pipeline comparison
- "Why [Company]" narrative draft
- Honest assessment + recommendation

## Anti-pattern rules (universal, applied at the end of every prompt)

- Location is NEVER a scoring factor. Capture it, display it, never filter on it during scoring.
- Every Hire score must reference DEPTH + TRANSFER TYPE for at least two qualification matches.
- Every NIW score must be verified as independent of Hire (FP-4 mandatory).
- Quality Verification Log mandatory for every Bucket A role.
- Every Bucket A role gets at least 200-250 words of reasoning.

## Company-specific prompts

Build a detailed scoring prompt on top of this skeleton for each company in the target list. Example target companies:

Apple, OpenAI, Snowflake, Scale AI, Cohere, Perplexity, Reka, Character AI, Stability AI, CoreWeave, Hugging Face, Jane Street, Modal, Together AI, Fireworks AI, LangChain, Pinecone, Waymo, Microsoft AI, Abridge, Sierra AI, Harvey AI, Baseten, Cursor, Glean, Figure AI, Boston Dynamics, Aurora Innovation, Agility Robotics, Nuro.

Each prompt should be calibrated to the specific company — its product, NIW surface, hiring bar, role types, and the candidate's specific fit dynamics. When running the pilot or full pipeline, paste the relevant company prompt for each company being scored.
