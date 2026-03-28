# Workflow Execution Plan: Project Setup

## 1. Overview

**Workflow Name:** `project-setup`  
**Workflow File:** `ai_instruction_modules/ai-workflow-assignments/dynamic-workflows/project-setup.md`

**Project Name:** workflow-orchestration-queue (OS-APOW)  
**Project Description:** An autonomous agentic orchestration platform that transforms GitHub Issues into "Execution Orders" fulfilled by specialized AI agents. The system uses a 4-pillar architecture (Ear/State/Brain/Hands) to enable headless, zero-touch software development.

**Total Number of Assignments:** 6 main assignments + 2 event assignments (8 total)

**High-Level Summary:** This workflow initializes a freshly created repository from the template, creates a comprehensive application plan, scaffolds the project structure, creates agent-focused documentation, captures lessons learned, and merges the setup PR. The system is designed to be self-bootstrapping - after Phase 1 is complete, the AI will build its own remaining features.

---

## 2. Project Context Summary

### Technology Stack
- **Language:** Python 3.12+
- **Framework:** FastAPI (webhooks), Uvicorn (ASGI server)
- **Package Manager:** uv (Rust-based, replaces pip/poetry)
- **Validation:** Pydantic (schemas, settings management)
- **HTTP Client:** httpx (async, replaces requests)
- **Containerization:** Docker, DevContainers
- **CLI Tools:** gh (GitHub CLI), opencode CLI (agent runtime)

### Key Architecture Components
1. **The Ear (Notifier Service):** FastAPI webhook receiver with HMAC signature validation
2. **The State (GitHub Queue):** GitHub Issues as database using labels (agent:queued, agent:in-progress, agent:success, agent:error)
3. **The Brain (Sentinel Orchestrator):** Async polling service that claims tasks and manages worker lifecycle
4. **The Hands (Opencode Worker):** DevContainer-based AI agent executing markdown instruction modules

### Repository Details
- **Repository:** workflow-orchestration-queue-oscar93-b (from template)
- **Branch Strategy:** main (production), develop (integration)
- **Project Management:** GitHub Projects with Kanban columns (Not Started, In Progress, In Review, Done)

### Special Constraints
1. **SHA Pinning:** ALL GitHub Actions must be pinned to full commit SHA (no @v4, @main tags)
2. **Docker Healthcheck:** Must use Python stdlib (no curl in base image)
3. **Editable Installs:** COPY src/ BEFORE uv pip install -e .
4. **Resource Limits:** Worker containers capped at 2 CPUs, 4GB RAM
5. **Credential Scrubbing:** All logs posted to GitHub must strip secrets (ghp_*, sk-*, Bearer, etc.)
6. **Concurrency Control:** Use assign-then-verify pattern for task claiming

### Security Model
- HMAC SHA256 verification on all webhooks
- Ephemeral credentials (temporary env vars, destroyed on container exit)
- Network isolation (workers in separate Docker network)
- Credential scrubbing before posting logs to GitHub

### Development Phases
- **Phase 0 (Seeding):** Manual clone and setup (current)
- **Phase 1 (Sentinel MVP):** Persistent polling, shell-bridge execution
- **Phase 2 (The Ear):** FastAPI webhooks, sub-second task ingestion
- **Phase 3 (Deep Orchestration):** Hierarchical decomposition, self-healing

---

## 3. Assignment Execution Plan

### Assignment 1: create-workflow-plan ✅ COMPLETE

**Goal:** Create a comprehensive workflow execution plan documenting how each assignment will be executed in the context of this project.

**Key Acceptance Criteria:**
- Dynamic workflow file read and understood
- Every workflow assignment traced and read
- All plan_docs/ files read and summarized
- Plan presented to stakeholder and approved
- Plan committed as plan_docs/workflow-plan.md

**Project-Specific Notes:**
- This assignment is currently being executed
- Project has complex 4-pillar architecture requiring deep understanding
- Plan docs include detailed review and simplification reports with actionable recommendations

**Prerequisites:** None (first assignment)

**Dependencies:** None

**Risks/Challenges:**
- Ensuring all 5 plan_docs are thoroughly analyzed
- Capturing all project-specific nuances (SHA pinning, Docker healthcheck, etc.)

**Events:** None (this is the pre-script-begin event assignment)

---

### Assignment 2: init-existing-repository

**Goal:** Initialize the repository by creating a branch, importing labels/rulesets, creating a GitHub Project, and opening a setup PR.

