# How to Use the AI Startup Factory

A complete guide to building a production-ready product from a raw idea using the multi-agent system in this `.claude/` folder.

---

## What This Is

The AI Startup Factory is a multi-agent system that takes a startup idea and drives it through five phases — **Discovery → Planning → Build → Test → Delivery** — using 15 specialized agents coordinated by an Orchestrator. Every agent reads from and writes to a shared memory called the **Project Brain** (`/project-brain/`), so context is never lost between steps.

You control the system with **5 slash commands**. The agents do the work. You approve at key checkpoints.

---

## The 30-Second Version

```
/start [your idea]   → Get interviewed about your idea (10 questions)
/plan                → Get a roadmap + architecture (you approve both)
/build               → Code is built in 7 modules, reviewed by 4 critics
/test                → Integration + user acceptance testing
/ship                → Deployment guide + demo materials + final summary
```

Run them in order. Don't skip. Each command checks that the previous phase finished before it will run.

---

## Before You Start

**Prerequisites:**
- This `.claude/` folder must be in your project root (it is).
- That's it. No idea is too vague — the Discovery Agent will refine it with you.

**Mindset:** This system is deliberately slow and thorough. It asks one question at a time. It refuses to advance with broken code. That friction is the point — it's what produces a product that actually works.

---

## The Five Phases — Step by Step

### Phase 1 — Discovery (`/start`)

**You run:**
```
/start an app that helps freelancers track unpaid invoices
```

**What happens:**
1. The system creates the `/project-brain/` workspace (21 files).
2. The Discovery Agent introduces itself and asks **one question at a time** — 10 questions total covering the problem, target user, competition, monetization, MVP scope, and success metrics.
3. Answer each one before the next appears. Be specific — depth here shapes everything downstream.
4. After question 10, you get a **full summary**. Reply `YES` to confirm, or tell it what to change.

**You get:** `vision.md` and `prd.md`

**Your job:** Answer honestly and specifically. Confirm the summary only when it truly captures your vision.

---

### Phase 2 — Planning (`/plan`)

**You run:**
```
/plan
```

**What happens:**
1. **Product Manager Agent** turns your PRD into a MoSCoW-prioritized roadmap, MVP scope, user stories, and testable acceptance criteria. It presents a summary → **you approve** (`YES`).
2. **Architect Agent** designs the full system — tech stack (with reasoning), API contracts, database schema, and an ASCII architecture diagram. It presents → **you approve** (`YES`).
3. **Engineering Director** cross-checks all docs for gaps and conflicts, then initializes the risk and decision logs.

**You get:** `roadmap.md`, `mvp.md`, `user-stories.md`, `acceptance-criteria.md`, `architecture.md`, `tech-stack.md`, `api-contracts.md`, `database-schema.md`, plus `risks.md` and `decisions.md`.

**Your job:** Two approval gates. Push back if the plan or architecture doesn't match your intent — it's cheap to change now, expensive to change after code is written.

---

### Phase 3 — Build (`/build`)

**You run:**
```
/build
```
(or `/build 4` to resume from Module 4)

**What happens — the build loop:**
The Developer Agent builds **7 modules in strict order**:

1. Scaffolding → 2. Database → 3. Authentication → 4. Core API → 5. Frontend → 6. Integration → 7. Polish

After **each** module: the **Build Critic** and **Spec Critic** review it.
- Any `FAIL` → the issue goes to `bugs.md`, the Developer fixes *only* that issue, critics re-run. The loop repeats until `PASS`.
- No module advances while it has a failure.

After all 7 modules: a **final pass of all four critics** runs together — Build, Spec, **Security**, and **UX**. Same loop until all four pass.

**You get:** Working code + a fully updated `tasks.md` and `bugs.md`.

**Your job:** Mostly watch. This phase is autonomous. If a blocking architectural problem surfaces, the system pauses and asks you.

---

### Phase 4 — Test (`/test`)

**You run:**
```
/test
```

