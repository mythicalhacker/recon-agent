# Aurora Tech — Scoring Prompt Instance

## Company Profile

- Aurora Innovation Inc. (NASDAQ: AUR). Founded 2017 by Chris Urmson (ex-Google self-driving), Sterling Anderson (ex-Tesla Autopilot), Drew Bagnell (ex-Uber ATG). Public via SPAC merger Nov 2021.
- Focus: Aurora Driver — autonomous self-driving system for commercial trucking (Class 8) and ride-hail.
- Q1 2026: Commercial driverless freight on Texas I-45 corridor (Dallas–Houston) live since April 2024, expanding routes. Strategic partners: Volvo Trucks, PACCAR, Continental, FedEx, Werner, Schneider, Uber Freight.
- ~1,800 employees. Headquartered Mountain View + Pittsburgh + Bozeman.

## Visa / H1B

- Visa sponsorship not addressed in JD postings → assume standard policy.
- Aurora is publicly known to sponsor H1Bs (multiple LCAs filed historically). Default assumption: NOT a hard block.
- ACTION: candidate should confirm with recruiter at first screen.

## Core Product

- Aurora Driver — full self-driving stack (perception, behavior planning, controls) running on Class 8 trucks, designed to be vehicle-agnostic.
- Commercial trucking is current revenue path; passenger ride-hail (with Uber) is longer-term.
- Safety case rests on extensive offline testing infrastructure ("flight simulator" framing) and HIL/sim before public roads.

## Technical Profile

- Heavy C++ across autonomy stack. Python for tooling/ML pipelines. Go for cloud services.
- ML stack: PyTorch, TensorFlow, JAX, CUDA, TensorRT, NVIDIA Triton, ONNX. Multi-GPU/node distributed training.
- Cloud: AWS, GCP, Azure. Kubernetes + Bazel + Terraform.
- Robotics-specific: motion planning, behavior planning, state estimation, trajectory optimization, RL, IL.
- Distinct ROLES that DO NOT require AV-domain depth: Platform Infrastructure (OTI), Aurora Services Engineering (fleet management backend), Build/Release, MLDE Labels Platform, Performance Engineering.

## Candidate Fit Assessment

- **STRONG fit (Bucket A):**
  - Aurora Services Engineering Staff — Go + Python + C++ + gRPC + K8s + AWS + Postgres/Redis. Maps directly to [candidate's ML platform backend work], [candidate's large-scale production services experience], and [candidate's Go orchestration project].
  - Platform Infrastructure Staff (OTI) — distributed compute + cloud + workflow management. Maps to [candidate's ML platform work] and [candidate's backend infrastructure experience].
  - MLDE Labels Platform — backend services + ML Ops + Cloud + K8s + C++/Python. Strong fit for backend/ML-ops profiles.
  - Continuous Learning Staff — Python/C++ + cloud + foundation models + RLHF. Maps to [candidate's GenAI/RAG project] and [candidate's ML platform work].
  - Behavior Planning ML Platform SE II — distributed training pipelines + onboard ML inference. Maps to [candidate's distributed GPU training infrastructure] and [candidate's model-serving/inference deployment experience].

- **MODERATE fit (Bucket B):**
  - Functional Architecture — modern C++ + embedded + networking. Penalize if C++ appears listed-only on the candidate's resume without depth signals.
  - Performance and Optimization Staff — C/C++ Linux kernel + eBPF + perf. Heavy C++ depth gate; downgrade unless Linux kernel internals appear on the resume.

- **POOR fit (Bucket C):**
  - Behavior Planning SE — motion planning algorithms (cost function design, optimization, sampling-based) are a gating skill; Bucket C unless present on the resume.
  - Manager HIL Platform — manager role with substantial management experience required. Bucket C for IC-track candidates.

## NIW Implications

- **AV / SAFETY framing 8-10**: Aurora's commercial driverless freight on public US roads is unambiguously safety-critical national-importance work. ATA estimates 80,000-pound trucks involved in 5,700+ US fatalities annually; AV trucking has clear public-welfare hook. Strong Prong 1.
- **PLATFORM/INFRA 7-8**: Roles building infrastructure that supports the autonomy stack inherit much of the AV-safety NIW value through structural argument.
- **FLEET MGMT / TERMINAL OPS 6-7**: Operational systems that enable commercial fleet at scale — bona fide but more derivative.
- **ML PLATFORM / DATA 7-8**: Strong NIW for roles directly powering autonomy model training and evaluation.

## Hire Probability Context

- Aurora hires from FAANG, Waymo, Cruise, Argo AI alumni. Senior IC bar is real.
- Strong cultural emphasis on "platform-as-a-product" (per HIL Manager JD). If the candidate has [end-to-end internal platform project], that is a strong story here.
- Behavior Planning roles weighted toward robotics PhD or industry AV experience — candidates without that background are at a material disadvantage.
- Backend / platform / ML-ops roles open to big-tech-tier production engineers — candidates with that profile are competitive.

## Employer Stability

- Public company, $1.4B cash + investments as of Q4 2025. Burn rate ~$170M/qtr. Runway through 2027 without further capital.
- Recently grew commercial freight footprint (Houston added Q4 2025). Layoffs: small ~3% workforce reduction Sept 2025.
- **STABLE for EB-2 NIW timing** — a {{NIW_FILING_WINDOW}} filing window from start date is comfortable.

## Compensation Context

- Staff IC: $189K-$303K base + bonus + equity. Compare against {{TC_PREFERENCE}}; apply any flexibility rules from {{CANDIDATE_PREFERENCES}}.
- Mid-Senior IC: $126K-$201K base. Compare against {{BASE_PREFERENCE}}; likely below staff-level base expectations at the floor.
- Senior Staff: same Staff band $189K-$303K (PeO Senior Staff is $189K-$303K).

## Company-Specific FP / FN Triggers

- **FP-6 (AV-DOMAIN INFLATION):** Don't credit candidate for "knows ML at production scale" as if it equals Behavior Planning expertise. Behavior planning needs motion planning algorithms, not just ML.
- **FP-7 (BRAND-PRESTIGE INFLATION):** Aurora prestige is moderate. Don't inflate scores from "I want to work on self-driving."
- **FN-5 (MISSING PLATFORM-AS-PRODUCT REFRAME):** Aurora's HIL Manager JD explicitly emphasizes "platform-as-a-product where customers are other engineers" — if the candidate has built an internal platform serving engineer-customers ([candidate's platform project]), recognize this structural parallel.
- **FN-6 (MISSING GO PARALLEL):** Aurora Services Engineering uses Golang as primary stack. A substantial Go systems project ([candidate's Go project]) is rare on resumes for this role family — strong differentiator.

## Triage Rules

- Behavior Planning roles requiring motion planning algorithms → Bucket C
- Manager-track roles → Bucket C for IC-track candidates
- Functional Architecture (C++ embedded) → Bucket B if C++ depth is a resume gap
- Backend / platform / ML platform / Continuous Learning / Services → Bucket A candidates