**Key Acceptance Criteria:**
- New branch created (dynamic-workflow-project-setup) - MUST BE FIRST
- Branch protection ruleset imported from .github/protected-branches_ruleset.json
- GitHub Project created with Kanban columns
- Labels imported from .github/.labels.json
- Workspace and devcontainer files renamed
- PR created from branch to main

**Project-Specific Notes:**
- Repository already cloned from template workflow-orchestration-queue-oscar93-b
- Ruleset import requires PAT with administration:write scope
- Use scripts/import-labels.ps1 for label import
- Devcontainer rename: workflow-orchestration-queue-devcontainer
- Workspace rename: workflow-orchestration-queue.code-workspace
- PR will remain open until all subsequent assignments complete

**Prerequisites:**
- GitHub authentication with scopes: repo, project, read:project, read:user, user:email
- administration:write scope on target repository for ruleset import
- scripts/test-github-permissions.ps1 verification recommended

**Dependencies:** create-workflow-plan (for context)

**Risks/Challenges:**
- Ruleset import may fail if PAT lacks administration:write scope
- PR creation fails if no commits pushed to branch first
- Label import script must be executed from correct directory

**Events:**
- post-assignment-complete: validate-assignment-completion
- post-assignment-complete: report-progress

---

### Assignment 3: create-app-plan

**Goal:** Create a comprehensive application plan based on the planning documents, documented as a GitHub Issue with linked milestones.

**Key Acceptance Criteria:**
- Application template thoroughly analyzed
- Plan documented in GitHub Issue using application-plan.md template
- Tech stack documented in plan_docs/tech-stack.md
- Architecture documented in plan_docs/architecture.md
- Milestones created and linked to planning issue
- Issue added to GitHub Project
- Appropriate labels applied (planning, documentation)

**Project-Specific Notes:**
- This is PLANNING ONLY - no code implementation
- Complex 4-pillar architecture requires careful breakdown
- 4 development phases must be documented
- Security model (HMAC, scrubbing, isolation) must be addressed
- Use template from .github/ISSUE_TEMPLATE/application-plan.md

**Prerequisites:**
- Repository initialized (init-existing-repository complete)
- Branch exists with initial commits

**Dependencies:**
- init-existing-repository (needs branch)
- plan_docs/ files must exist and be readable

**Risks/Challenges:**
- Understanding complex self-bootstrapping architecture
- Mapping 4 pillars to concrete implementation phases
- Balancing detail vs. abstraction in plan

**Events:**
- pre-assignment-begin: gather-context
- on-assignment-failure: recover-from-error
- post-assignment-complete: report-progress
- post-assignment-complete: validate-assignment-completion

**Note:** Do NOT apply orchestration:plan-approved label here - that's done by post-script-complete event after all setup completes.

---

### Assignment 4: create-project-structure

**Goal:** Create the actual project structure and scaffolding including solution files, Docker configs, CI/CD workflows, and documentation structure.

**Key Acceptance Criteria:**
- Solution/project structure created (pyproject.toml, uv.lock)
- All required directories established (src/, tests/, scripts/, docs/)
- Docker configurations created (Dockerfile, docker-compose.yml)
- CI/CD pipeline structure established (.github/workflows/)
- Documentation structure created (README.md, docs/)
- Repository summary created (.ai-repository-summary.md)
- Initial commit made with complete scaffolding
- ALL GitHub Actions pinned to specific commit SHA

**Project-Specific Notes:**
- Python project with uv package manager
- Key files: src/orchestrator_sentinel.py, src/notifier_service.py
- Models: src/models/work_item.py (unified), src/models/github_events.py
- Queue: src/queue/github_queue.py (consolidated, shared)
- Docker healthcheck MUST use Python stdlib (no curl):
  ```yaml
  healthcheck:
    test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]
  ```
- Editable installs require COPY src/ before uv pip install -e .
- Resource constraints: 2 CPUs, 4GB RAM for workers
- Environment vars: GITHUB_TOKEN, GITHUB_ORG, SENTINEL_BOT_LOGIN (only 3 required for MVP)

**Prerequisites:**
- Application plan created and approved
- Branch exists with planning commits

**Dependencies:**
- create-app-plan (needs the plan)
- init-existing-repository (needs branch)