**What happens:**
1. **SIT Agent** runs 6 end-to-end flows (registration, login, auth, CRUD, cross-user isolation, sessions) → writes `sit-report.md`.
   - **Any blocker → UAT is blocked.** Fix via `/build`, then `/test` again.
2. **UAT Agent** simulates 4 personas — Beginner, Power User, Admin, and **Malicious User** (IDOR, SQL injection, XSS, brute force) → writes `uat-report.md`.
   - **Any critical failure → `/ship` is blocked.**

**You get:** `sit-report.md` and `uat-report.md`.

**Your job:** Review the reports. If there are non-blocking issues, the system asks whether to proceed — you decide.

---

### Phase 5 — Delivery (`/ship`)

**You run:**
```
/ship
```

**What happens:**
1. **Deployment Agent** writes an 8-section `deployment-guide.md` (env vars, DB setup, 3 hosting options, CI/CD pipeline, monitoring, rollback).
2. **Demo Agent** writes `demo-script.md` (10-min presentation), `feature-walkthrough.md` (plain-language), and `pitch-summary.md` (one-pager).
3. You get a **complete project summary** with everything that was built, tested, and delivered.

**Your job:** Take the materials and launch.

---

## The Golden Rules

| Rule | Why |
|---|---|
| **Run commands in order** | Each phase depends on the previous one's outputs. |
| **Don't skip approval gates** | `/plan` has two `YES` checkpoints. They protect you from building the wrong thing. |
| **Trust the critic loop** | If a critic says FAIL, the code really is broken or incomplete. Let the loop finish. |
| **Blockers are hard gates** | SIT blockers stop UAT. UAT critical failures stop shipping. These cannot be overridden. |
| **The Project Brain is truth** | If you want to understand any decision, read the relevant `/project-brain/` file. |

---

## Common Questions

**Can I skip straight to `/build`?**
No. `/build` checks that architecture exists and planning is complete. Run `/start` and `/plan` first.

**A critic keeps failing — what do I do?**
Let it loop. The Developer Agent fixes the reported issues and the critic re-runs automatically. If it's stuck on a genuine architecture conflict, the system escalates to you.

**Can I change my idea mid-way?**
Yes, but understand the cost. Small changes during Planning are cheap. After `/build`, changes mean re-running the build and test loops. For a new direction, update `vision.md`/`prd.md` and re-run `/plan`.

**Where's the actual code?**
The agents build it into your project per the structure defined in `architecture.md`. The `/project-brain/` folder holds the planning, tracking, and delivery documents — the "brain," not the code.

**What if `/test` finds non-critical issues?**
The system shows them and asks if you want to proceed. Non-critical issues don't block — they get logged for the next release. You make the call.

**How do I do Phase 2 of my product (post-MVP)?**
Update `vision.md` and `prd.md` with the new scope, then run `/plan` again. The roadmap already lists Phase 2 "Should Have" features as your starting point.

---

## File Map — Where Everything Lives

```
.claude/
├── agents/
│   ├── core/         ← orchestrator, discovery, product-manager,
│   │                    architect, engineering-director, developer
│   ├── critics/      ← build, spec, security, ux
│   ├── testing/      ← sit-agent, uat-agent
│   └── delivery/     ← deployment, demo
├── commands/         ← start, plan, build, test, ship
└── memory/
    └── project-brain-template.md   ← defines every Project Brain file

/project-brain/       ← created by /start; the shared memory
                         (vision, prd, roadmap, architecture, tasks,
                          bugs, reports, demo materials, etc.)
```

To understand any agent's exact behavior, open its file in `.claude/agents/`.
To understand any Project Brain file's format and owner, see `.claude/memory/project-brain-template.md`.

---

## Your First Run — Copy/Paste Start

```
/start [describe your idea in one or two sentences]
```

Then just follow the agents. Answer the questions, approve the plans, and let the critics do their job. By the time you run `/ship`, you'll have a tested product and everything you need to launch it.
