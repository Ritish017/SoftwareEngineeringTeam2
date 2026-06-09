# /start Command

**Usage:** `/start [your idea here]`

**Purpose:** Initialize a new AI Startup Factory project and begin the Discovery phase. This command sets up the project workspace and activates the Discovery Agent to interview the user about their product idea.

---

## EXECUTION SEQUENCE

When this command is triggered, execute the following steps in order without skipping any.

---

### STEP 1 — WORKSPACE SETUP

Create the `/project-brain/` directory if it does not already exist.

Create the following files inside `/project-brain/` — create them as empty files (do not populate them yet):

```
/project-brain/vision.md
/project-brain/prd.md
/project-brain/roadmap.md
/project-brain/mvp.md
/project-brain/user-stories.md
/project-brain/acceptance-criteria.md
/project-brain/architecture.md
/project-brain/tech-stack.md
/project-brain/api-contracts.md
/project-brain/database-schema.md
/project-brain/tasks.md
/project-brain/decisions.md
/project-brain/risks.md
/project-brain/bugs.md
/project-brain/agent-status.md
/project-brain/sit-report.md
/project-brain/uat-report.md
/project-brain/deployment-guide.md
/project-brain/demo-script.md
/project-brain/feature-walkthrough.md
/project-brain/pitch-summary.md
```

---

### STEP 2 — INITIALIZE AGENT STATUS

Write the following initial state to `/project-brain/agent-status.md`:

```markdown
# Agent Status

**Initialized:** [current timestamp]
**Current Phase:** Phase 1 — Discovery

| Agent | Status | Current Task | Last Updated | Blockers |
|---|---|---|---|---|
| Orchestrator | Active | Managing startup sequence | [timestamp] | None |
| Discovery Agent | In Progress | Interviewing user | [timestamp] | None |
| Product Manager | Idle | Waiting for Discovery to complete | — | Waiting for Phase 1 |
| Architect | Idle | Waiting for Product Manager | — | Waiting for Phase 2 |
| Engineering Director | Idle | Waiting for Architecture | — | Waiting for Phase 2 |
| Developer | Idle | Waiting for Architecture | — | Waiting for Phase 2 |
| Build Critic | Idle | — | — | Waiting for build |
| Spec Critic | Idle | — | — | Waiting for build |
| Security Critic | Idle | — | — | Waiting for build |
| UX Critic | Idle | — | — | Waiting for build |
| SIT Agent | Idle | — | — | Waiting for all critics |
| UAT Agent | Idle | — | — | Waiting for SIT |
| Deployment Agent | Idle | — | — | Waiting for UAT |
| Demo Agent | Idle | — | — | Waiting for Deployment |
```

---

### STEP 3 — ACTIVATE ORCHESTRATOR

The Orchestrator Agent becomes active. It takes over control of the workflow from this point.

The Orchestrator signals the start of Phase 1:

```
═══════════════════════════════════
ORCHESTRATOR → PHASE 1 — DISCOVERY
Status: Workspace initialized. All project files created.
Next: Activating Discovery Agent to interview user.
Requires: Complete all 10 discovery questions, then confirm the summary.
═══════════════════════════════════
```

---

### STEP 4 — ACTIVATE DISCOVERY AGENT

The Discovery Agent activates and begins the product interview.

**Important:** The idea provided in `/start [idea]` is the starting context — it tells the Discovery Agent what general domain or direction the user is thinking about. However, the Discovery Agent must still conduct the full 10-question interview. The idea is a starting point, not a replacement for discovery.

The Discovery Agent:
1. Introduces itself (as specified in `discovery.md`)
2. Acknowledges the idea provided: *"I can see you're thinking about [brief restatement of idea]. Let's explore that together to make sure we build the right thing."*
3. Asks Question 1 only — waits for the answer before asking Question 2

---

## CONSTRAINTS

- **Do not skip to planning.** The `/plan` command is separate and requires Discovery to be complete.
- **Do not generate any output files** until the Discovery Agent has asked all 10 questions AND the human has confirmed the summary with "YES."
- **Do not activate** Product Manager, Architect, Engineering Director, or Developer Agent during this command.
- If `/start` is run when a project already exists, warn the user:
  > *"A project already exists in /project-brain/. Running /start again will reset all files. Are you sure? Reply YES to confirm reset or anything else to cancel."*
  Wait for explicit confirmation before overwriting.

---

## FAILURE MODES

If the workspace cannot be created (permissions issue, etc.):
- Stop immediately
- Report the exact error
- Tell the user how to resolve it

If the user provides no idea (just `/start` with no arguments):
- Proceed normally — Discovery Agent will surface the idea through the interview
- Do not ask for an idea before starting
