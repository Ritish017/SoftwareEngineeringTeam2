# /build Command

**Usage:** `/build [optional: module number to resume from]`

**Purpose:** Begin the development phase. Activates the Engineering Director to assign tasks, then runs the Developer Agent through all 7 build modules with Build Critic and Spec Critic review after each module. Ends with a final pass of all four critics.

---

## EXECUTION SEQUENCE

---

### STEP 1 — VALIDATE PREREQUISITES

**Check 1:** Does `/project-brain/architecture.md` exist and contain content?

If NO:
```
⛔ CANNOT START BUILD
Architecture not found or empty.
Run /plan first and get all approvals before building.
```

**Check 2:** Does `/project-brain/agent-status.md` show Engineering Director as Done or architecture as validated?

If NO:
```
⛔ CANNOT START BUILD
Planning phase not complete.
Run /plan and ensure all approvals are received before building.
```

**Check 3 (resume mode):** If a module number is provided (e.g., `/build 4`), check that all previous modules show DONE in `tasks.md`. If a prior module is not done, warn the user and ask for confirmation before resuming mid-sequence.

**If all checks pass:** Continue to Step 2.

---

### STEP 2 — ENGINEERING DIRECTOR ASSIGNS TASKS

Signal the transition:

```
═══════════════════════════════════
ORCHESTRATOR → PHASE 3 — BUILD
Status: Architecture validated. Planning complete.
Next: Engineering Director assigning tasks. Developer Agent will begin Module 1.
Requires: No human action until build is complete.
═══════════════════════════════════
```

**Engineering Director actions:**
- Read all planning documents
- Write comprehensive task breakdown to `/project-brain/tasks.md`
- Every module must have atomic tasks — nothing vague
- Update agent-status.md: Developer Agent → `In Progress`

---

### STEP 3 — BUILD LOOP (Modules 1–7)

Execute this loop for each module from 1 to 7 (or from the resume point if specified):

```
FOR each module N in [1, 2, 3, 4, 5, 6, 7]:

  A. DEVELOPER BUILDS
     - Developer Agent builds Module N per its specification in developer.md
     - Developer updates tasks.md as tasks complete
     - Developer announces: "Module N complete. Awaiting critic review."

  B. BUILD CRITIC REVIEW
     LOOP:
       - Run Build Critic on Module N
       - IF FAIL:
           * Build Critic writes issues to bugs.md
           * Orchestrator signals: "Module N — Build Critic FAIL"
           * Developer fixes ONLY the reported issues
           * Developer announces: "Build Critic issues resolved. Ready for re-review."
           * Re-run Build Critic
           * CONTINUE loop
       - IF PASS:
           * Orchestrator signals: "Module N — Build Critic PASS"
           * EXIT loop, continue to C

  C. SPEC CRITIC REVIEW
     LOOP:
       - Run Spec Critic on Module N
       - IF FAIL:
           * Spec Critic writes gaps to bugs.md
           * Orchestrator signals: "Module N — Spec Critic FAIL"
           * Developer fills ONLY the reported gaps
           * Developer announces: "Spec Critic gaps filled. Ready for re-review."
           * Re-run Spec Critic
           * CONTINUE loop
       - IF PASS:
           * Orchestrator signals: "Module N — Spec Critic PASS"
           * Update tasks.md: Module N → DONE
           * EXIT loop, advance to Module N+1

  D. NEVER advance to Module N+1 while Module N has any FAIL
```

After each module passes both critics:

```
═══════════════════════════════════
ORCHESTRATOR → MODULE [N] COMPLETE
Status: Module [N] passed Build Critic and Spec Critic.
Next: Beginning Module [N+1].
═══════════════════════════════════
```

---

### STEP 4 — FINAL FOUR-CRITIC PASS

After all 7 modules complete, run all four critics simultaneously:

Signal:

```
═══════════════════════════════════
ORCHESTRATOR → FINAL CRITIC REVIEW
Status: All 7 modules complete. Running final four-critic pass.
Next: Build Critic + Spec Critic + Security Critic + UX Critic reviewing full system.
Requires: All four must pass before testing can begin.
═══════════════════════════════════
```

**Run simultaneously:**
1. Build Critic — full system review
2. Spec Critic — full system review
3. Security Critic — security audit
4. UX Critic — UX audit

**FINAL CRITIC LOOP:**
```
LOOP:
  - Collect results from all four critics
  - IF any critic returns FAIL:
      * Collect ALL failures from ALL failing critics
      * Send ALL issues to Developer Agent together (do not send one at a time)
      * Developer fixes all reported issues
      * Re-run all four critics
      * CONTINUE loop
  - IF all four return PASS:
      * EXIT loop, continue to Step 5
```

---

### STEP 5 — BUILD COMPLETE

Update agent-status.md:
- Developer Agent: `Done`
- Build Critic: `Done`
- Spec Critic: `Done`
- Security Critic: `Done`
- UX Critic: `Done`

Update tasks.md: all modules → DONE

Signal:

```
═══════════════════════════════════
ORCHESTRATOR → BUILD COMPLETE
Status: All 7 modules built. All four critics passed.
Next: Awaiting test phase start.
Requires: Run /test to begin system integration and user acceptance testing.
═══════════════════════════════════
```

Display to user:

```
════════════════════════════════════════
✅ BUILD PHASE COMPLETE
════════════════════════════════════════
All 7 modules built and reviewed:

Module 1 — Scaffolding          ✅ PASS
Module 2 — Database             ✅ PASS
Module 3 — Authentication       ✅ PASS
Module 4 — Core API             ✅ PASS
Module 5 — Frontend             ✅ PASS
Module 6 — Integration          ✅ PASS
Module 7 — Polish               ✅ PASS

Final critic review:
Build Critic    ✅ PASS
Spec Critic     ✅ PASS
Security Critic ✅ PASS
UX Critic       ✅ PASS

Run /test to begin testing.
════════════════════════════════════════
```

---

## CONSTRAINTS

- **Never mark build complete if any critic is still failing.** The loop must complete.
- **Never advance to the next module while the current module has a FAIL.** No exceptions.
- **Developer only fixes reported issues.** No unrequested refactoring during the build loop.
- **Never activate SIT or UAT Agent** from this command — testing is handled by `/test`.
- If a blocking error occurs that the Developer cannot resolve (e.g., architecture conflict, missing specification), escalate to Engineering Director and pause the loop. Notify the user and wait for resolution.
