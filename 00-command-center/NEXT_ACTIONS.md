# Command Center — NEXT_ACTIONS.md

**Current Mission:** Build an autonomous venture studio that repeatedly discovers, validates, and launches businesses — each one requiring under 5 hours/week of Ryan's time after stabilization.

**Current Phase:** Phase 1 — Design the Studio

---

## This Week's Priority

Experiment 001 (AI Lead Follow-Up Service) is IN PROGRESS. Gate 1 passed 2026-07-10.

**Ryan's next move:** Run 3 contractor demos (Gate 2). Screen-share the Mike Thompson conversation in GHL (AI Business Lab Demo Account). Use the interview guide. Record verbatim answers. Gate 2 pass = 2 of 3 strong interest.

Everything else is parked until Gate 2 results come back.

**Gate 2 checklist:**
- [ ] Identify 3 contractors (warm network — Throttled Up clients or known contacts)
- [ ] Run demo 1 — fill in GATE_2_INTERVIEW_GUIDE.md copy
- [ ] Run demo 2
- [ ] Run demo 3
- [ ] Bring verbatim answers back to Lead Engineer
- [ ] Start A2P brand registration in GHL (parallel action)

---

## Open Decisions

| # | Decision | Owner | Status |
|---|----------|-------|--------|
| 1 | Approve VENTURE_STUDIO_MANIFESTO.md | Ryan | CLOSED — approved 2026-07-09 |
| 2 | Approve the PR (`feature/import-agent-library`) and merge | Ryan | CLOSED — merged 2026-07-09 |
| 3 | Experiment Zero | Ryan | CLOSED — complete 2026-07-09. Next: select Experiment 001 idea. |

---

## Assumption Tests

**Assumption 3 — COMPLETE (Experiment Zero):** "The studio can run a full validation cycle with under 2 hours of Ryan's time."
- Result: Validated (planning phase). Execution phase not run. Business not pursued.
- Record: `04-experiments/EXPERIMENT_ZERO.md`, `09-lessons/experiment-zero/`

**Assumption 1 — PENDING:** "Businesses with an urgent legal fear will buy a self-serve monitoring product without a sales call."
- Original test vehicle: ADA Compliance Monitoring — retired (Experiment Zero used this idea to test the process, not the market)
- New test vehicle: TBD — select as part of Experiment 001 or 002 decision

**Assumption 2 — PENDING:** "Contractors will pay for AI to respond to leads they're already losing."
- Test vehicle: AI Lead Follow-Up Service (Track A)
- Method: Walk 3 contractors through a live GHL demo, ask for verbal commitment
- Signal: At least 1 asks "how do I sign up?" before the demo ends

---

## Agent Queue

| Agent | Task | Status |
|-------|------|--------|
| Chief of Staff | Route Experiment 001 after Ryan selects idea | WAITING ON RYAN |
| Newsletter Editor | Draft Issue 001 — "We Are Building an Autonomous Venture Studio" | QUEUED — activate when Experiment 001 launches |
| Historian | Write decision record for venture studio reframe | QUEUED |

---

## Needs Ryan

- [ ] Select Experiment 001 idea from `01-business-ideas/COMBINED_COMPARISON.md`

---

## Scoring Framework (Updated)

Rate each idea 1–5 on 10 criteria. Four criteria weighted at 1.5x:

| Criterion | Weight | Description |
|-----------|--------|-------------|
| C1 Startup cost | 1x | 5 = near zero |
| C2 AI automation potential | 1.5x | 5 = almost fully automated |
| C3 Speed to first dollar | 1.5x | 5 = first sale within 2 weeks |
| C4 MRR potential | 1x | 5 = $10k+/month ceiling |
| C5 Competition | 1x | 5 = low competition |
| C6 Difficulty | 1x | 5 = easy to execute |
| C7 Scalability | 1x | 5 = scales without Ryan |
| C8 Founder advantage | 1.5x | 5 = Ryan has unique edge no competitor has |
| C9 CS burden | 1x | 5 = very low client service burden |
| C10 Dependence on Ryan | 1.5x | 5 = delivery requires zero Ryan involvement |

**Weighted total = (C1+C4+C5+C6+C7+C9) + (C2+C3+C8+C10) × 1.5**
Max possible: 60

---

## Pipeline Summary

| Rank | Idea | Score |
|------|------|-------|
| 1 | AI Content Subscription (GBP + Blog + Social) | 51 |
| 2 | AI Local SEO Subscription (Throttled Up Productized) | 49.5 |
| 3 | AI Lead Follow-Up Service (GHL-Based) | 47.5 |
| 4 | AI YouTube Script + Short-Form Video System | 47 |
| 5 | AI Competitive Intelligence Reports | 45 |
| 6 | AI Bid/Proposal Optimization (Tulboxx-Adjacent) | 44.5 |
| 7 | AI Reputation Management Subscription | 44 |
| 8 | Tulboxx White-Label / Reseller | 44 |
| 9 | White-Label AI Marketing System for Agencies | 44 |
| 10 | Trades Newsletter with Paid Tier + Sponsorships | 43 |
| 11 | Niche Affiliate Media Site | 41 |
| 12 | Outta the Weeds Digital Course + Paid Community | 40.5 |
| 13 | OTW Framework Licensing to Business Coaches | 39 |
| 14 | Done-in-a-Day AI Implementation Sprint | 38.5 |
| 15 | Trades Business OS — GHL Snapshot + Setup | 37.5 |

