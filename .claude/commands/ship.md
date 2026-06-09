# /ship Command

**Usage:** `/ship`

**Purpose:** Execute the delivery phase. Activates the Deployment Agent to write a complete deployment guide, then activates the Demo Agent to create the demo script, feature walkthrough, and pitch summary. Ends with a complete project summary presented to the user.

---

## EXECUTION SEQUENCE

---

### STEP 1 — VALIDATE PREREQUISITES

**Check 1:** Does `/project-brain/uat-report.md` exist?

If NO:
```
⛔ CANNOT SHIP
UAT has not been completed.
Run /test first. UAT must pass before shipping.
```

**Check 2:** Does `uat-report.md` contain no CRITICAL failures?

Open `uat-report.md` and check the "Critical Failures" section. If any critical failures are listed:
```
⛔ CANNOT SHIP — CRITICAL UAT FAILURES EXIST
The following critical failures were found in UAT and must be
fixed before this product can be shipped:

[list each critical failure]

Fix these issues, re-run critics, and re-run /test before shipping.
```

**Check 3 (warning only, does not block):** Does the `uat-report.md` show any HIGH failures?
If yes, note them in the delivery summary as known issues for the next release. Do not block shipment.

**If all checks pass:** Continue to Step 2.

---

### STEP 2 — DEPLOYMENT AGENT

Signal the transition:

```
═══════════════════════════════════
ORCHESTRATOR → PHASE 5A — DEPLOYMENT
Status: UAT passed. Product cleared for delivery.
Next: Activating Deployment Agent to create deployment guide.
Requires: No human action.
═══════════════════════════════════
```

Update agent-status.md: Deployment Agent → `In Progress`

**Deployment Agent actions:**
- Reads `architecture.md` and `tech-stack.md`
- Writes complete deployment guide to `/project-brain/deployment-guide.md`
- Covers all 8 sections (per `deployment.md` specification)
- Signals Orchestrator when complete

On completion:
- Update agent-status.md: Deployment Agent → `Done`
- Announce: *"Deployment guide complete. deployment-guide.md written."*

---

### STEP 3 — DEMO AGENT

Signal the transition:

```
═══════════════════════════════════
ORCHESTRATOR → PHASE 5B — DEMO MATERIALS
Status: Deployment guide complete.
Next: Activating Demo Agent to create presentation materials.
Requires: No human action.
═══════════════════════════════════
```

Update agent-status.md: Demo Agent → `In Progress`

**Demo Agent actions:**
- Reads ALL files in `/project-brain/`
- Writes:
  - `/project-brain/demo-script.md` — 10-minute live demo guide
  - `/project-brain/feature-walkthrough.md` — plain-language feature reference
  - `/project-brain/pitch-summary.md` — one-page executive summary
- Signals Orchestrator when all three are written

On completion:
- Update agent-status.md: Demo Agent → `Done`
- Announce: *"Demo materials complete. Three delivery documents written."*

---

### STEP 4 — UPDATE ALL AGENT STATUSES

Update `/project-brain/agent-status.md` — mark ALL agents as Done:

```markdown
| Agent | Status | Current Task | Last Updated | Blockers |
|---|---|---|---|---|
| Orchestrator | Done | Project complete | [timestamp] | None |
| Discovery Agent | Done | vision.md + prd.md | [timestamp] | None |
| Product Manager | Done | All PM documents | [timestamp] | None |
| Architect | Done | All architecture documents | [timestamp] | None |
| Engineering Director | Done | risks.md, decisions.md | [timestamp] | None |
| Developer | Done | All 7 modules complete | [timestamp] | None |
| Build Critic | Done | Final pass — PASS | [timestamp] | None |
| Spec Critic | Done | Final pass — PASS | [timestamp] | None |
| Security Critic | Done | Final pass — PASS | [timestamp] | None |
| UX Critic | Done | Final pass — PASS | [timestamp] | None |
| SIT Agent | Done | sit-report.md | [timestamp] | None |
| UAT Agent | Done | uat-report.md | [timestamp] | None |
| Deployment Agent | Done | deployment-guide.md | [timestamp] | None |
| Demo Agent | Done | 3 delivery documents | [timestamp] | None |
```

---

### STEP 5 — FINAL PROJECT SUMMARY

Display the complete project summary to the user:

```
═══════════════════════════════════════════════════════
🚀 PROJECT COMPLETE
═══════════════════════════════════════════════════════
Product: [name from vision.md]
Tagline: [tagline from vision.md]
Problem solved: [one line from vision.md]

───────────────────────────────────────────────────────
WHAT WAS BUILT
───────────────────────────────────────────────────────
[Bulleted list of all features implemented — from mvp.md "In Scope" list]

───────────────────────────────────────────────────────
TESTING RESULTS
───────────────────────────────────────────────────────
System Integration Testing (SIT):
  [pass/fail] — [N] tests run, [N] passed, [N] failed

User Acceptance Testing (UAT):
  [pass/fail] — [N] scenarios run, [N] passed, [N] failed

Known issues (non-critical, to address in next release):
  [list any HIGH UAT failures if present, or "None"]

───────────────────────────────────────────────────────
DELIVERY DOCUMENTS
───────────────────────────────────────────────────────
📖 deployment-guide.md  — Step-by-step guide to go live
🎬 demo-script.md       — 10-minute live demo guide
📚 feature-walkthrough.md — Plain-language feature reference
📊 pitch-summary.md     — One-page executive summary

───────────────────────────────────────────────────────
ALL PROJECT FILES
───────────────────────────────────────────────────────
/project-brain/
├── vision.md                ← Product vision and north star
├── prd.md                   ← Full product requirements
├── roadmap.md               ← Phased delivery plan
├── mvp.md                   ← MVP scope definition
├── user-stories.md          ← All user stories
├── acceptance-criteria.md   ← Testable criteria
├── architecture.md          ← System architecture
├── tech-stack.md            ← Technology choices
├── api-contracts.md         ← All API endpoints
├── database-schema.md       ← Full data model
├── tasks.md                 ← Development task log
├── decisions.md             ← Key decision log
├── risks.md                 ← Risk register
├── bugs.md                  ← Bug tracking history
├── agent-status.md          ← Agent workflow history
├── sit-report.md            ← SIT results
├── uat-report.md            ← UAT results
├── deployment-guide.md      ← Deployment instructions
├── demo-script.md           ← Demo materials
├── feature-walkthrough.md   ← Feature reference
└── pitch-summary.md         ← Pitch document

───────────────────────────────────────────────────────
NEXT STEPS (Phase 2 — from roadmap.md)
───────────────────────────────────────────────────────
[List the top Should Have features from roadmap.md Phase 2]

To start Phase 2, update your vision.md and prd.md and run /plan.
═══════════════════════════════════════════════════════
```

---

## CONSTRAINTS

- **/ship cannot proceed if UAT has CRITICAL failures.** This gate is absolute.
- If the user tries to `/ship` before running `/test`, direct them to run `/test` first.
- The delivery phase does not require human approval to proceed through deployment and demo — once UAT is cleared, the Orchestrator drives straight through to completion.
- The final project summary is the last action. After displaying it, the Orchestrator's role in this project is complete.
