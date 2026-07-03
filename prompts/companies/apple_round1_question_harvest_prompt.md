# DEEP RESEARCH PROMPT — Apple CODING Question Harvest (first-round-focused)

**Role:** {{ROLE_TITLE}} (e.g., AIML – Software Engineer – AI, Evaluation) · **Req:** {{REQ_ID}} · **Org:** Machine Learning and AI → Evaluation org (builds **LLM-as-judge** and eval tooling across Search/Siri/Apple Intelligence) · **Location:** {{LOCATION}} · **Band:** {{LEVEL_BAND}} (e.g., ICT3–ICT4)
**Confirmed first round:** {{INTERVIEW_DATE_TIME}} (45 min), **Webex** + **CoderPad** ("On-Demand Assessment"), one interviewer. The JD demands **exceptional Python.**

> **Single purpose:** harvest, verbatim and exhaustively, **every CODING question that could plausibly appear in this CoderPad screen** — pulled from online reports of Apple ML/SWE interviews, Chinese sources first. This is a CAPTURE task, not an advice task. Output = a deduplicated, frequency-ranked **coding question bank** (with a slim secondary section for non-coding first-round items). Paste this whole prompt into a deep-research assistant (Claude Research, Gemini Deep Research, ChatGPT Deep Research), browsing ON, run all three, then merge. Self-contained.

---

## 0. MISSION

Find and record **as many real, online-documented Apple coding questions as possible** that could surface in this round. Maximize recall: capture every coding problem you can find, even partial/paraphrased (label as such). Then deduplicate, attribute, and rank by **how often each recurs** — recurrence is the highest-value signal. A problem seen in eight 2025 面经 matters more than any single report.

**Two scope rules unique to this coding harvest:**

