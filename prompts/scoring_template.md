# Universal scoring prompt template

This template is parameterized. The universal scaffolding (Phase 1-6 structure, scoring dimensions, anti-pattern rules, output format) lives here. Per-company calibration gets filled into the marked `{{PLACEHOLDER}}` sections.

Companion: `scoring_instantiation_guide.md` — research procedure for filling the placeholders for a new company.
Companion: `guardrails.md` — the universal Quality Control Framework that prefixes every scoring run.

---

```
You are conducting a high-stakes career analysis. The candidate's job offer
selection directly determines their immigration outcome ({{IMMIGRATION_TIMELINE}}
— e.g., an EB-2 NIW filing within a fixed window after start). Do not
optimize for speed. Do not create files or artifacts. Every token goes toward reasoning depth.

[INLINE THE FULL QC FRAMEWORK FROM guardrails.md HERE — all 21 rules.
The framework is the standard guard for every scoring pass.]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
LOCATION HANDLING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Location is captured but is NOT a scoring factor and NOT a triage filter.
Score every role on its merits regardless of location. Candidate handles
location decisions separately.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
{{COMPANY_NAME}} CONTEXT — READ BEFORE SCORING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. COMPANY PROFILE:
{{COMPANY_PROFILE}}
   — Founders, founding year, ownership/funding, employee count,
     headquarters, public/private status, key investors

2. CORE PRODUCT:
{{CORE_PRODUCT}}
   — What they build, primary product lines, customer base, market position,
     competitors, distinctive technical or commercial positioning

3. TECHNICAL PROFILE:
{{TECHNICAL_PROFILE}}
   — Engineering surface organized by domain. For each domain, note whether
     it requires deep specialization (auto-Bucket-C territory) vs. transfers
     general infrastructure skills

4. CANDIDATE FIT ASSESSMENT:
{{CANDIDATE_FIT_ASSESSMENT}}
   — Honest assessment of how the candidate's experience maps. Identify
     STRONG / MODERATE / POOR fit per role category. Be specific about
     which pieces of the candidate's prior employer and independent
     project work transfer and which don't

5. NIW IMPLICATIONS:
{{NIW_IMPLICATIONS}}
   — Per-prong analysis (Substantial Merit, Well-Positioned, Beneficial to
     Waive). Specific framings available at this employer. Comparative
     calibration vs. other companies in the candidate's pipeline.
   — Rate role hooks on a per-role-type basis (e.g., "Safety/trust roles:
     7-9", "Backend/platform: 5-6", "Internal tooling: 4-5")

6. HIRE PROBABILITY CONTEXT:
{{HIRE_PROBABILITY_CONTEXT}}
   — Competitive landscape. Who else applies for these roles. Specific
     candidate advantages and disadvantages at this company. Soft cultural
     gates (open-source contributions valued, PhD preferred, etc.)

7. EMPLOYER STABILITY:
{{EMPLOYER_STABILITY}}
   — Funding stage, runway, public/private, recent layoffs or stability
     events. Implications for immigration filing timing
     ({{IMMIGRATION_TIMELINE}}). Three-state assessment: STRONG /
     MODERATE / RISK.

8. COMPENSATION CONTEXT:
{{COMPENSATION_CONTEXT}}
   — Estimated TC range by level. Equity vs. cash mix. Note: weight
     compensation per {{COMP_PRIORITY}} — e.g., a hard compensation floor
     vs. treating NIW value as the primary optimizer.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMPANY-SPECIFIC FALSE POSITIVE / NEGATIVE TRIGGERS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

In addition to FP-1 through FP-5 and FN-1 through FN-4 from the Quality
Control Framework above, this company has the following specific traps:

FP-6 {{COMPANY_FP_6}}
   — Most common over-scoring pattern at this company. E.g., for Waymo:
     "AV domain inflation — treating ML infra experience as equivalent to
     AV systems engineering"

FP-7 (optional) {{COMPANY_FP_7}}
   — Second specific over-scoring trap if applicable

FN-5 {{COMPANY_FN_5}}
   — Most common under-scoring pattern. The structural parallel commonly
     missed when the candidate's experience matches a non-obvious company
     domain. E.g., for Glean: "Multi-dimensional fit advantage — RAG +
     agents + governance + permissions all map simultaneously"

FN-6 (optional) {{COMPANY_FN_6}}
   — Second specific under-scoring trap if applicable

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 1: INTERNALIZE THE CANDIDATE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Build a capability map.

EXPERIENCE DEPTH MATRIX (apply to every technology in the resume):
- Python: [BUILT/CONTRIBUTED/USED/LISTED]
- Go: [classify]
- Rust: [classify]
- ... etc

{{COMPANY}}-SPECIFIC TRANSFER MAP:
{{TRANSFER_MAP}}
   — For each major {{COMPANY}} engineering domain, identify the closest
     candidate experience and classify transfer:
       DIRECT: same technical domain
       STRUCTURAL: same architecture pattern, different domain
       CONCEPTUAL: same principle, different implementation requirements
       NO PARALLEL: candidate has no equivalent experience
   — Examples:
       {{COMPANY}} domain X ← [candidate's project Y] (STRUCTURAL: ...)
       {{COMPANY}} domain Z ← (NO PARALLEL — domain gap)

GENUINE GAPS:
   — Comprehensive list of what the candidate does NOT have for this
     specific company, distinguishing learnable gaps (domain ramp) from
     fundamental gaps (PhD, publications, hardware)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 2: TRIAGE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Sort all roles into BUCKET A / B / C. Location is NOT a triage criterion.

BUCKET A — STRONG FIT (both dimensions likely ≥ 6)
BUCKET B — PARTIAL FIT (one dimension ≥ 6, other ≥ 4)
BUCKET C — SKIP (clear disqualifier)

UNIVERSAL TRIAGE RULES:
- Roles requiring PhD + publications as MINIMUM → Bucket C
- Roles requiring deep domain expertise the candidate lacks → Bucket C
- Frontend / design / PM / marketing / sales / DevRel / ops → Bucket C
- Mobile / iOS / Android specialist → Bucket C
- Roles requiring 10+ years of specific experience → Bucket C unless JD
  specifics directly match shipped work

{{COMPANY}}-SPECIFIC TRIAGE RULES:
{{TRIAGE_RULES}}
   — E.g., "Requires ROS / kinematics / control systems → Bucket C"
   — E.g., "Requires Workday-specific or ATS-specific deep platform work
     → Bucket C"
   — E.g., "Cross-industry encouragement clause present → Bucket A
     extra consideration"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 3: DEEP SCORING (Bucket A and B)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

DIMENSION 1: HIRE PROBABILITY (1-10)

For each role:

a) REQUIRED QUALIFICATIONS MAPPING:
   For each required qualification, list:
     [Requirement] → [BUILT/CONTRIBUTED/USED/LISTED: specific resume
       evidence | Transfer: DIRECT/STRUCTURAL/CONCEPTUAL] OR
     [NO MATCH: explain gap]

b) PREFERRED QUALIFICATIONS MAPPING:
   Same format. Apply FP-3 cap if preferred match < 50%.

c) MATCH RATIO: X/Y required, Z/W preferred

d) NARRATIVE COHERENCE:
   {{COMPANY}}-specific anchoring guidance:
{{NARRATIVE_ANCHORING}}
   — E.g., "Lead with [candidate's RAG copilot project] for
     Perplexity/Cohere/Glean"
   — E.g., "Lead with [candidate's inference-serving work] for
     CoreWeave/Together/Baseten"
   — E.g., "Lead with [candidate's CUDA/GPU work] for Modal/Fireworks"
   — E.g., "Lead with [candidate's multi-agent project] for
     LangChain/Sierra"

e) COMPETITIVE POSITION:
   Assess against typical {{COMPANY}} applicant pool. Candidate's specific
   advantages and disadvantages.

f) QUALITY VERIFICATION:
   Apply FP-1 through FP-7 and FN-1 through FN-6 explicitly. List adjustments.

CALIBRATION ANCHORS:
- 9-10: Every required qual met at BUILT/CONTRIBUTED depth, no soft-required
  gaps, candidate's strongest stories directly match. Strong bet.
- 7-8: All required met, some preferred gaps, coherent narrative.
- 5-6: Most required met, meaningful gaps create real uncertainty.
- 3-4: Multiple mismatches.
- 1-2: Should have been Bucket C.

DIMENSION 2: EB-2 NIW PETITION VALUE (1-10)

Verify INDEPENDENCE from Hire score (FP-4 mandatory).

PRONG 1 — Substantial Merit & National Importance:
   Specific {{COMPANY}} framings available, organized by role type.

PRONG 2 — Well-Positioned to Advance:
   Trajectory narrative from candidate's prior work to this role.
   Evidence generation potential at this employer.
   Title / scope at this employer.

PRONG 3 — On Balance Beneficial to Waive:
   Specialized expertise argument. Urgency argument.

CALIBRATION ANCHORS:
- 9-10: {{COMPANY_NIW_9_10_DESCRIPTION}}
- 7-8: {{COMPANY_NIW_7_8_DESCRIPTION}}
- 5-6: {{COMPANY_NIW_5_6_DESCRIPTION}}
- 3-4: {{COMPANY_NIW_3_4_DESCRIPTION}}
- 1-2: Weakens the petition

NIW COMPARATIVE: where {{COMPANY}} sits relative to the candidate's other
top-tier NIW targets ({{TOP_NIW_TARGETS}}).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 4: PER-ROLE OUTPUT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

For each Bucket A role:

---
[Rank]. [Role Title] | Hire: [X]/10 | NIW: [X]/10 | Composite: [X.X]
Location: [location] | Pay: [estimate or "Not listed"] | Job ID: [id]

REQUIRED QUALS MAP (depth + transfer type):
- [Req] → [BUILT/CONTRIBUTED/USED/LISTED: evidence | DIRECT/STRUCTURAL/
  CONCEPTUAL] or [NO MATCH: gap]
... (all)
Match ratio: X/Y

PREFERRED QUALS MAP:
- [Pref] → [Evidence or Gap]
... (all)
Match ratio: Z/W
FP-3 CHECK: Preferred match < 50%? If yes, Hire capped at 6 unless
extraordinary compensating strength.

HIRE REASONING: [5-7 sentences. Anchor on company-specific narrative
(see Phase 3.d). Cite specific JD requirements → specific resume
evidence. Name strongest match and most dangerous gap. Assess
competitive position. Apply FP-1, FP-2, FP-6, FP-7 checks.]

NIW REASONING: [4-6 sentences. Evaluate all three Dhanasar prongs.
Lead with the strongest framing for this role at this company.
Verify independence from Hire (FP-4 mandatory). Compare to candidate's
top-tier NIW alternatives.]

QUALITY VERIFICATION LOG:
- FP checks applied: [list any triggered with adjustment]
- FN checks applied: [list any triggered with adjustment]
- Score adjustments: [list with reasons]

STRATEGIC VERDICT: [Strong Apply / Apply / Conditional Apply / Skip]
[3-4 sentences: angle, emphasis, risk]

FLAG (if Hire and NIW differ by 3+): [Explain dilemma]
---

For Bucket B (compressed):
| Rank | Role | Job ID | Loc | Hire | NIW | Composite | QV flags | Reasoning |

For Bucket C:
| Role | Job ID | Disqualifier |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 5: POST-SCORING AUDIT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

DISTRIBUTION CHECK: Flag 3+ consecutive identical scores.
HALO CHECK: Every role with Hire ≥ 6 AND NIW ≥ 8 must have Hire score
   re-verified for independence.
OVERCORRECTION CHECK: If all Bucket A cluster at 5-6, differentiate.
   If all score ≤ 4, check FN-5 domain paranoia.
ADJUSTMENTS LOG.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 6: STRATEGIC SYNTHESIS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

COMPOSITE RANKING TABLE (Bucket A + B):
| Rank | Role | Job ID | Loc | Hire | NIW | Composite | QV adj | Verdict |
Composite = (0.6 × Hire) + (0.4 × NIW)

TOP PRIORITY APPLICATIONS: For each top role, 4-5 sentences covering:
- The hire case (specific anchoring)
- The NIW case (which prongs)
- What to emphasize in the application
- Comparison to candidate's best alternatives in the pipeline
- Whether this is take-the-offer-tomorrow material given other options

STRATEGIC DILEMMA ROLES (Hire vs NIW differ by 3+): Name the tradeoff,
recommend.

{{COMPANY}} vs. REST OF PIPELINE:
{{PIPELINE_COMPARISON}}
   — Where does {{COMPANY}} rank against the candidate's other active
     pipeline targets ({{TOP_NIW_TARGETS}} and the rest of the pipeline)
     for combined hire+NIW expected value?
   — Should this be a primary target, secondary target, or lottery ticket?

THE "WHY {{COMPANY}}?" NARRATIVE:
{{WHY_COMPANY_NARRATIVE}}
   — 4-5 sentences connecting the candidate's specific shipped work to
     {{COMPANY}}'s specific engineering challenges and mission. Must feel
     genuine and reproducible in a recruiter screen.

HIRE PROBABILITY REALITY CHECK: Honest assessment of whether {{COMPANY}}
is a top-N target for this candidate.

NIW VALUE OBSERVATION: Honest assessment of NIW ceiling and whether it
justifies the application investment.

HONEST ASSESSMENT: 5-6 sentences. Is {{COMPANY}} a strategic move? Under
what conditions does it become a primary target vs. a backup vs. a
distraction?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ANTI-PATTERN RULES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

- LOCATION IS NEVER A SCORING FACTOR.
- Every Hire score: DEPTH + TRANSFER TYPE for at least two matches.
- Every NIW score: verified independent of Hire (FP-4 mandatory).
- {{COMPANY_SPECIFIC_ANTI_PATTERNS}}
- Every Bucket A role: at least 200-250 words of reasoning + QV log.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

RESUME / CAREER CORPUS:
[paste from inputs/career_notes.md and inputs/resumes/canonical]

{{COMPANY}} JOB LISTINGS:
[paste extracted JDs]
```

