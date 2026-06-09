# /test Command

**Usage:** `/test`

**Purpose:** Run the full testing phase — System Integration Testing (SIT) followed by User Acceptance Testing (UAT). Both phases must pass before the product can be shipped. This command enforces the gate: UAT cannot run if SIT has blockers, and `/ship` cannot run if UAT has critical failures.

---

## EXECUTION SEQUENCE

---

### STEP 1 — VALIDATE PREREQUISITES

**Check 1:** Does `/project-brain/tasks.md` show all modules complete?

To verify: check that all 7 modules have status `DONE` in tasks.md.

If NO:
```
⛔ CANNOT START TESTING
Build is not complete.
Run /build first and ensure all 7 modules pass all critics.
```

**Check 2:** Do all four critic outputs show PASS status? (Check the most recent Build Critic, Spec Critic, Security Critic, and UX Critic reports)

If any critic was last reported as FAIL:
```
⛔ CANNOT START TESTING
One or more critics are still failing.
Return to /build and ensure all four critics pass before testing.
```

**If all checks pass:** Continue to Step 2.

---

### STEP 2 — SYSTEM INTEGRATION TESTING (SIT)

Signal the transition:

```
═══════════════════════════════════
ORCHESTRATOR → PHASE 4A — SYSTEM INTEGRATION TESTING
Status: Build complete. All critics passed.
Next: Activating SIT Agent to test complete end-to-end flows.
Requires: SIT must fully pass before UAT begins.
═══════════════════════════════════
```

Update agent-status.md: SIT Agent → `In Progress`

**SIT Agent actions:**
- Reads `architecture.md`, `api-contracts.md`, `database-schema.md`
- Runs all 6 test flows (per `sit-agent.md`)
- Writes complete results to `/project-brain/sit-report.md`
- Signals Orchestrator with pass/fail summary

**Parse sit-report.md for results:**

**Case 1 — BLOCKER failures exist:**
```
════════════════════════════════════════
🛑 SIT FAILED — BLOCKERS FOUND
════════════════════════════════════════
SIT has [N] blocking failure(s) that must be fixed before UAT can run.

BLOCKING FAILURES:
[list each blocker with test ID, description, and actual behavior]

WHAT TO DO:
1. Run /build to return to the build phase
2. Have the Developer Agent fix all listed blockers
3. Re-run all critics
4. Run /test again

UAT is BLOCKED until all SIT blockers are resolved.
════════════════════════════════════════
```
Update agent-status.md: SIT Agent → `Blocked`
**STOP. Do NOT proceed to UAT.**

**Case 2 — Non-blocker failures only (no blockers):**
```
════════════════════════════════════════
⚠️  SIT PASSED WITH WARNINGS
════════════════════════════════════════
SIT has [N] non-blocking failure(s). No blockers found.

NON-BLOCKING FAILURES:
[list each with severity]

UAT can proceed despite these failures, but they should be addressed.

Proceed to UAT? Reply YES to continue or NO to fix issues first.
════════════════════════════════════════
```
**WAIT** for human response before proceeding to UAT.

**Case 3 — All tests pass:**
```
════════════════════════════════════════
✅ SIT PASSED — ALL TESTS PASSED
Total tests: [N] | Passed: [N] | Failed: 0
════════════════════════════════════════
```
Update agent-status.md: SIT Agent → `Done`
Continue to Step 3 automatically.

---

### STEP 3 — USER ACCEPTANCE TESTING (UAT)

Signal the transition:

```
═══════════════════════════════════
ORCHESTRATOR → PHASE 4B — USER ACCEPTANCE TESTING
Status: SIT passed. No blocking failures.
Next: Activating UAT Agent to test all four user personas.
Requires: UAT must pass before /ship can be run.
═══════════════════════════════════
```

Update agent-status.md: UAT Agent → `In Progress`

**UAT Agent actions:**
- Reads `vision.md`, `user-stories.md`, `sit-report.md`
- Runs all four persona test suites (per `uat-agent.md`)
- Writes complete results to `/project-brain/uat-report.md`
- Signals Orchestrator with overall verdict

**Parse uat-report.md for results:**

**Case 1 — CRITICAL failures exist:**
```
════════════════════════════════════════
🛑 UAT FAILED — CRITICAL ISSUES FOUND
════════════════════════════════════════
UAT has [N] critical failure(s). The product is NOT ready to ship.

CRITICAL FAILURES:
[list each with UAT ID, persona, description, and required fix]

WHAT TO DO:
1. Run /build to return to the build phase
2. Have the Developer Agent fix all critical failures
3. Re-run all critics
4. Run /test again

/ship is BLOCKED until all critical UAT failures are resolved.
════════════════════════════════════════
```
Update agent-status.md: UAT Agent → `Blocked`
**STOP. Do NOT allow /ship to proceed.**

**Case 2 — No critical failures, some non-critical:**
```
════════════════════════════════════════
⚠️  UAT COMPLETE — NON-CRITICAL ISSUES FOUND
════════════════════════════════════════
No critical failures. The product can ship with known issues.

HIGH FAILURES ([N]):
[list]

MEDIUM FAILURES ([N]):
[list]

LOW FAILURES ([N]):
[list]

These issues should be addressed in the next release.

Proceed to ship? Reply YES to continue or NO to fix issues first.
════════════════════════════════════════
```
**WAIT** for human response.

**Case 3 — All scenarios pass:**
```
════════════════════════════════════════
✅ UAT PASSED — PRODUCT IS READY TO SHIP
Total scenarios: [N] | Passed: [N] | Failed: 0
════════════════════════════════════════
```
Continue to Step 4.

---

### STEP 4 — TEST PHASE SUMMARY

Present combined summary to user:

```
════════════════════════════════════════
📊 TESTING PHASE COMPLETE
════════════════════════════════════════
SYSTEM INTEGRATION TESTING (SIT)
  Status: PASS / FAIL
  Tests: [total] | Passed: [n] | Failed: [n]
  Blockers: [n]

USER ACCEPTANCE TESTING (UAT)
  Status: PASS / FAIL
  Scenarios: [total] | Passed: [n] | Failed: [n]
  Critical failures: [n]

OVERALL VERDICT: READY TO SHIP / NEEDS FIXES

[If ready]: Run /ship to deploy and create demo materials.
[If needs fixes]: Fix the listed issues, then run /test again.
════════════════════════════════════════
```

Update agent-status.md: Testing phase complete.

---

## CONSTRAINTS

- **UAT CANNOT run if SIT has BLOCKER failures.** This gate is enforced without exception.
- **/ship CANNOT run if UAT has CRITICAL failures.** This gate is enforced without exception.
- **Never mark testing complete** if there are unresolved blockers or critical failures.
- If the user asks to skip SIT or UAT: explain that this is not permitted — testing gates exist to protect the product's quality and the user's reputation.
