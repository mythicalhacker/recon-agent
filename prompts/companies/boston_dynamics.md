# Boston Dynamics — Scoring Prompt Instance

**CRITICAL TRIAGE OVERRIDE:** Boston Dynamics explicitly states "We are not able to sponsor visas for this position" on every posting where the visa statement is present (verify this across the current posting batch; a few postings may omit the statement, but BD's company-wide policy is consistent). Per `preferences.json` deal_breakers: "Roles where employer explicitly refuses visa sponsorship AND candidate's work authorization isn't already sufficient" → all BD roles auto-Bucket-C for candidates whose {{WORK_AUTHORIZATION}} requires employer sponsorship.

**Recommendation:** Skip BD entirely unless candidate's immigration status changes (green card, US citizenship, or BD changes its policy). Do not invest deep-scoring time on individual roles.

## Company Profile (brief)

- World leader in mobile robots (Atlas humanoid, Spot quadruped, Stretch warehouse). Founded 1992 (MIT spinout), now owned by Hyundai (acquired Dec 2020 from SoftBank). Headquartered Waltham, MA.
- Commercial focus shifting from research to industrial automation + warehouse logistics. Atlas program announcing major expansion 2024–2026.
- ~1,000+ employees, private (subsidiary of Hyundai Motor Group).

## Core Product

- Atlas — humanoid robot, recently fully-electric (2024), focused on industrial use cases.
- Spot — quadruped robot for inspections (deployed at thousands of sites).
- Stretch — warehouse robot for autonomous trailer unloading and palletizing.

## Technical Profile

- Heavy C++ across the board. Real-time Linux. Robotics middleware (custom, not ROS-default).
- ML stack: PyTorch, ONNX, NVIDIA Triton, distributed training (multi-GPU/multi-node).
- Application stack for fleet management: TypeScript, React, Three.js, Node.js, AWS/GCP, protobuf.
- Robotics-specific: motion planning, behavior trees, FSMs, manipulation, perception, kinematics, real-time controls.

## Candidate Fit Assessment (hypothetical, for completeness)

If visa weren't blocked:
- **STRONG fit candidates** (would be Bucket A): ML Tooling and Infrastructure (Atlas), ML Ops Engineer (Central Software), Staff Full Stack (Spot) — these map well to a candidate whose anchors ({{CANDIDATE_ANCHORS}}) are ML-infrastructure / platform / backend rather than robotics-specific.
- **POOR fit**: Performance/CUDA kernel roles, real-time Linux platform, robotics autonomy, HIL test stands, VR/XR, diagnostics/controls — C++/embedded/robotics-specific gating.

## NIW Implications

NIW value would be **6-8 (moderate-strong)** for the ML platform/infra roles tied to Atlas humanoid commercialization (industrial automation safety + American manufacturing competitiveness). However, this is academic for any candidate who requires sponsorship — the visa block is binding.

## Quality Verification — Visa Block Verification

Visa statement is consistent across BD postings: "We are interested in every qualified candidate who is eligible to work in the United States. However, we are not able to sponsor visas for this position." This is BD's company-wide policy, not role-specific. Postings without the explicit statement are either editorial omissions or recent postings before the boilerplate was added — the underlying policy is the same.

If the candidate genuinely wants to test BD, the action is: contact a BD recruiter to confirm policy on any ambiguous postings BEFORE investing application effort. Do NOT submit applications hoping the visa gate is soft.

## Final Disposition

All BD roles in the current batch → **Bucket C (visa block)**. No deep scoring performed. Surface to user as group-level disposition.
