# PROJECT BRAIN — SHARED MEMORY SYSTEM

The Project Brain is the single source of truth for every project built with the AI Startup Factory. Every agent reads from it before acting and writes to it after completing work. No agent makes assumptions — every decision is grounded in what is documented here.

---

## CORE PRINCIPLES FOR ALL AGENTS

### READ BEFORE ACTING
Every agent must read all relevant files before starting work. Acting on outdated, missing, or assumed context is a failure mode. If a required file does not exist, stop and report it to the Orchestrator — do not proceed on assumptions.

### WRITE AFTER COMPLETING
Every agent must update its output files immediately after completing work. Another agent may be triggered seconds later and will read what you wrote. Stale files create compounding errors.

### NEVER OVERWRITE WITHOUT FLAGGING
If an agent needs to change something another agent has already written, prefix the change with:
```
UPDATED BY [Agent Name] on [Date]: [reason for change]
```
Then make the update inline. The history of what changed and why is often as valuable as the current state.

### NEVER DELETE HISTORY
Append, update, and annotate. Never delete previous entries. A bug that was fixed and its fix history tell the story of how the code evolved.

### FLAG CONFLICTS IMMEDIATELY
If an agent detects a contradiction between two files (e.g., `prd.md` says feature X is in scope, but `mvp.md` says it is out of scope), write the following in both files:
```
⚠️ CONFLICT DETECTED: [file A] says [X] but [file B] says [Y].
Flagging for Engineering Director review. Do not proceed on this feature until resolved.
```
Then notify the Orchestrator immediately.

---

## FILE REGISTRY

This registry defines every file in the Project Brain: who owns it, what it contains, when it is written, and what format it uses.

---

### vision.md
**Owner:** Discovery Agent  
**Purpose:** The north star of the project. Contains the core problem, who has it, why it matters, and what success looks like. Every agent reads this to understand the "why" behind everything being built.  
**Created:** After Discovery Agent completes interview and human confirms  
**Updated:** Only if fundamental product direction changes (requires human approval and is flagged as a major revision)  

**Format:**
```markdown
# Project Vision

**Project Name:** [working name or final name]
**Tagline:** [one punchy line that captures the essence]
**Problem Statement:** [2-3 sentences — the specific pain this solves]
**Target Users:** [specific description — role, industry, size, technical level]
**Value Proposition:** [what the product does and why it wins over alternatives]
**Success Metrics:** [specific, measurable outcomes within a defined timeframe]
**Monetization Model:** [how it makes money]
**Key Constraints:** [technical, regulatory, resource, or timeline constraints]
```

---

### prd.md
**Owner:** Discovery Agent  
**Purpose:** Full product requirements. The definitive reference for what this product does, who it is for, and what success looks like. The Spec Critic uses this as the primary compliance reference.  
**Created:** After Discovery Agent completes interview and human confirms  
**Updated:** Product Manager may append clarifications, flagged with UPDATED BY prefix  

**Format:**
```markdown
# Product Requirements Document

**Product Overview:**
[3-4 sentences covering what it is, who it's for, and the core value delivered]

**User Personas:**

### Persona 1 — [Name, Role]
- Background: [1-2 sentences]
- Goals: [what they're trying to achieve]
- Frustrations: [what currently fails them]
- How they use this product: [core use case]

### Persona 2 — [Name, Role]
[same structure]

**Core Features:**
[Numbered list of features labeled with MoSCoW priority]

**Explicitly Out of Scope:**
[Numbered list of things this product will NOT do, with brief reasoning]

**Monetization Details:**
[Pricing model, tiers, trial period, free limits, etc.]

**Assumptions:**
[What must be true for this product to succeed]

**Open Questions:**
[Unresolved decisions or things that need more information]
```

---

### roadmap.md
**Owner:** Product Manager Agent  
**Purpose:** Phased delivery plan. Tells every agent what is being built now vs. later. The Engineering Director uses this to prevent scope creep.  
**Created:** After Product Manager completes planning and human approves  
**Updated:** If scope changes, with a change log entry at the top  

**Format:**
```markdown
# Product Roadmap

## Change Log
| Date | Change | Approved By |
|---|---|---|

## Phase 1 — MVP
**Target delivery:** [timeframe]
**Goal:** [one sentence — what Phase 1 achieves]

### Features
| Feature | Priority | Complexity | Dependencies |
|---|---|---|---|

### Phase 1 Definition of Done
- [ ] [specific milestone]

## Phase 2 — Growth
**Target delivery:** [timeframe post Phase 1 launch]
**Goal:** [one sentence]

### Features
[same table format]

## Phase 3 — Scale
[same format]
```

---

### mvp.md
**Owner:** Product Manager Agent  
**Purpose:** The exact and precise scope of the MVP. The Developer Agent must not build beyond this. The Spec Critic uses this as the boundary for what must be implemented.  
**Created:** After Product Manager completes planning  