1. **CODING IS THE TARGET — and the net is wide on purpose.** Apple reuses coding problems across teams and rounds, and forum round-labels are unreliable. So **capture Apple coding problems from ANY round**, but **tag the round each was reported in** and clearly flag the ones confirmed at a **phone screen / 一面 / 电面 / OA / CoderPad**. Those phone-screen-confirmed problems are the bullseye; the rest are realistic possibilities for the same pad. Prioritize **Apple ML / AIML / MLE / SWE** coding pools; the **eval team's practical coding** (Section 3B) is a high-priority subset, not the only target.
2. **REPORTED ONLY.** Never invent, predict, or "fill in" a problem. If you did not find it in a source, it does not enter the bank. (Predicted/likely problems are a separate prompt's job.)

**Non-coding items** (ML/eval concept Qs, resume deep-dive prompts, behavioral) are SECONDARY here: capture them only when reported at a **first round** (一面/电面/OA), keep them brief, and put them in the slim Section 7.5. Do not let them crowd out coding.

---

## 1. ON-TARGET PRIORITY (tag every problem)

- **T1 — Exact/eval-practical:** this role/team, or eval-flavored coding (implement a metric, eval runner, judge-output parsing, tokenizer/detokenizer).
- **T2 — Apple ML/AIML/MLE coding:** any Apple machine-learning / AIML / ML-infra engineering screen.
- **T3 — Apple SWE general coding:** any Apple software-engineering coding problem (Apple's shared coding pool — still very likely to recur).
- **T4 — Apple generic:** Apple coding with no role specificity (include if it adds a distinct problem).

Capture all four. Apple's coding pool is largely shared, so T2–T3 are genuinely predictive of what the interviewer may pull — do not down-rank them just because they aren't from the eval team.

---

## 2. ROUND HANDLING

- **Coding problems:** capture across ALL rounds; record `round-seen` = phone-screen / 一面 / 电面 / OA / onsite / 二面+ / unspecified. Sort and flag so phone-screen/一面/OA-confirmed problems rise to the top, but keep onsite-reported problems in the bank as realistic possibilities (note them as such).
- **Non-coding items (Section 7.5 only):** strict **first round only** (一面/电面/OA). Exclude onsite/later-round non-coding questions.

---

## 3. CODING CATEGORIES (bucket every problem)

**A. Algorithms / data structures** — strings & parsing, arrays, hash maps, two-pointers/sliding window, stacks/queues, linked lists, trees, graphs/BFS/DFS, heaps/priority queues, intervals, sorting, binary search, recursion/backtracking, dynamic programming, tries, math/bit manipulation. Record the LeetCode number/name if identifiable.

**B. Eval / ML-practical coding (HIGH PRIORITY for this role)** — implement a metric (BLEU unigram, exact-match with normalization, precision/recall/F1, edit distance, accuracy/correlation); build a small **evaluation runner / harness**; **parse and aggregate evaluation results** (e.g., JSON/CSV of model outputs → metrics); **deduplicate model outputs**; compute **run-to-run consistency / agreement**; **tokenizer + find logic errors in a detokenize function** (reported for an Apple Services AIML role); rank/score candidate responses (LLM-as-judge style scoring logic).

**C. Coding-adjacent design (if it appears in the pad)** — design a small API/class/service, LRU cache, rate limiter, in-memory store, streaming aggregator, plugin-style metric registry.

**D. Debugging / fix-the-bug / code-reading** — find and fix logic errors, complete a partial function, refactor (JD explicitly values "debugging complex systems," and a detokenize bug-find is already on record).

---

## 4. WHAT TO CAPTURE PER PROBLEM

- **Problem statement — verbatim.** Chinese source → capture **original Chinese AND a faithful English translation.** Source only paraphrases → mark `[paraphrased]`. Do not rewrite or "clean up" the problem.
- **LeetCode #/name** if identifiable (and a link).
- **Pattern/topic** (Section 3A label) and **difficulty** (easy/med/hard).
- **Follow-ups asked** (Apple often probes optimization, complexity, edge cases, scaling — capture these too).
- **Language** used/required if stated (Python expected per JD).
- **round-seen** (Section 2) and **on-target tier** (Section 1).
- **Apple-confidence:** confirmed / likely / unclear.
- **Source:** platform · thread title · URL · date (or "undated").
- **Times-seen:** count of independent sources reporting substantially the same problem.

**Deduplicate:** collapse the same problem into one row, increment Times-seen, list all source URLs/dates. Near-duplicates collapse with a note; distinct problems stay separate.

---

## 5. SOURCE STRATEGY — Chinese first, coding pools emphasized

Search ALL platforms. **Lead with Chinese sources** — highest yield for recent Apple 面经 and 高频题 (high-frequency problems). Search in Chinese, translate faithfully, cite thread + date.

### Tier 1 — Chinese platforms (HIGHEST PRIORITY)
- **一亩三分地 (1Point3Acres)** — `1point3acres.com` / `bbs.1point3acres.com`. Mine the **面经** board AND the **题库 (question database)**; look for Apple **高频题** lists, **算法题**, **一面/电面/OA** tags.
- **牛客网 (Nowcoder)** — `nowcoder.com`. Large 面经 + **真题** (actual past problems); look for Apple 算法/coding 真题.
- **LeetCode-CN** — `leetcode.cn`. Apple company tag, **高频题** sort, Chinese discussion (often fresher than EN).
- **知乎 (Zhihu)** — `zhihu.com`. 苹果一面/电面 coding write-ups.
- **小红书 (Xiaohongshu / RED)** — `xiaohongshu.com`. Recent 面经笔记 with problems.
- **脉脉 (Maimai)** — `maimai.cn`. Anonymous posts that quote pad problems.
- **CSDN / 博客园** — `csdn.net`, `cnblogs.com`. Coding-interview recaps.

**First-round + coding Chinese vocabulary** (how Chinese posters label this content):
`一面` (first round) · `电面` (phone screen) · `初面` (initial) · `OA` / `笔试` (online/written test) · `算法题` (algorithm problem) · `coding 题` · `高频题` (high-frequency problems) · `真题` (actual past problems) · `题库` (question bank) · `面经` (interview experience) · `题目` (problems).

**Chinese search queries (copy verbatim after filling placeholders; vary the year):**
```
苹果 一面 算法题 2026          苹果 电面 coding 真题 2025
苹果 机器学习 高频题            苹果 MLE 电面 算法题
苹果 AIML 一面 题目             苹果 评估 一面 coding
苹果 OA 算法题 面经             苹果 笔试 真题 机器学习
苹果 CoderPad 题 面经           苹果 45分钟 电面 算法
苹果 {{LOCATION_CN}} ML 一面 题     苹果 Python 电面 真题
一亩三分地 苹果 高频题          一亩三分地 苹果 题库 算法
牛客 苹果 机器学习 真题          苹果 software engineer 算法 面经
苹果 BLEU 实现 面试            苹果 tokenizer 面试 题
```

### Tier 2 — English platforms (coding-pool emphasis)
- **LeetCode Discuss + company tag: Apple** — sort by recency; find ML/MLE **phone-screen** problem compilations and "Apple high frequency" lists.
- **LeetCode "Apple" tagged problem set** — the frequency-ordered Apple question list (capture the high-frequency ones).
- **Glassdoor** — Apple "Machine Learning Engineer"/"Software Engineer" → Interview Questions; filter phone screen + {{LOCATION}}.
- **Blind (teamblind.com)** — Apple AIML / eval / "On-Demand Assessment" / CoderPad coding reports.
- **CareerCup / GeeksforGeeks** — Apple coding "interview experience" archives.
- **Reddit** — r/leetcode, r/csMajors Apple phone-screen coding threads.
- **interviewing.io / Exponent / Tryexponent** — Apple coding screen transcripts.

**English search queries (sample — expand):**
```
Apple machine learning engineer phone screen coding question 2025 2026
Apple high frequency leetcode questions
Apple AIML CoderPad "On-Demand Assessment" coding problem
Apple MLE phone screen leetcode discuss
Apple software engineer coding interview question Glassdoor {{LOCATION}}
site:1point3acres.com Apple 高频题 机器学习
site:leetcode.com/discuss Apple machine learning phone screen
implement BLEU / detokenizer / evaluation runner coding interview
```

---

## 6. CAPTURE RULES / GUARDRAILS (follow verbatim)
1. **Reported only.** Every entry traces to a real source. No invented/predicted problems. Unsure it was real → exclude or mark `[uncertain]`.
2. **Verbatim + faithful translation.** Preserve wording; keep original Chinese alongside English; mark `[paraphrased]`; flag uncertain translations.
3. **Coding = all rounds, tagged; non-coding = first round only.** Apply Section 2 exactly. Never silently assume the round — record round-seen and the basis.
4. **Dedupe with frequency, never drop.** One row per problem, Times-seen count, all sources listed.
5. **Attribute everything.** Platform · thread · URL · date on every row ("undated" if none).
6. **Recency.** Prioritize 2024–2026; capture older but date-tag and down-weight.
7. **No fabricated metadata.** Don't invent LeetCode numbers, difficulties, dates, or team labels — "unknown" is valid.
8. **Copyright hygiene.** Capture the PROBLEM STATEMENT and minimal context, then link out. Do NOT paste whole long forum posts or full editorial solutions verbatim.
9. **Conflicts kept.** Disagreements on wording/round → keep both with notes.
10. **Privacy.** No private personal data about interviewers or posters.

---

## 7. REQUIRED OUTPUT FORMAT

**7.1 Top high-frequency Apple coding problems (ranked)** — the centerpiece. Ranked by Times-seen, phone-screen/一面/OA-confirmed first, then T1/T2. ~20–40 rows.

**7.2 Pattern & difficulty rollup** — frequency by topic (e.g., strings/parsing ×N, hash maps ×N, heaps/intervals ×N, trees/graphs ×N, DP ×N, design ×N) and an easy/medium/hard split. This is the study-targeting view: which patterns to drill first.

**7.3 Eval / ML-practical coding subset** (Section 3B) — high relevance for this role, listed separately even if lower frequency.

**7.4 Full coding question bank** — every captured problem, grouped by Category (Section 3A–D), within each sorted by Times-seen then recency. Columns:
`# · Problem (verbatim; original-lang + EN) · LeetCode #/name · Pattern · Difficulty · Follow-ups · round-seen · On-target tier · Apple-confidence · Times-seen · Sources (URLs+dates)`

**7.5 Secondary — non-coding first-round items** (slim) — first-round-only ML/eval concept Qs, resume-deep-dive prompts, and behavioral prompts, each sourced/dated. Keep short.

**7.6 Chinese-source yield note** — which Chinese platforms produced the most, with thread links to the originals.

**7.7 Coverage & gaps** — count of distinct coding problems by tier and by round-seen; where evidence was thin; platforms that returned nothing.

**7.8 Raw sources appendix** — every thread: platform · title · URL · date · language · # problems extracted.

End with a **self-audit**: confirm (a) every problem is sourced (no invented/predicted), (b) coding captured across rounds with round-seen tags and non-coding kept first-round-only, (c) duplicates collapsed with Times-seen, (d) Chinese originals preserved with translations, (e) no full-post/solution copyright dumps.

---

*Run in Claude, Gemini, and ChatGPT independently, then merge into one bank, summing Times-seen across runs. Trust the most recent, most specific, Chinese-corroborated phone-screen/一面/电面/OA reports above all — but keep onsite-reported Apple coding problems in the bank as realistic possibilities for the same shared pad.*