---

## Activity Log

### 2026-07-09 — Claude Code

**What I did:** Set up initial repo structure — README, AGENTS.md, CLAUDE.md, command center, all three starter agent files, and business idea template.

**What changed:** Repository scaffolded from scratch.

**What I recommend next:** Ryan creates a GitHub repo at github.com/new, pushes this folder, then assigns the first task to Business Research Agent via NEXT_ACTIONS.md Agent Queue.

**Files touched:** All initial files.

**Needs Ryan:** Business model decision (see Open Decisions above).

---

### 2026-07-09 — Chief of Staff

**What I did:** Researched, scored, and documented all 15 business ideas against a 10-criterion weighted scoring framework. Identified the top 5 finalists. Wrote the decision brief comparing finalists and framing the launch strategy choice. Updated the command center to reflect research completion.

**What changed:**
- Created `01-business-ideas/IDEA_PIPELINE.md` — all 15 ideas scored and sorted highest to lowest. Each includes full scoring table, customer, problem, offer, pricing, revenue math, startup time, human work before and after stabilization, AI agent tasks, largest risk, 7-day validation test, and a skeptic's note.
- Created `01-business-ideas/TOP5_DECISION_BRIEF.md` — summaries of each finalist, comparison table, core trade-offs, bundle opportunities, and the exact decision Ryan needs to make.
- Updated `00-command-center/NEXT_ACTIONS.md` — open decisions and agent queue updated to reflect research complete status. Pipeline summary table added.

**What I recommend next:** Ryan reads the decision brief (not the pipeline — the brief). Then answers the three open decisions above. Once a strategy is chosen, Phase 2 begins: build the offer, define the sales process, and close the first client.

**Files touched:**
- `01-business-ideas/IDEA_PIPELINE.md` (created)
- `01-business-ideas/TOP5_DECISION_BRIEF.md` (created)
- `00-command-center/NEXT_ACTIONS.md` (updated)

**Needs Ryan:** Choose launch strategy A, B, or C from the decision brief.

---

### 2026-07-09 — Chief of Staff (Clean Slate Research)

**What I did:** Ran a second, fully independent research track with founder-history bias eliminated. Generated 30 business ideas across 10 categories without reference to Ryan's existing companies, industries, audiences, or software. Scored all 30 on 10 business-quality criteria (no founder advantage). Ran a separate Ryan fit analysis on the top 10. Wrote full profiles for all top 10. Created a combined comparison document synthesizing both tracks.

**What changed:**
- Created `01-business-ideas/CLEAN_SLATE_PIPELINE.md` — all 30 ideas scored; top 10 with full profiles including Ryan fit analysis; ideas 11-30 as a ranked scored table.
- Created `01-business-ideas/CLEAN_SLATE_TOP5.md` — readable brief on the top 5 clean-slate finalists, formatted identically to the Track A brief.
- Created `01-business-ideas/COMBINED_COMPARISON.md` — cross-track synthesis: normalized scores for both tracks, where they agree and diverge, recommended 3-test validation sequence, and an honest answer to whether the best opportunity is inside or outside Ryan's current expertise.

**What I recommend next:** Ryan reads `COMBINED_COMPARISON.md` before making any decision. It costs nothing to run all three validation tests simultaneously — the combined comparison recommends doing exactly that before choosing a track or strategy.

**Files touched:**
- `01-business-ideas/CLEAN_SLATE_PIPELINE.md` (created)
- `01-business-ideas/CLEAN_SLATE_TOP5.md` (created)
- `01-business-ideas/COMBINED_COMPARISON.md` (created)
- `00-command-center/NEXT_ACTIONS.md` (updated — this entry)

**Needs Ryan:** Read `COMBINED_COMPARISON.md`. The open decisions above remain unchanged — no decision should be made until Ryan reviews both tracks side by side.

---

### 2026-07-09 — Chief of Staff (Agent Library Import)

**What I did:** Cloned the msitarzewski/agency-agents repository. Restructured `02-agents/` into four subdirectories (library/, active/, custom/, retired/). Moved our three custom agents to custom/ with git history preserved. Imported all 276 upstream agent files. Created AGENT_INDEX.md covering every agent with relevance ratings. Created SELECTION_GUIDE.md with full lifecycle procedures. Activated 7 library agents for Phase 1. Updated the active roster.

