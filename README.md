# recon-agent

A prompt pack + workspace scaffold for **AI-driven job-market reconnaissance**: point an LLM agent (Claude, ChatGPT, etc.) at a target company and get verbatim-extracted job descriptions, two-dimensional role scoring, cross-company rankings, and drafted application answers — with strict anti-hallucination guardrails.

## What's in the box

| Prompt | Purpose |
|--------|---------|
| `prompts/extraction.md` | Verbatim JD field extraction from careers-page browser tabs — no paraphrasing, sponsorship-signal classification, location dedup |
| `prompts/scoring.md` | Two-dimensional scoring methodology: **Hire probability** × a user-defined **Strategic value** dimension, with composite weighting and failure-pattern checks |
| `prompts/scoring_template.md` | Parameterized master scoring prompt — fill in `{{PARAMS}}` (candidate anchors, comp policy, filing window) to instantiate for any company. Supports visa/immigration-aware scoring as an optional dimension |
| `prompts/scoring_instantiation_guide.md` | 15–30 min procedure to research a new company and instantiate the template |
| `prompts/guardrails.md` | 21-rule QC preamble: independent scoring, anti-sycophancy, evidence grounding, output hygiene |
| `prompts/application_triage.md` | Drafting answers to open-ended application questions |
| `prompts/companies/` | Worked examples: instantiated scoring prompts (Aurora, Agility Robotics, Boston Dynamics), a Workday extraction prompt (Tesla), and an interview-question harvesting prompt (Apple) |

## Workspace layout

The prompts read from / write to a conventional workspace (all gitignored — these hold *your* data):

```
inputs/       # you provide: resume, personal_info.json, preferences.json, companies/*.txt
scraped/      # extracted JDs per company/role
scored/       # scoring output per role
drafts/       # drafted application answers
ranked.csv    # master cross-company ranking
runs/         # per-run logs
```

## Pipeline

```
discovery → JD extraction → scoring → ranking → application drafting
```

Run each stage by giving your agent the matching prompt plus your `inputs/`. Company-specific prompts are instantiated once (see the instantiation guide) and reused for every batch.

## Submission policy

**Drafts only.** Nothing here submits applications. You review what lands in `drafts/` and submit through your normal flow.

## License

MIT — see [LICENSE](LICENSE).