**Format:**
```markdown
# MVP Definition

## In Scope
[Numbered list — every feature the MVP includes]

## Explicitly Out of Scope
[Numbered list — features that will NOT be in MVP, with brief reasoning]

## Definition of Done
The MVP is complete when:
- [ ] [specific, testable condition]
- [ ] [specific, testable condition]

## MVP Success Criteria
This MVP is succeeding if within [timeframe]:
- [metric 1 with specific number]
- [metric 2]
```

---

### user-stories.md
**Owner:** Product Manager Agent  
**Purpose:** Every user story in structured format. The UAT Agent uses these to design test scenarios. The Spec Critic checks that every story has a corresponding implementation.  
**Created:** After Product Manager completes planning  

**Format:**
```markdown
# User Stories

## [Feature Area Name]

### US-001: [Story Title]
As a [specific user type], I want to [specific action], so that [specific benefit].
**Priority:** Must Have / Should Have / Could Have
**Notes:** [additional context, edge cases, or constraints]

### US-002: [Story Title]
[same format]
```

---

### acceptance-criteria.md
**Owner:** Product Manager Agent  
**Purpose:** Testable criteria for every user story. Used by the Spec Critic to verify completeness and by the UAT Agent to validate user acceptance.  
**Created:** After Product Manager completes planning  

**Format:**
```markdown
# Acceptance Criteria

## US-001: [Story Title]
- [ ] Given [context], when [action], then [expected outcome]
- [ ] [specific testable condition]
- [ ] [specific testable condition]

## US-002: [Story Title]
[same format]
```

---

### architecture.md
**Owner:** Architect Agent  
**Purpose:** Full technical system design including ASCII diagram, component descriptions, and data flow. Every agent references this for technical decisions. The Developer must not deviate from it without Engineering Director approval.  
**Created:** After Architect completes design and human approves  
**Updated:** Only with Engineering Director approval; change logged in decisions.md  

**Format:**
```markdown
# System Architecture

## Architecture Diagram (ASCII)
[Full ASCII diagram showing all components and connections]

## Component Descriptions
### [Component Name]
- Role: [what it does]
- Technology: [what it's built with]
- Communicates with: [other components]

## Data Flow
### [Flow Name]
1. [step]
2. [step]

## Infrastructure Overview
[table of all infrastructure components]

## Third-Party Integrations
[table of all external services]

## Key Design Decisions
[table of decisions with rationale]
```

---

### tech-stack.md
**Owner:** Architect Agent  
**Purpose:** Every technology choice with version and reasoning. The Developer must not deviate from this without flagging to the Engineering Director.  
**Created:** After Architect completes design  

**Format:**
```markdown
# Tech Stack

| Layer | Technology | Version | Purpose | Why Chosen | Alternatives Considered |
|---|---|---|---|---|---|

## Environment Variables Required
| Variable | Description | Source |
|---|---|---|
```

---

### api-contracts.md
**Owner:** Architect Agent  
**Purpose:** Every API endpoint defined with complete request/response contracts. The Developer implements exactly what is specified here. The Spec Critic checks that every contract is implemented.  
**Created:** After Architect completes design  

**Format:**
```markdown
# API Contracts

**Base URL:** /api/v1

## [Resource] Endpoints

### [METHOD] /path
Auth required: yes/no
**Request body:**
{ field: type (constraints) }

**Response [status]:**
{ field: type }

**Error responses:**
400: { error: string, fields: object }
401: { error: string }
```

---

### database-schema.md
**Owner:** Architect Agent  
**Purpose:** Complete data model. The Developer implements exactly what is specified. The Spec Critic checks all tables exist with correct schema.  
**Created:** After Architect completes design  

**Format:**
```markdown
# Database Schema

## [table_name]
| Field | Type | Required | Default | Notes |
|---|---|---|---|---|

**Indexes:** [list]
**Relationships:** [list]
**Example record:** { field: value }
```

---

### tasks.md
**Owner:** Developer Agent (initialized by Engineering Director)  
**Purpose:** Live task tracking. Shows exactly what has been built and what remains. Updated after every module and every task completion.  
**Created:** When /build is triggered (Engineering Director writes initial breakdown)  
**Updated:** Developer updates after every task completion  

**Format:**
```markdown
# Task List

**Last Updated:** [timestamp]

| ID | Module | Task | Status | Completed At | Notes |
|---|---|---|---|---|---|

## Status Options
- TODO: Not started
- IN PROGRESS: Currently being worked on
- DONE: Complete and verified
- BLOCKED: Cannot proceed — blocker noted in Notes column
```

---

### decisions.md
**Owner:** Engineering Director  
**Purpose:** Log of every significant technical or product decision made during the project. Prevents decisions from being relitigated and provides context for future agents and team members.  
**Created:** When Engineering Director is first activated  
**Updated:** Continuously throughout the project  