**What changed:**
- `02-agents/` restructured — four subdirectories created: library/, active/, custom/, retired/
- `02-agents/custom/` — chief-of-staff.md, business-research.md, newsletter-editor.md moved here (git history preserved)
- `02-agents/library/agency-agents/` — 276 files imported from upstream (all directories and files preserved as-is)
- `02-agents/library/AGENT_INDEX.md` — created; covers all 276 files, grouped by department, rated High/Medium/Low for AI Business Lab relevance, overlap flags documented
- `02-agents/library/SELECTION_GUIDE.md` — created; full search, evaluate, customize, activate, and retire procedures; activation limit set at 15
- `02-agents/active/ACTIVE_ROSTER.md` — created; 10 active agents listed (3 custom + 7 library); activation queue for Phase 2 included
- `02-agents/active/` — 7 library agents copied here: business-strategist, offer-lead-gen-strategist, trend-researcher, outbound-strategist, pricing-analyst, proposal-strategist, customer-success-manager
- `vendor-licenses/agency-agents-LICENSE` — MIT license from upstream preserved verbatim
- `00-command-center/NEXT_ACTIONS.md` — Agent Queue updated with 3 library agent tasks queued

**What I recommend next:** Ryan reads ACTIVE_ROSTER.md (under 2 pages) to confirm the 7 activated agents make sense before merging the PR. Once the PR is merged, the first tasks to assign are: Pricing Analyst on the $297/$497/$750 analysis, and Business Strategist on the A/B/C strategy evaluation — both can run in parallel while Ryan makes the strategy decision.

**Files touched:**
- `02-agents/custom/chief-of-staff.md` (moved)
- `02-agents/custom/business-research.md` (moved)
- `02-agents/custom/newsletter-editor.md` (moved)
- `02-agents/library/agency-agents/` (276 files created)
- `02-agents/library/AGENT_INDEX.md` (created)
- `02-agents/library/SELECTION_GUIDE.md` (created)
- `02-agents/active/ACTIVE_ROSTER.md` (created)
- `02-agents/active/` (7 agent files added)
- `vendor-licenses/agency-agents-LICENSE` (created)
- `00-command-center/NEXT_ACTIONS.md` (updated)

---

### 2026-07-09 — Chief of Staff (Architecture Review)

**What I did:** Implemented pre-merge architectural improvements. Reduced active roster from 7 to 3. Added registry, principles, librarian, knowledge base, and first workflow definitions.

**What changed:**
- `02-agents/active/ACTIVE_ROSTER.md` — rewritten; 3-agent core team only; 6 agents returned to dormant
- `02-agents/active/` — 6 agents removed (originals remain in library/): customer-success-manager, offer-lead-gen-strategist, outbound-strategist, pricing-analyst, proposal-strategist, trend-researcher
- `02-agents/custom/librarian.md` — new permanent knowledge role created
- `02-agents/custom/project-manager.md` — new core team member created (based on library/project-management/project-manager-senior.md)
- `02-agents/AGENT_REGISTRY.md` — queryable agent metadata database created (10 agents evaluated)
- `00-command-center/OPERATING_PRINCIPLES.md` — 11-principle system constitution created
- `00-command-center/KNOWLEDGE_BASE.md` — institutional memory initialized with 5 entries
- `03-workflows/README.md` — workflow philosophy and index created
- `03-workflows/VALIDATE_BUSINESS_IDEA.md` — first defined workflow, ready to run
- `AGENTS.md` — updated to reflect new philosophy, directory structure, and core team

**What I recommend next:** Ryan merges the PR. The first workflow to run is VALIDATE_BUSINESS_IDEA — trigger it by selecting one idea from COMBINED_COMPARISON.md.

**Files touched:** All files listed above.

**Needs Ryan:** Merge the PR. Then select the first idea to validate from COMBINED_COMPARISON.md.

**Needs Ryan:** Review `02-agents/active/ACTIVE_ROSTER.md` and confirm the 7 activated agents before merging the PR. No decisions required — just a sanity check.

---

### 2026-07-09 — Chief of Staff (Venture Studio Reframe)

**What I did:** Implemented the strategic reframe from "build one business" to "autonomous venture studio." Created the manifesto, Intelligence Department (Historian, Pattern Analyst, Knowledge Curator), 09-lessons/ directory structure, Experiment Zero, department structure, and reframed the three validation tests as assumption tests.

