# Agility Robotics — Scoring Prompt Instance

## Company Profile

- Agility Robotics. Founded 2015 (spinout from Oregon State University). Headquartered Salem, OR; offices in Pittsburgh PA + Fremont CA.
- Product: Digit, bipedal humanoid robot for warehouse work (logistics, palletizing, tote handling).
- 2024–2026: First commercial humanoid deployments (GXO Logistics, Spanx, Schaeffler). Major customer wins; strong Series E ($150M+) momentum.
- ~600 employees (estimated 2026). Private. Investors: DCVC, Playground Global, Hyundai (also owns BD), Bezos Expeditions.

## Visa / H1B

- Visa statement: "All of our roles are U.S.-based. Applicants must have current authorization to work in the United States."
- INTERPRETATION: AMBIGUOUS but PROBABLY workable for H1B. The phrasing "current authorization" typically permits H1B holders (who have valid work auth). Companies that refuse sponsorship use stronger language ("we do not sponsor visas").
- Agility has filed LCAs historically — confirms they sponsor at least some roles.
- ACTION: candidate must clarify with recruiter at first screen. Treat as soft-AMBIGUOUS, not hard-blocked.

## Core Product

- Digit — bipedal humanoid for warehouse tasks.
- RoboFab — Salem-based factory for Digit production.
- Cloud-side fleet management software for customer deployments.

## Technical Profile

- Heavy C++ across robot software stack (modern C++17/20). Python for tooling/ML.
- Robotics middleware: ROS, DDS, custom messaging.
- Robot software platform: behavior coordination, belief state, simulation timing, telemetry.
- ML stack: PyTorch, RL infrastructure, sim-to-real (Mujoco, Isaac Sim, Drake, Gazebo).
- Cloud / Data: Spark, Airflow, AWS (S3, Glue, Athena, EMR), Avro, Parquet, Apache Iceberg, Delta Lake.
- Build/Release: Bazel, CI/CD, Kubernetes, Terraform, SBOMs/signing.
- Hardware Interface: EtherCAT, CAN, Profinet, motor control, embedded systems.

## Candidate Fit Assessment

- **STRONG fit (Bucket A):**
  - Senior Data Engineer — Spark + Airflow + AWS + Python/Java/Scala + vision data pipelines. Maps to [candidate's dataset-ingestion pipelines] + [candidate's large-scale data platform work] + [candidate's cloud data pipeline experience].
  - Staff/Senior Staff Build & Release — Bazel + CI/CD + K8s + Terraform + supply-chain security. Maps to [candidate's ML-platform deployment work] + [candidate's production infrastructure experience].

- **POOR fit (Bucket C — robotics-specific gating):**
  - Senior SE Hardware Interface — real-time embedded firmware, EtherCAT, motor control. Candidate has none.
  - Senior Staff SE Robot Platform — 12+ years robotics, behavior coordination frameworks, belief state. Candidate has {{YEARS_EXPERIENCE}} years and no robotics background.
  - Senior SE Autonomy Core — ROS/DDS, kinematics/dynamics/controls, sim-to-real. Candidate has none.
  - Senior AI Research Engineer — imitation learning on robot hardware, manipulation. Candidate has none.
  - SE Autonomy Behaviors — mobile manipulation on high-DOF robots, behavior trees, kinematics. Candidate has none.

## NIW Implications

- **WAREHOUSE ROBOTICS / LABOR-FORCE 5-7**: Humanoid robots in US warehouses tied to American labor productivity and reshoring. Reasonable but not as strong as AV safety.
- **DATA INFRASTRUCTURE / PLATFORM 6-7**: Roles building the infrastructure powering humanoid deployment inherit moderate NIW value through structural argument.
- Compared to Aurora's AV safety NIW (8-10) or Tesla's Cybercab/FSD NIW (9), Agility is MODERATE — reasonable Prong 1 but less acute.

## Hire Probability Context

- Agility hires from broad robotics + general SWE pool. Senior Data Engineer + Build/Release roles open to FAANG/AV-tier candidates.
- Agility growing fast post-Series E; aggressive hiring through 2026.
- Compensation at the higher end: $175K-$337K base + equity + bonus.

## Employer Stability

- Private, growth-stage. Series E announced Sept 2025. Strong commercial traction (GXO, Spanx).
- Lacking IPO clarity, but no signs of distress. **MODERATE-STRONG** for EB-2 NIW timing.
- Some risk: humanoid market is competitive (Figure, Apptronik, Tesla Optimus). Bet on Agility = bet on humanoid commercialization.

## Compensation Context

- Senior IC: $155K-$273K base.
- Staff: $190K-$337K base.
- Compare each role's posted band against {{TARGET_TC}} at both the floor and the upper bound; note that Senior Staff bands top out around $337K, which is competitive for non-frontier comp.

## Company-Specific FP / FN Triggers

- **FP-6 (HUMANOID DOMAIN INFLATION):** Don't credit the candidate's [adjacent ML-platform experience] as if it transfers to humanoid behavior coordination. Different domain entirely.
- **FP-7 (BRAND HEADLINE INFLATION):** Agility has had viral demos of Digit. Don't inflate Hire scores from brand recognition.
- **FN-5 (DATA-PLATFORM REFRAME):** Senior Data Engineer JD explicitly mentions "vision data pipelines (Images, video, depth)" — this maps to [candidate's computer-vision data ingestion work] + [candidate's video/media data platform experience]. Strong structural transfer.
- **FN-6 (MISSING BUILD-RELEASE PARALLEL):** Build & Release JD asks for "deterministic, reproducible systems" + "policy-driven delivery" + "SBOMs/signing." [Candidate's prior ML/build platform work] may have had similar concerns; recognize the parallel.

## Triage Rules

- Hardware Interface / motor control / firmware → Bucket C (no transferable experience)
- Behavior coordination / belief state / robotics middleware → Bucket C (domain depth)
- Motion planning / manipulation / kinematics → Bucket C
- Data Engineering / Build & Release / general platform → Bucket A candidates
