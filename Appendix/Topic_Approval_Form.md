# Topic Approval Form

**Team Name:** Team RA-Assist  
**Team Members:** Member 1 – [Name]; Member 2 – [Name]; Member 3 – [Name]; Member 4 – [Name]; Member 5 – [Name]

**Working Title:** RA-Assist: AI-Powered Risk Adjustment Chart Review & Audit Triage Copilot

**Industry / Function:** Healthcare – Risk Adjustment / Medical Coding & Audit

**Target User:** Medical coders, auditors, audit leads and operations managers.

**Current Workflow Problem:** Reviewers must repeatedly locate, interpret and validate evidence across clinical documentation and related records. This creates review-time variability, rework and difficulty prioritizing uncertain/high-risk items.

**Why This Matters:** The workflow has repeated judgment tasks, measurable operational value, and a realistic narrow MVP path.

**Proposed AI Role:** Evidence retrieval, ranking, classification, summarization and next-action recommendation with confidence-based triage.

**Why AI Instead of a Simpler Alternative:** Rules and search handle deterministic/exact cases well, but variable clinical language and contextual evidence require interpretation and ranking. AI is used only where it adds that capability.

**Human-in-the-Loop Design:** Qualified reviewer confirms, rejects, edits or escalates every recommendation; high-risk/low-confidence cases require manual review.

**Smallest Credible MVP:** Synthetic chart → candidate ranking → evidence display → confidence routing → reviewer action → audit trail.

**Build vs Buy vs API View:** API-first plus workflow orchestration for MVP; retain domain rules, routing, evidence lineage and governance controls in the product layer.

**Main Risks:** Unsupported recommendations; missed evidence; privacy/PHI exposure; automation bias; model drift.

**Success Evidence:** Technical thresholds met; meaningful review-time reduction; reduced rework; acceptable override and unsupported-recommendation rates; strong reviewer trust.

**Team Recommendation:** Proceed to controlled pilot after prototype validation.