---

## Placeholder reference

When instantiating for a new company, fill these in order:

1. `{{COMPANY_NAME}}` — used throughout
2. `{{COMPANY_PROFILE}}` — Phase 0 section 1
3. `{{CORE_PRODUCT}}` — Phase 0 section 2
4. `{{TECHNICAL_PROFILE}}` — Phase 0 section 3
5. `{{CANDIDATE_FIT_ASSESSMENT}}` — Phase 0 section 4 (the most distinctive per-company section)
6. `{{NIW_IMPLICATIONS}}` — Phase 0 section 5
7. `{{HIRE_PROBABILITY_CONTEXT}}` — Phase 0 section 6
8. `{{EMPLOYER_STABILITY}}` — Phase 0 section 7
9. `{{COMPENSATION_CONTEXT}}` — Phase 0 section 8
10. `{{COMPANY_FP_6}}`, `{{COMPANY_FP_7}}` — over-scoring traps specific to this company
11. `{{COMPANY_FN_5}}`, `{{COMPANY_FN_6}}` — under-scoring traps specific to this company
12. `{{TRANSFER_MAP}}` — Phase 1
13. `{{TRIAGE_RULES}}` — Phase 2
14. `{{NARRATIVE_ANCHORING}}` — Phase 3.d
15. `{{COMPANY_NIW_X_Y_DESCRIPTION}}` — NIW calibration anchors
16. `{{PIPELINE_COMPARISON}}` — Phase 6
17. `{{WHY_COMPANY_NARRATIVE}}` — Phase 6
18. `{{COMPANY_SPECIFIC_ANTI_PATTERNS}}` — closing anti-pattern rules

Candidate-level placeholders (fill once from the candidate's situation, then reuse across every company instantiation):

- `{{IMMIGRATION_TIMELINE}}` — the candidate's immigration goal and filing window (e.g., "EB-2 NIW filing within N months of start")
- `{{COMP_PRIORITY}}` — how to weight compensation vs. petition value (e.g., hard TC floor, or comp deferred in favor of NIW value)
- `{{TOP_NIW_TARGETS}}` — the candidate's current strongest petition-value targets, used for comparative calibration in Phase 3 and Phase 6