**Risks/Challenges:**
- Docker healthcheck syntax (no curl available)
- SHA pinning all GitHub Actions (must look up each SHA)
- Ensuring editable installs work (COPY before pip)
- Validating build/test/lint commands work

**Events:**
- post-assignment-complete: validate-assignment-completion
- post-assignment-complete: report-progress

---

### Assignment 5: create-agents-md-file

**Goal:** Create a comprehensive AGENTS.md file at repository root providing AI coding agents with context and instructions they need to work effectively on the project.

**Key Acceptance Criteria:**
- AGENTS.md exists at repository root
- Contains project overview, tech stack, setup commands
- Contains project structure / directory layout
- Contains code style and conventions
- Contains testing instructions
- All listed commands have been validated by running them
- File is committed and pushed to working branch
- Stakeholder approval obtained

**Project-Specific Notes:**
- Complements README.md (targets AI agents specifically)
- Must document: uv sync, uv run pytest, uv run fastapi dev, docker compose up
- Cross-reference with .ai-repository-summary.md
- Include Python 3.12+ requirement, uv usage, FastAPI patterns
- Document Docker healthcheck workaround (no curl)
- Note SHA pinning requirement for all GitHub Actions

**Prerequisites:**
- Repository initialized
- Project structure created
- Build/test commands available and working

**Dependencies:**
- create-project-structure (needs actual structure to document)
- init-existing-repository (needs branch)

**Risks/Challenges:**
- Commands must be validated before documenting
- Ensuring AGENTS.md doesn't duplicate README.md
- Keeping instructions agent-focused (direct, actionable)

**Events:**
- post-assignment-complete: validate-assignment-completion
- post-assignment-complete: report-progress

---

### Assignment 6: debrief-and-document

**Goal:** Perform comprehensive debriefing capturing key learnings, insights, and areas for improvement from the completed workflow.

**Key Acceptance Criteria:**
- Detailed debrief report created using structured template
- Report documented in .md file format
- All 12 required sections complete
- All deviations from assignments documented
- Execution trace saved (debrief-and-document/trace.md)
- Report reviewed and approved by stakeholders
- Report committed and pushed

**Project-Specific Notes:**
- Must flag plan-impacting findings as ACTION ITEMS
- Recommend: (a) file new issue for discovered work, or (b) update later phase descriptions
- Critical to capture deviations from 4-pillar architecture
- Document any issues with SHA pinning, Docker healthchecks, editable installs
- Assess if next 1-2 upcoming phases still make sense given learnings

**Prerequisites:**
- All main assignments completed
- Workflow outputs available for review

**Dependencies:**
- init-existing-repository
- create-app-plan
- create-project-structure
- create-agents-md-file

**Risks/Challenges:**
- Capturing all deviations comprehensively
- Identifying subtle plan-impacting discoveries
- Creating actionable recommendations

**Events:**
- post-assignment-complete: validate-assignment-completion
- post-assignment-complete: report-progress

---

### Assignment 7: pr-approval-and-merge

**Goal:** Complete the full PR approval and merge process including resolving all PR comments, obtaining approval, merging, and closing associated issues.

**Key Acceptance Criteria:**
- All CI/CD status checks pass before code review
- CI remediation loop executed (up to 3 attempts) if checks fail
- Code review delegated to code-reviewer subagent (NOT self-review)
- ai-pr-comment-protocol.md workflow executed
- All review comments resolved
- Stakeholder/Delegating Agent approval obtained
- Merge performed successfully
- Source branch deleted
- Related issues closed

**Project-Specific Notes:**
- Input: $pr_num from init-existing-repository output
- This is an automated setup PR - self-approval by orchestrator is acceptable
- No human stakeholder approval required
- CI remediation loop MUST still be executed (up to 3 fix cycles)
- Must follow ai-pr-comment-protocol.md exactly
- GraphQL verification artifacts required
- After merge: delete setup branch, close setup issues

**Prerequisites:**
- All assignments completed
- PR exists with all changes
- CI configured and running

**Dependencies:**
- init-existing-repository (provides $pr_num)
- All subsequent assignments (changes in PR)

**Risks/Challenges:**
- CI failures requiring remediation
- PR review comments requiring resolution
- Merge conflicts with main branch
- Ensuring all changes are committed before merge

**Events:** None (final assignment)

---

### Event Assignment A: validate-assignment-completion

**Goal:** Validate that a completed assignment has successfully met all its acceptance criteria and that all outputs are functional.