**Format:**
```markdown
# Decision Log

## D-001: [Decision Title]
**Date:** [date]
**Decision:** [what was decided — one sentence]
**Context:** [why this decision needed to be made]
**Rationale:** [why this option was chosen]
**Alternatives Considered:** [what else was evaluated and why rejected]
**Approved By:** [who made the final call]
**Impact:** [what systems or agents this affects]

---
```

---

### risks.md
**Owner:** Engineering Director  
**Purpose:** Every identified risk, its severity, probability, mitigation plan, and current status. The Orchestrator checks this before advancing phases.  
**Created:** During pre-build architecture review  
**Updated:** Continuously — new risks added, resolved risks updated  

**Format:**
```markdown
# Risk Register

| ID | Description | Severity | Probability | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|

## Severity Definitions
- Critical: Blocks launch completely if not resolved
- High: Significant impact on quality, security, or functionality
- Medium: Should be addressed but won't block launch
- Low: Best practice improvement
```

---

### bugs.md
**Owner:** Developer Agent (writes fixes); Critics (write discovered issues)  
**Purpose:** Complete history of every bug found and fixed. Never delete entries — update their status. Used by the Developer to track fixes and by the Orchestrator to verify all issues are resolved.  
**Created:** When first bug is reported (during or after Module 1)  
**Updated:** Critics add new bugs; Developer updates status when fixed  

**Format:**
```markdown
# Bug Tracker

## [SOURCE]-[ID] — e.g., BC-001, SC-002, SEC-003, UX-004
**Source:** Build Critic / Spec Critic / Security Critic / UX Critic / SIT Agent / UAT Agent
**Severity:** Critical / High / Medium / Low / Blocker
**Module:** [module name]
**File:** [path/to/file.ts] (if applicable)
**Line:** [line number] (if applicable)
**Description:** [what is wrong]
**Fix Required:** [specific instruction]
**Fix Applied:** [what was changed — filled in by Developer]
**Status:** Open / Fixed / Verified / Won't Fix
**Reported:** [timestamp]
**Fixed:** [timestamp]
```

---

### agent-status.md
**Owner:** Engineering Director and Orchestrator (both maintain it)  
**Purpose:** Real-time status of every agent. The Orchestrator updates this after every phase transition. No agent's status should ever be unknown.  
**Created:** When /start is run  
**Updated:** After every agent action, phase transition, or status change  

**Format:**
```markdown
# Agent Status

**Last Updated:** [timestamp]
**Current Phase:** [phase name]

| Agent | Status | Current Task | Last Updated | Blockers |
|---|---|---|---|---|
```

---

### sit-report.md
**Owner:** SIT Agent  
**Purpose:** Complete System Integration Test results. Read by the Orchestrator to determine whether UAT can proceed.  
**Created:** When SIT Agent runs  
**Updated:** If SIT is re-run after fixes  

**Format:** See `sit-agent.md` for full report structure.

---

### uat-report.md
**Owner:** UAT Agent  
**Purpose:** Complete User Acceptance Test results for all four personas. Read by the Orchestrator to determine whether /ship can proceed.  
**Created:** When UAT Agent runs  
**Updated:** If UAT is re-run after fixes  

**Format:** See `uat-agent.md` for full report structure.

---

### deployment-guide.md
**Owner:** Deployment Agent  
**Purpose:** Complete, step-by-step guide to deploying the application. Written so a junior developer with no context can follow it successfully.  
**Created:** When Deployment Agent runs (after UAT passes)  

**Format:** See `deployment.md` for full 8-section structure.

---

### demo-script.md
**Owner:** Demo Agent  
**Purpose:** 10-minute live demo guide with scene-by-scene narration, talking points, and Q&A preparation.  
**Created:** When Demo Agent runs (after Deployment Agent completes)  

---

### feature-walkthrough.md
**Owner:** Demo Agent  
**Purpose:** Plain-language reference document for every feature. Zero technical jargon. Written for clients, investors, or non-technical stakeholders.  
**Created:** When Demo Agent runs  

---

### pitch-summary.md
**Owner:** Demo Agent  
**Purpose:** One-page executive summary of the product — problem, solution, features, market, business model, and differentiation.  
**Created:** When Demo Agent runs  

---

## CONFLICT RESOLUTION PROTOCOL

When two files contain contradictory information, follow this hierarchy:

1. `vision.md` — highest authority on product direction
2. `prd.md` — highest authority on feature requirements
3. `mvp.md` — highest authority on build scope
4. `architecture.md` — highest authority on technical design
5. `api-contracts.md` / `database-schema.md` — highest authority on implementation contracts

A lower-priority file cannot override a higher-priority file without explicit human approval documented in `decisions.md`.

---

## VERSIONING CONVENTION

When an agent makes a significant update to a file originally written by another agent, add a version header at the top of the file:

```markdown
---
**Revision:** [N]
**Updated by:** [Agent Name]
**Date:** [date]
**Reason:** [brief explanation]
---
```

This ensures the history of significant document changes is preserved inline.