**What changed:**
- `00-command-center/VENTURE_STUDIO_MANIFESTO.md` (created — constitutional document, pending Ryan approval)
- `02-agents/custom/historian.md` (created — records decisions and post-mortems)
- `02-agents/custom/pattern-analyst.md` (created — monthly pattern identification)
- `02-agents/custom/knowledge-curator.md` (created — keeps agent definitions current)
- `02-agents/departments/intelligence/README.md` (created)
- `02-agents/departments/research/README.md` (created)
- `02-agents/departments/operations/README.md` (created)
- `02-agents/departments/sales/README.md` (created)
- `09-lessons/` (created — 5 subdirectories: decisions, experiments, post-mortems, pattern-reports, prompt-quality)
- `04-experiments/EXPERIMENT_ZERO.md` (created — meta-experiment testing the studio's own process)
- `00-command-center/NEXT_ACTIONS.md` (updated — mission reframed, decisions updated, assumption-based test framing)

**What I recommend next:** Ryan reviews and approves VENTURE_STUDIO_MANIFESTO.md. Then merges the PR. Then says "Start Experiment Zero." The studio runs the first full validation cycle autonomously from there.

**Files touched:** All listed above.

**Needs Ryan:** Approve VENTURE_STUDIO_MANIFESTO.md. It is not in effect until Ryan reviews it.

---

### 2026-07-09 — Lead Engineer (Architecture Freeze v1.0)

**What I did:** Executed Architecture Freeze v1.0. Created 25 files across 8 new directories. All committed to `feature/import-agent-library` at commit 50f9a9e.

**What changed:**
- `10-architecture/ADR-0001-repository-as-organizational-state.md` (created)
- `10-architecture/ADR-0002-roles-defined-by-documents-not-models.md` (created)
- `00-command-center/ARCHITECTURE_FREEZE_v1.md` (created -- Three Laws, Architecture Budget, frozen structures)
- `00-command-center/PARKING_LOT.md` (created -- 5 seed entries: dashboard, orchestration, Intelligence Dept, weekly cadence, maturity levels)
- `00-command-center/CHIEF_ARCHITECT/` (5 files: README, DESIGN_PHILOSOPHY, QUESTIONS_I_ALWAYS_ASK, REVIEW_PROCESS, COMMON_FAILURE_PATTERNS)
- `00-command-center/LEAD_ENGINEER/` (5 files: README, ENGINEERING_PHILOSOPHY, IMPLEMENTATION_CHECKLIST, CODING_STANDARDS, DECISIONS_NOT_TO_BUILD)
- `00-command-center/FOUNDER/` (5 files: README, INVESTMENT_CRITERIA, KILL_CRITERIA, DECISION_RULES, RISK_TOLERANCE)
- `11-review/` (README + 5 subdirectories: pending/, completed/, architecture/, business/, engineering/)

**What I recommend next:**
1. Ryan reads and approves `00-command-center/VENTURE_STUDIO_MANIFESTO.md`
2. Ryan merges PR #1 (`feature/import-agent-library` -> main)
3. Ryan says "Start Experiment Zero"

**Files touched:** All 25 files listed above.

**Needs Ryan:** Approve manifesto. Merge PR #1. Say "Start Experiment Zero."

---

### 2026-07-09 — Lead Engineer (Receipt + Definition of Done patterns)

**Claimed:** Apply Open Engine implementation patterns (receipts, definition of done, stop conditions) to the workflow template and trail format — without changing the frozen architecture.

**Definition of Done:** AGENTS.md trail format and VALIDATE_BUSINESS_IDEA.md both updated with the three patterns. Committed and pushed.

**What I did:** Updated AGENTS.md trail format to require a "What I did NOT do and why" receipt field and explicit "Stop condition" field. Updated all five steps of VALIDATE_BUSINESS_IDEA.md with explicit Definition of Done and Stop Condition for each step.

**What I did NOT do and why:** Did not create a ticket queue or claim-lock system. No evidence of concurrent agent collision yet — that pattern waits for Parking Lot review. Did not write ADR-0003. The principle (work moves through state, not conversations) is already covered by ADR-0001; a new ADR needs a concrete decision gap to encode, not a restatement.

**Files touched:**
- `AGENTS.md`
- `03-workflows/VALIDATE_BUSINESS_IDEA.md`

**Stop condition (if any):** None — full scope completed.

**Needs Ryan:** None. Next action is still: approve manifesto, merge PR #1, say "Start Experiment Zero."

---

### 2026-07-09 — Lead Engineer (Experiment Zero: Steps 2-4)

**Claimed:** Run Experiment Zero Steps 2-4 for ADA Compliance Monitoring. Produce validation plan for Ryan's Step 5 approval.

**Definition of Done:** MARKET_RESEARCH.md, COMPETITOR_ANALYSIS.md, OFFER_DESIGN.md, and VALIDATION_PLAN.md all exist in `04-experiments/experiment-zero/` with specific, evidence-based content. RYAN_TIME_LOG.md template created. EXPERIMENT_ZERO.md status updated.

**What I did:** Wrote MARKET_RESEARCH.md with ADA lawsuit data (4,600+ federal suits in 2023, Seyfarth Shaw), buyer profile (5-50 employee businesses in restaurant/retail/healthcare/legal), and pain evidence (Robles v. Domino's, Winn-Dixie, serial plaintiff mechanics, $25,000-$50,000 average settlement). Wrote COMPETITOR_ANALYSIS.md covering 7 competitors with real pricing: accessiBe ($490/yr overlay), AudioEye ($49/mo overlay), UserWay ($49/mo overlay), Pope Tech ($20-150/mo monitoring), Deque axe Monitor ($279/mo), Siteimprove ($250+/mo), BoIA ($300-1,000/mo). Identified the positioning gap: monitoring-only at $99/month with plain-language reports does not exist in this market. Wrote OFFER_DESIGN.md with offer name (ClearPath ADA Monitor), two tiers ($99/mo Solo, $179/mo Multi), plain-language report differentiator, and free-scan acquisition mechanic. Wrote VALIDATION_PLAN.md targeting owners/managers at 5-50 employee businesses in high-lawsuit industries via 100 cold emails with personalized free scan reports over 7 days. Success = 3+ genuine interest replies.

**What I did NOT do and why:** Did not build any scanning infrastructure, email system, or landing page. The validation plan calls for manual execution first — building before validation signal is the failure mode the studio exists to prevent. Did not select specific prospects or write the email — that is Step 6, which requires Ryan's approval of this plan first.

**Files touched:**
- `04-experiments/experiment-zero/MARKET_RESEARCH.md` (created)
- `04-experiments/experiment-zero/COMPETITOR_ANALYSIS.md` (created)
- `04-experiments/experiment-zero/OFFER_DESIGN.md` (created)
- `04-experiments/experiment-zero/VALIDATION_PLAN.md` (created — pending Ryan approval)
- `04-experiments/experiment-zero/RYAN_TIME_LOG.md` (created — template for Ryan to fill in)
- `04-experiments/EXPERIMENT_ZERO.md` (updated — status changed to IN PROGRESS)
- `00-command-center/NEXT_ACTIONS.md` (updated — Open Decisions table updated, this entry added)

**Stop condition (if any):** None encountered. The market research is substantive. The offer is differentiated. The validation plan is specific. Ready for Ryan's review.

**Needs Ryan:**
- [ ] Read `04-experiments/experiment-zero/VALIDATION_PLAN.md` and approve or amend — this is Step 5. Approval authorizes Step 6 (outreach message design).
- [ ] Log your time for Step 1 (idea selection) in `04-experiments/experiment-zero/RYAN_TIME_LOG.md`
- [ ] One pre-test action before Step 6: run one sample scan on any business website using the free axe DevTools Chrome extension or Google Lighthouse, screenshot the results, and confirm the format is usable as a report. This takes 10 minutes and confirms the mechanic works before we design the email around it.

---

### 2026-07-09 — Lead Engineer (Experiment Zero: Step 5 Revision per Issue #4)

**Claimed:** Revise Experiment Zero Step 5 documents per GitHub Issue #4. Six material issues to fix.

**Definition of Done:** VALIDATION_PLAN.md (v2), MARKET_RESEARCH.md (corrected), and OFFER_DESIGN.md (repositioned) all updated. All six issues from Issue #4 addressed. Committed and pushed. Comment posted on Issue #4.

**What I did:**
- Fix 1: Removed "ADA compliance monitoring" product framing across all three documents. Replaced with "website accessibility monitoring." Added required disclaimer in OFFER_DESIGN.md and VALIDATION_PLAN.md.
- Fix 2: Corrected three errors in MARKET_RESEARCH.md. Removed Winn-Dixie citation (11th Circuit reversed). Corrected DOJ April 2024 rule scope (Title II only, not private businesses). Added source citations to all statistics and a Sourced Fact Table flagging which claims are approved for marketing copy.
- Fix 3: Removed manual scanning from Ryan's task list. VALIDATION_PLAN.md now assigns batch scanner build to Lead Engineer as a pre-Day-0 task. Ryan's time recalculated at 2h10m max without scanning.
- Fix 4: Removed recommendation to use Ryan's primary email account. VALIDATION_PLAN.md now requires a dedicated sending domain, new mailbox, SPF/DKIM/DMARC setup, 7-day warm period, and hosted report links instead of PDF attachments.
- Fix 5: Replaced binary success/failure with a full funnel table (delivered, opened, replied, genuine interest, calls, trials, concrete commitments). Added strong go signal (1 concrete commitment), moderate go signal (3+ interest, no commitment), and failure classification by type (channel/message/offer).
- Fix 6: Changed outreach hook from fear-based ("You have violations that could expose you to a lawsuit") to factual version ("We found [N] accessibility issues — free report"). Added rationale explaining why factual version is tested first.
- Updated offer name: ClearPath ADA Monitor → ClearPath Accessibility Monitor.

**What I did NOT do and why:** Did not build the batch scanner script — that is a separate Lead Engineer task before Day 0, tracked in the pre-test checklist in VALIDATION_PLAN.md. Did not reduce prospect count — 100 is still appropriate; the workload issue was Ryan doing manual scanning, not the total volume. Did not close Issue #4 — Ryan confirms resolution.

**Files touched:**
- `04-experiments/experiment-zero/MARKET_RESEARCH.md` (corrected — errors fixed, Sourced Fact Table added)
- `04-experiments/experiment-zero/OFFER_DESIGN.md` (repositioned — product language updated, disclaimer added)
- `04-experiments/experiment-zero/VALIDATION_PLAN.md` (v2 — all six fixes applied)
- `00-command-center/NEXT_ACTIONS.md` (this entry)

**Stop condition (if any):** None — full scope completed.

**Needs Ryan:**
- [ ] Review VALIDATION_PLAN.md v2 on branch `agent/experiment-zero` and approve or request further changes (Step 5 gate)
- [ ] Confirm Issue #4 is resolved or note remaining concerns

---

### 2026-07-09 — Outbound Strategist (Experiment Zero: Step 6)

**Claimed:** Write the cold email, subject line variants, and follow-up sequence for Experiment Zero.

**Definition of Done:** OUTREACH_DRAFT.md exists with three subject line variants, the primary cold email (under 150 words), one follow-up (under 80 words), a merge field reference table, and sending notes including subject line recommendation, send time, and plain-text rationale.

**What I did:** Wrote three subject line variants (A: free report for [DOMAIN] — recommended; B: we scanned [BUSINESS_NAME]; C: [ISSUE_COUNT] issues found). Wrote the primary email leading with three specific plain-English issue examples from the prospect's real site, one report link CTA, one soft reply CTA. Wrote one follow-up for non-responders with a new angle (issues don't fix themselves) rather than a "just checking in." Wrote plain-English translation examples for converting scanner output to business-owner language. Wrote pre-send checklist. All in plain text, no HTML, no legal claims in the email body.

**What I did NOT do and why:** Did not write a fear-based version — the validation plan explicitly tests the factual hook as Hypothesis A. Did not include the legal disclaimer in the email body — it lives on the report page. Did not write more than one follow-up — the validation plan specifies one follow-up sequence.

**Files touched:**
- `04-experiments/experiment-zero/OUTREACH_DRAFT.md` (created)
- `04-experiments/EXPERIMENT_ZERO.md` (updated)
- `00-command-center/NEXT_ACTIONS.md` (this entry)

**Stop condition (if any):** None — full scope completed.

**Needs Ryan:** Experiment Zero closed before execution. No approval needed.

---

### 2026-07-09 — Lead Engineer (Experiment Zero Close-Out)

**Claimed:** Close out Experiment Zero — post-mortem, retrospective, scorecard, status updates, merge Step 6 branch.

**Definition of Done:** POST_MORTEM.md and RETROSPECTIVE.md exist in 09-lessons/experiment-zero/. EXPERIMENT_ZERO.md status COMPLETE with filled KPIs and scorecard. Issue #4 closed. NEXT_ACTIONS.md updated. All experiment branches merged to main.

**What I did:** Closed Issue #4. Wrote POST_MORTEM.md and RETROSPECTIVE.md. Updated EXPERIMENT_ZERO.md to COMPLETE with KPI actuals and experiment scorecard. Updated NEXT_ACTIONS.md priority section and closed all three open decisions. Merged Step 6 outreach branch for complete record.

**What I did NOT do and why:** Did not select the next business idea — that decision belongs to Ryan. Did not write Experiment 001 setup — premature without idea selection. Did not build the batch scanner — stays in parking lot until a scan-based experiment is selected.

**Files touched:**
- `09-lessons/experiment-zero/POST_MORTEM.md` (created)
- `09-lessons/experiment-zero/RETROSPECTIVE.md` (created)
- `04-experiments/EXPERIMENT_ZERO.md` (updated — COMPLETE, KPIs filled, scorecard added)
- `00-command-center/NEXT_ACTIONS.md` (updated — priority, decisions, this entry)

**Stop condition (if any):** None — full scope completed.

**Needs Ryan:** Select the next idea from `01-business-ideas/COMBINED_COMPARISON.md` to begin Experiment 001.

---

### 2026-07-10 — Lead Engineer + Chief of Staff (Experiment 001 Selection + Constitutional Rule)

**Claimed:** Complete Investment Committee housekeeping (Venture Studio scoring dimensions, experiment identifiers, COMBINED_COMPARISON.md updates), define Experiment 001 with IC conditions applied, add Operating Principle 12, add constitutional rule on evidence-sourced principles, park PRINCIPLE_REGISTRY.md.

**Definition of Done:** COMBINED_COMPARISON.md updated with Venture Studio metrics and Knowledge Yield. EXPERIMENT_001.md written with IC conditions applied (v2). OPERATING_PRINCIPLES.md updated to v1.1 with constitutional rule as preamble. PRINCIPLE_REGISTRY.md added to PARKING_LOT.md. All committed to main via PRs.

**What I did:**
- Added Strategic Leverage, Reusable Capability, Portfolio Synergy, and Knowledge Yield columns to COMBINED_COMPARISON.md cross-track table; AI Lead Follow-Up now ranks #1
- Wrote EXPERIMENT_001.md v1; applied all five IC conditions (tightened hypothesis, Gate 1 renamed "Demonstrate the Promise," required interview question added, three-price-point Gate 3, 2.5hr budget exception documented); added Confidence Score per gate and one-question-per-gate rule; wrote v2
- Added Operating Principle 12: "Do not answer tomorrow's portfolio question with today's experiment." Source: Experiment 001 design
- Added constitutional rule to OPERATING_PRINCIPLES.md (v1.0 → v1.1): no principle admitted without traceable experiment, decision, or post-mortem source
- Added PRINCIPLE_REGISTRY.md as parked entry in PARKING_LOT.md; evidence needed before graduating: 10+ principles, 2+ instances where knowing lineage changed a decision
- All changes merged to main via PRs #9-12

**What I did NOT do and why:** Did not start Gate 1. Experiment 001 is defined but not approved by Ryan in his own words. Ryan relayed ChatGPT's "Launch it" — consistent with the pattern of relaying then confirming. Not starting Gate 1 until Ryan explicitly approves.

**Files touched:**
- `01-business-ideas/COMBINED_COMPARISON.md` (updated — Venture Studio metrics added, ranking updated)
- `04-experiments/EXPERIMENT_001.md` (created — v2, IC conditions applied)
- `00-command-center/OPERATING_PRINCIPLES.md` (updated — v1.1, constitutional rule added, Principle 12 added)
- `00-command-center/PARKING_LOT.md` (updated — PRINCIPLE_REGISTRY.md and Two-Speed Studio added)
- `09-lessons/experiment-zero/STAGE_GATE_LESSONS.md` (created)
- `00-command-center/NEXT_ACTIONS.md` (this entry)

**Stop condition (if any):** Waiting for Ryan to explicitly approve Experiment 001 before Gate 1 begins.

**Needs Ryan:**
- [ ] Say "approved" (or equivalent) to launch Experiment 001, Gate 1. The demo build starts immediately.

---

### 2026-07-10 — Lead Engineer (Experiment 001 Gate 1 Build)

**Claimed:** Build Gate 1 demo — a GHL AI conversation flow Ryan can walk through as a lead contacting a contractor.

**Definition of Done:** Ryan walks through a live demo and passes the credibility test: "Would I show this to a real contractor client without embarrassment?"

**What I did:**
- Created "AI Business Lab — Demo Account" GHL sub-account via agency API (`ALg2PWHg53TGuMy4rlPQ`)
- Created location-level PIT token (stored in `.env`, gitignored)
- Created Lead Recovery Pipeline (6 stages: New Lead → Contacted → Qualified → Booked → Won → Lost)
- Created Contractor Consultation calendar
- Created demo contact "Mike Thompson" (simulated HVAC homeowner lead)
- Built full 7-message SMS qualification conversation via conversations API — inbound lead, AI acknowledges, qualifies service type and urgency, confirms coverage area, gets buy-in, drops booking link
- Created pipeline opportunity — Mike at "Booked" stage
- Investigated GHL Conversations AI API access — confirmed UI-only, no public API for bot configuration
- Activated GHL AI Agents trial (30 days free — Conversations AI, Voice AI, Reviews AI)
- Confirmed webhook registration and AI completion endpoints are not exposed via public API
- Identified and parked Claude-powered webhook architecture as the better long-term path

**What I did NOT do and why:** Did not build live AI-powered responses — GHL Conversations AI config is UI-only. Did not build the Claude webhook server — scope creep for Gate 1 (Wizard-of-Oz is acceptable; parked for post-Gate-3). Did not set up A2P — does not block Gate 2 screen-share demos.

**Files touched:**
- `04-experiments/experiment-001/DEMO_BUILD.md` (created)
- `04-experiments/experiment-001/GATE_1_RESULT.md` (created)
- `04-experiments/experiment-001/RYAN_TIME_LOG.md` (created)
- `04-experiments/EXPERIMENT_001.md` (updated — status IN PROGRESS)
- `00-command-center/PARKING_LOT.md` (updated — Claude webhook AI layer added)
- `.env` (created — GHL credentials, gitignored)

**Stop condition (if any):** None — Gate 1 complete.

**Gate 1 result:** PASS. Ryan: "This is pretty good." Confidence 60% → 75%.

**Needs Ryan:**
- [ ] Identify 3 contractors for Gate 2 demos
- [ ] Run demos (screen-share Mike Thompson conversation in GHL)
- [ ] Record verbatim answers to "If you didn't buy this, what would be missing?"
- [ ] Start A2P brand registration in GHL (parallel action — needed before live SMS at Gate 3+)

---

### 2026-08-10 — Lead Engineer (ADR-0003: Context and Token Architecture)

**Claimed:** Write ADR-0003 encoding the context and token architecture principles developed in three August 2026 architectural discussions with Ryan and Chief Architect (ChatGPT).

**Definition of Done:** ADR-0003 exists in `10-architecture/` with all six layers defined, implementation phases sequenced, computer role split documented, and Anthropic-verified pricing and cache specs incorporated.

**What I did:**
- Read existing ADRs (0001, 0002), Architecture Freeze v1, and Operating Principles to understand the frozen structure and principle admission requirements
- Forked a research agent to verify Anthropic's prompt caching specs, model pricing, and context management guidance (August 2026 actuals)
- Wrote ADR-0003 covering: six optimization layers (deterministic lookup, durable session memory, session lifecycle, context injection, local knowledge services, model routing), implementation phases A-D, three-machine role split (Mac Mini = Knowledge Server, Intel = Production Worker, M5 Pro = Operator Station), and the engineering rule "Every token sent to an LLM must justify its existence"
- Updated the ADR with verified Anthropic numbers: cache read = 0.1x price (90% savings), cache write = 1.25x (5-min) or 2.0x (1-hr), minimum cacheable block = 1,024 tokens, context rot warning, /doctor command existence

**What I did NOT do and why:** Did not implement Phase B (knowledge service) or Phase C (context builder) -- Operating Principle 13 requires a workflow to demonstrate repeatable value before building infrastructure. Phase A (handoff format extension) requires no infrastructure and can start immediately. Did not extend AGENTS.md trail format yet -- flagged below as a Needs Ryan action since it changes the frozen trail contract.

**Files touched:**
- `10-architecture/ADR-0003-context-and-token-architecture.md` (created)
- `00-command-center/NEXT_ACTIONS.md` (this entry)

**Stop condition:** None. ADR is complete and ready for Ryan review.

**Next session primer:**
1. Read `10-architecture/ADR-0003-context-and-token-architecture.md`
2. Read `AGENTS.md` trail format
3. Proceed with Phase A -- extend trail format to include next session primer block

**Needs Ryan:**
- [ ] Review and approve ADR-0003 (or request amendments)
- [ ] Decide: extend trail format in AGENTS.md to require "Next session primer" block (Phase A -- no infrastructure, just a doc change)
- [ ] Decide: when to schedule the Mac Mini activation session to begin Phase B (knowledge service build)

---

### 2026-07-10 — Chief of Staff + Lead Engineer (Architectural Discussion Session)

**Claimed:** No build work. Architectural discussion with Ryan and ChatGPT (Chief Architect) on Phase 2 direction — throughput, prospect generation, and capability classification.

**Definition of Done:** All decisions that earned permanence are committed. All good ideas that didn't earn permanence yet are parked with enough context to retrieve later.

**What I did:**
- Discussed Phase 2 framing: throughput over governance, factories over agents
- Resolved the Prospect Factory discussion: three layers (knowledge/workflow/software) prevent conflating orchestration with code — Prospect Factory is a workflow using Clay, not a software build
- Applied Capability Layer Heuristic: Prospect Recipe = knowledge (write it now), Prospect Factory = workflow (document when Gate 3 passes), Prospect Intelligence Engine = software (build only if workflow proves valuable)
- Committed Principle 13: "Build infrastructure only after a workflow has demonstrated repeatable value." Sourced from Experiment 001 — decision made twice (webhook server, Prospect Factory)
- Created CAPABILITY_LAYER_HEURISTIC.md in CHIEF_ARCHITECT/ — three-question filter + Commodity/Build matrix
- Updated Gate 2 interview guide: added Q7 (true competition), Q8 (post-demo founder note), and Feature Capture structured data table (13 fields that feed the Prospect Recipe)
- Updated CHATGPT_RECAP to use formal Chief Architect Briefing format; created BRIEFING_TEMPLATE.md
- Applied Chief Architect rulings: AI Conversation Engine reframed as portable capability, Calibration metric parked, Architectural Risk field added to briefing template
- Parked 7 new items: Capability Decision Matrix, Four Compounding Assets, Feature Library, Signal-Based Prospecting, Calibration Metric, Two-Speed Studio (earlier), Principle Registry (earlier)

**What I did NOT do and why:** Did not build the Prospect Factory workflow — Gate 3 hasn't passed. Did not create directories for every framework discussed — ChatGPT's own warning: don't name things before they earn permanence. Did not add studio-level confidence tracking — Calibration metric needs 5+ completed experiments.

**Files touched:**
- `00-command-center/OPERATING_PRINCIPLES.md` (updated — Principle 13 added, v1.1 → v1.2)
- `00-command-center/CHIEF_ARCHITECT/CAPABILITY_LAYER_HEURISTIC.md` (created)
- `00-command-center/CHIEF_ARCHITECT/BRIEFING_TEMPLATE.md` (updated — Architectural Risk field, reading times)
- `00-command-center/PARKING_LOT.md` (updated — 4 new entries)
- `04-experiments/experiment-001/GATE_2_INTERVIEW_GUIDE.md` (updated — Q7, Q8, Feature Capture table)
- `04-experiments/EXPERIMENT_001.md` (updated — Gate 1 confidence entry expanded)
- `00-command-center/CHATGPT_RECAP_2026-07-10.md` (rewritten in briefing format)
- `00-command-center/NEXT_ACTIONS.md` (this entry)

**Stop condition (if any):** None — session complete. Waiting for Ryan to run Gate 2 demos.

**Needs Ryan:**
- [ ] Run Gate 2 demos (see This Week's Priority above)
- [ ] Start A2P registration in GHL (parallel — does not block Gate 2)