**Key Acceptance Criteria:**
- All required files from assignment exist
- All verification commands pass
- Validation report created documenting results
- Pass/fail status determined
- If failed, specific remediation steps provided

**Project-Specific Notes:**
- Must be delegated to independent qa-test-engineer agent
- Validates GitHub operations via live API queries
- Creates validation report in docs/validation/
- Blocks progression if validation fails

**When Executed:** After each main assignment completes (post-assignment-complete event)

---

### Event Assignment B: report-progress

**Goal:** Provide progress reporting, output capture, and validation checkpoints after each workflow step completes.

**Key Acceptance Criteria:**
- Structured progress report generated
- All step outputs captured and recorded
- Step acceptance criteria validated
- Workflow state checkpointed
- Action items filed as GitHub issues (MANDATORY)

**Project-Specific Notes:**
- Includes deviations and plan-impacting discoveries
- All findings MUST be filed as GitHub issues
- Provides resume-from-checkpoint capability
- Optional user notifications for long-running workflows

**When Executed:** After each main assignment completes (post-assignment-complete event)

---

## 4. Sequencing Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    PROJECT-SETUP WORKFLOW                        │
└─────────────────────────────────────────────────────────────────┘

┌─ PRE-SCRIPT-BEGIN EVENT ─────────────────────────────────────┐
│  1. create-workflow-plan ──────────────────────────────► [1] │
│     └─ Output: plan_docs/workflow-plan.md                     │
└───────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─ MAIN ASSIGNMENTS ───────────────────────────────────────────┐
│                                                               │
│  2. init-existing-repository ─────────────────────────► [2]  │
│     ├─ Create branch: dynamic-workflow-project-setup         │
│     ├─ Import ruleset (requires admin:write)                 │
│     ├─ Create GitHub Project                                 │
│     ├─ Import labels                                         │
│     ├─ Rename devcontainer/workspace files                   │
│     └─ Create PR (output: $pr_num)                           │
│                                                               │
│     ┌─ post-assignment-complete ───────────────────────┐     │
│     │  validate-assignment-completion ───────────► [A] │     │
│     │  report-progress ──────────────────────────► [B] │     │
│     └──────────────────────────────────────────────────┘     │
│                              │                                │
│                              ▼                                │
│  3. create-app-plan ─────────────────────────────────► [3]   │
│     ├─ Analyze plan_docs/                                    │
│     ├─ Create planning issue                                 │
│     ├─ Create tech-stack.md                                  │
│     ├─ Create architecture.md                                │
│     ├─ Create milestones                                     │
│     └─ Link to GitHub Project                                │
│                                                               │
│     ┌─ post-assignment-complete ───────────────────────┐     │
│     │  validate-assignment-completion ───────────► [A] │     │
│     │  report-progress ──────────────────────────► [B] │     │
│     └──────────────────────────────────────────────────┘     │
│                              │                                │
│                              ▼                                │
│  4. create-project-structure ─────────────────────────► [4]  │
│     ├─ Create pyproject.toml, uv.lock                        │
│     ├─ Create src/ structure                                 │
│     ├─ Create Docker configs                                 │
│     ├─ Create CI/CD workflows (SHA-pinned)                   │
│     ├─ Create documentation structure                        │
│     └─ Create .ai-repository-summary.md                      │
│                                                               │
│     ┌─ post-assignment-complete ───────────────────────┐     │
│     │  validate-assignment-completion ───────────► [A] │     │
│     │  report-progress ──────────────────────────► [B] │     │
│     └──────────────────────────────────────────────────┘     │
│                              │                                │
│                              ▼                                │
│  5. create-agents-md-file ────────────────────────────► [5]  │
│     ├─ Create AGENTS.md at root                              │
│     ├─ Document setup/build/test commands                    │
│     ├─ Validate all commands                                 │
│     └─ Commit and push                                       │
│                                                               │
│     ┌─ post-assignment-complete ───────────────────────┐     │
│     │  validate-assignment-completion ───────────► [A] │     │
│     │  report-progress ──────────────────────────► [B] │     │
│     └──────────────────────────────────────────────────┘     │
│                              │                                │
│                              ▼                                │
│  6. debrief-and-document ─────────────────────────────► [6]  │
│     ├─ Create debrief report                                 │
│     ├─ Document deviations                                   │
│     ├─ Create trace.md                                       │
│     ├─ Flag plan-impacting findings                          │
│     └─ Commit and push                                       │
│                                                               │
│     ┌─ post-assignment-complete ───────────────────────┐     │
│     │  validate-assignment-completion ───────────► [A] │     │
│     │  report-progress ──────────────────────────► [B] │     │
│     └──────────────────────────────────────────────────┘     │
│                              │                                │
│                              ▼                                │
│  7. pr-approval-and-merge ────────────────────────────► [7]  │
│     ├─ Input: $pr_num from [2]                               │
│     ├─ Verify CI passes (up to 3 remediation cycles)         │
│     ├─ Delegate code review                                   │
│     ├─ Resolve all PR comments                               │
│     ├─ Obtain approval (self-approval OK for setup)          │
│     ├─ Merge PR                                               │
│     ├─ Delete setup branch                                   │
│     └─ Close setup issues                                    │
│                                                               │
└───────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─ POST-SCRIPT-COMPLETE EVENT ─────────────────────────────────┐
│  Apply label: orchestration:plan-approved                     │
│  to the application plan issue from [3]                       │
└───────────────────────────────────────────────────────────────┘

