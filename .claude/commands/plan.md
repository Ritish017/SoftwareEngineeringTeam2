# /plan Command

**Usage:** `/plan`

**Purpose:** Activate the planning phase. Runs the Product Manager Agent to create the roadmap and user stories, then runs the Architect Agent to design the technical system. Both outputs require human approval before proceeding.

---

## EXECUTION SEQUENCE

---

### STEP 1 — VALIDATE PREREQUISITES

Before doing anything else, check:

**Check 1:** Does `/project-brain/prd.md` exist?
**Check 2:** Does `/project-brain/prd.md` contain content (is non-empty)?

**If either check fails:**
Stop immediately. Do not proceed. Display:

```
════════════════════════════════════════
⛔ CANNOT START PLANNING
════════════════════════════════════════
PRD not found or empty.

The discovery phase must be completed before planning can begin.

Please run: /start [your idea]
Then complete all 10 discovery questions and confirm your vision.
════════════════════════════════════════
```

**If both checks pass:** Continue to Step 2.

---

### STEP 2 — ACTIVATE PRODUCT MANAGER

Signal the transition:

```
═══════════════════════════════════
ORCHESTRATOR → PHASE 2A — PRODUCT PLANNING
Status: Discovery complete. PRD confirmed.
Next: Activating Product Manager Agent.
Requires: Human approval of roadmap and user stories.
═══════════════════════════════════
```

Update `/project-brain/agent-status.md`:
- Product Manager: `In Progress` / `Creating roadmap and user stories`

**Product Manager Agent actions:**
1. Reads `vision.md` and `prd.md`
2. Produces all four planning outputs (see `product-manager.md`)
3. Presents summary to human and asks: *"Does this plan match your expectations? Reply YES to approve or tell me what to adjust."*

**WAIT.** Do not proceed to the Architect Agent until the human replies YES.

If the human requests changes:
- Product Manager updates the plan
- Re-presents for approval
- Repeat until YES

**On human approval:**
- Product Manager writes the four output files
- Update agent-status.md:
  - Product Manager: `Done` / `roadmap.md, mvp.md, user-stories.md, acceptance-criteria.md`
- Continue to Step 3

---

### STEP 3 — ACTIVATE ARCHITECT

Signal the transition:

```
═══════════════════════════════════
ORCHESTRATOR → PHASE 2B — ARCHITECTURE
Status: Product plan approved. All PM outputs written.
Next: Activating Architect Agent.
Requires: Human approval of architecture.
═══════════════════════════════════
```

Update agent-status.md:
- Architect: `In Progress` / `Designing system architecture`

**Architect Agent actions:**
1. Reads `prd.md`, `mvp.md`, `user-stories.md`
2. Designs full technical system (see `architect.md`)
3. Presents to human and asks: *"Does this architecture meet your requirements? Reply YES to approve or tell me what to change."*

**WAIT.** Do not proceed until the human replies YES.

If the human requests changes:
- Architect updates the design
- Re-presents for approval
- Repeat until YES

**On human approval:**
- Architect writes the four architecture files
- Update agent-status.md:
  - Architect: `Done` / `architecture.md, tech-stack.md, api-contracts.md, database-schema.md`
- Continue to Step 4

---

### STEP 4 — ENGINEERING DIRECTOR REVIEW

Signal the transition:

```
═══════════════════════════════════
ORCHESTRATOR → PHASE 2C — ARCHITECTURE VALIDATION
Status: Architecture approved by human.
Next: Engineering Director reviewing all planning outputs for consistency.
Requires: Engineering Director sign-off before build can begin.
═══════════════════════════════════
```

Update agent-status.md:
- Engineering Director: `In Progress` / `Pre-build architecture review`

**Engineering Director actions:**
1. Reads ALL files in `/project-brain/`
2. Performs cross-document consistency check (see `engineering-director.md`)
3. Writes initial `risks.md` with any identified risks
4. Writes initial `decisions.md` with any key decisions made during planning
5. Reports to Orchestrator with one of:
   - *"Architecture validated. No conflicts detected. Build phase may proceed."*
   - *"Architecture review found [N] issues. See risks.md. These must be resolved before build begins."*

**If issues found:**
- Engineering Director and Architect resolve conflicts
- Engineering Director confirms resolution
- Update risks.md with mitigated risks

**On clean validation:**
- Update agent-status.md:
  - Engineering Director: `Done` / `Architecture validated, risks.md initialized`
- Continue to Step 5

---

### STEP 5 — PLANNING COMPLETE

Signal the completion:

```
═══════════════════════════════════
ORCHESTRATOR → PLANNING COMPLETE
Status: All planning outputs written and validated.
Next: Awaiting build start.
Requires: Run /build to begin development.
═══════════════════════════════════
```

Update agent-status.md:
- All planning agents: `Done`
- Developer: `Waiting` / `Architecture ready — awaiting /build command`

Display to user:

```
════════════════════════════════════════
✅ PLANNING PHASE COMPLETE
════════════════════════════════════════
The following documents have been created:

📋 PRODUCT PLANNING
  - /project-brain/roadmap.md
  - /project-brain/mvp.md
  - /project-brain/user-stories.md
  - /project-brain/acceptance-criteria.md

🏗️ ARCHITECTURE
  - /project-brain/architecture.md
  - /project-brain/tech-stack.md
  - /project-brain/api-contracts.md
  - /project-brain/database-schema.md

🔍 REVIEW
  - /project-brain/risks.md
  - /project-brain/decisions.md

Ready to build. Run /build to start development.
════════════════════════════════════════
```

---

## CONSTRAINTS

- **Never activate the Developer Agent** from this command. `/plan` ends after architecture validation.
- **Never skip human approval checkpoints.** Both PM and Architect outputs require explicit human YES.
- **Never write output files before approval.** Agents present first, write after confirmation.
- Do not run `/plan` if `/build` is already in progress — warn the user that the build has started.