Legend:
[1-7] = Main assignments
[A]   = validate-assignment-completion (event)
[B]   = report-progress (event)
```

---

## 5. Open Questions

1. **Ruleset Import Scope:** Does the GH_ORCHESTRATION_AGENT_TOKEN have the `administration:write` scope required for ruleset import in `init-existing-repository`? If not, the assignment should be modified to skip ruleset import or request scope elevation.

2. **GitHub Project Permissions:** Can the authenticated user create GitHub Projects linked to the repository? This requires `project` and `read:project` scopes. Should be verified with `scripts/test-github-permissions.ps1`.

3. **Template Location:** The `create-app-plan` assignment references `.github/ISSUE_TEMPLATE/application-plan.md`. Does this template exist in the cloned repository, or should it be created as part of `create-project-structure`?

4. **Sentinel Bot Account:** The plan references `SENTINEL_BOT_LOGIN` for the assign-then-verify locking pattern. Is this environment variable already set, or should it be configured during `init-existing-repository`? What is the correct bot account login?

5. **Milestone Naming:** The plan references phases (Phase 1: Foundation, Phase 2: The Ear, etc.). Should milestones follow this naming convention, or use a different structure?

6. **Cross-Repo Polling:** The Simplification Report (S-5) recommends deferring cross-repo polling to a future phase. Should the initial implementation only support single-repo mode via `GITHUB_REPO` env var?

7. **Environment Variables:** The Simplification Report (S-3) recommends reducing to 3 required env vars: `GITHUB_TOKEN`, `GITHUB_ORG`, `SENTINEL_BOT_LOGIN`. Should other tuning parameters (poll interval, heartbeat interval, etc.) be hardcoded with defaults?

8. **Post-Merge Actions:** After the setup PR is merged, should the orchestrator automatically create issues for Phase 1 implementation, or wait for manual triggering?

---

**Plan Prepared By:** Planner Agent  
**Date:** 2026-03-28  
**Status:** ✅ APPROVED  
**Approved By:** Orchestrator  
**Approval Date:** 2026-03-28

---

## Resolution Trace

| File | URL | Status |
|------|-----|--------|
| project-setup.md | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/dynamic-workflows/project-setup.md | ✅ Read |
| create-workflow-plan.md | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/create-workflow-plan.md | ✅ Read |
| init-existing-repository.md | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/init-existing-repository.md | ✅ Read |
| create-app-plan.md | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/create-app-plan.md | ✅ Read |
| create-project-structure.md | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/create-project-structure.md | ✅ Read |
| create-agents-md-file.md | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/create-agents-md-file.md | ✅ Read |
| debrief-and-document.md | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/debrief-and-document.md | ✅ Read |
| pr-approval-and-merge.md | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/pr-approval-and-merge.md | ✅ Read |
| validate-assignment-completion.md | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/validate-assignment-completion.md | ✅ Read |
| report-progress.md | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/report-progress.md | ✅ Read |
| OS-APOW Development Plan v4.2.md | plan_docs/OS-APOW Development Plan v4.2.md | ✅ Read |
| OS-APOW Architecture Guide v3.2.md | plan_docs/OS-APOW Architecture Guide v3.2.md | ✅ Read |
| OS-APOW Implementation Specification v1.2.md | plan_docs/OS-APOW Implementation Specification v1.2.md | ✅ Read |
