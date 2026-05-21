---
name: code-brain
description: "Gives Claude a persistent brain for your project - structured memory, session handoffs, and context that survives across agents and restarts. Use at the start of every project session, when handing off to a new agent, or when resuming after a break. Triggers on: 'start a session', 'resume the project', 'where were we', 'brief me on the project', 'what is the current state', 'hand off to next agent', 'close the session', 'save progress', 'init code-brain', /code-brain init, /code-brain start, /code-brain close, /code-brain status, /code-brain save."
license: MIT
metadata:
  author: thisiskishor
  version: 1.1.0
---

# Code-Brain

> Persistent memory for AI agents - structured context that survives sessions, agents, and restarts. Every session starts fully briefed. Every session ends with a clean handoff. Nothing forgotten, duplicated, or contradicted.

**Author:** Kishor Gartaula ([@thisiskishor](https://github.com/thisiskishor)) - [kishorgartaula.com.np](https://www.kishorgartaula.com.np)
**Version:** 1.1.0 - Built on the AI Brain Protocol base, significantly expanded.
**License:** MIT (with attribution requirement — see [NOTICE.md](../NOTICE.md))

Claude forgets everything when a session ends. Code-Brain fixes that. It gives Claude a structured brain for your project - session memory, agent handoffs, and context that survives restarts, new sessions, and multiple agents working on the same codebase. It is built on the AI Brain Protocol - a session management pattern developed through building live, complex projects - and expanded with a compressed entry point, dedicated action queue, cross-session lessons accumulator, mid-session checkpoints, and a session lock system. Every session starts fully oriented. Every session ends with a clean handoff written for the next agent, not the current one.

## When to Use This Skill

Use Code-Brain when you:

- **Work on the same project across multiple sessions** — Stay oriented when picking up work days or weeks later
- **Hand off code to teammates** — Write a session handoff, not an email. HANDOFF.md is the story.
- **Work in large codebases** — Session memory means you don't reload 100 files of context every time
- **Manage long-running features** — Lessons accumulate in PATTERNS.md so you don't repeat mistakes
- **Collaborate asynchronously** — No oral handoffs needed. Every session closes with full documentation.
- **Track architectural decisions** — DECISIONS.md keeps debates from happening twice
- **Work solo but switch between projects** — BRIEF.md gives fast re-entry

**Who benefits most:**
- Solo developers switching between multiple projects
- Team leads managing code across multiple engineers
- Startup teams in different timezones
- Teams shipping complex features that span many sessions
- Anyone tired of starting over every session

---

## How to Use (Invocation Examples)

Once installed, invoke Code-Brain with any of these:

### Starting a new project
```
/code-brain init
```
Claude detects your stack, scaffolds `.brain/`, and creates initial templates.

### Beginning a work session
```
/code-brain start
```
Or trigger with natural phrases:
- "Resume the project"
- "Where were we?"
- "Brief me on the current state"
- "Start session"

Claude reads your session memory and orients you in seconds.

### Saving progress mid-session
```
/code-brain save
```
Or:
- "Save progress"
- "Checkpoint"
- "Handing off to another agent"

Updates BRIEF.md and NEXT.md without closing the session.

### Ending a session with full documentation
```
/code-brain close
```
Or:
- "End session"
- "Close session"
- "Wrap up"

Claude writes session docs, updates handoff, and stages everything for your commit.

### Quick health check
```
/code-brain status
```
Or:
- "What's the current state?"
- "Health check"
- "Session status"

Read-only. Safe to run anytime.

---

## Templates and References

All file templates live in `references/templates/`. Token budget guidance is in `references/token-guide.md`. Read the relevant template when writing that file - do not invent formats from memory.

---

## Worked Example: Complete Session Lifecycle

### Scenario

Starting a new Next.js project, running through S00 (init) → S01 (first feature).

### Session Flow

**Step 1: Initialize (S00)**

```
User: /code-brain init

Claude:
✓ Detected: Next.js 14 + TypeScript + PostgreSQL (Supabase)
✓ Stack: Turborepo monorepo, ESLint, Tailwind
✓ Created .brain/ folder with 16 files:
  - ctx/CONVENTIONS.md (filled from tsconfig, package.json)
  - ctx/TOOLS.md (lists available MCPs)
  - rules/DB.md (Supabase patterns)
  - rules/AUTH.md (Session handling)
  - ref/ARCHITECTURE.md (app/ structure mapped)
  - ref/DATABASE.md (schema placeholder)
  - ref/DECISIONS.md (empty, ready for ADRs)
  - PATTERNS.md (empty)
  - BOOT.md (session 0, next is S01)
  - BRIEF.md (compressed orientation)
  - state/, sessions/, and more

Code-Brain initialized for my-saas-app
Stack: Next.js 14
Session: S00 (init) → run /code-brain start to begin S01
```

**Step 2: Start S01**

```
User: /code-brain start

Claude:
✓ Read BRIEF.md (150 tokens - fast orientation)
✓ Loaded BOOT.md, HANDOFF.md, STATE.md
✓ Session L1 (quick fix) detected
✓ Created LOCK.md (session active)
✓ Created .brain/sessions/S01/objective.md

Code-Brain: Session S01 started | L1 | 2026-05-21
Last session: S00 (initialization)
Today's focus: Fix landing page font scaling
Available tools: [Vercel, Supabase, git]
```

**Step 3: Work + Checkpoint (mid-session)**

```
User: /code-brain save

Claude:
✓ Updated NEXT.md (marked font fix done, added new tasks)
✓ Updated BRIEF.md (current progress snapshot)
✓ Added [CHECKPOINT 14:23] to objective.md
  "Fixed font scaling on mobile, now starting auth flow"
✓ Session still active

Code-Brain: Checkpoint saved
BRIEF.md and NEXT.md updated
Session S01 still active - run /code-brain close to end it
```

**Step 4: Close Session**

```
User: /code-brain close

Claude:
✓ Wrote .brain/sessions/S01/delta.md (what changed)
✓ Wrote .brain/sessions/S01/log.md (step-by-step)
✓ Updated HANDOFF.md (for next agent):
  "S01 completed font fixes + began auth flow. 
   Auth partially done in app/(auth)/. 
   Next: finish JWT middleware, test protected routes."
✓ Updated STATE.md (build ✅, tests ✅, landing page feature ✅)
✓ Updated NEXT.md (auth flow moved to S02)
✓ Updated BRIEF.md (<200 tokens, ready for S02)
✓ Appended to sessions/index.md
✓ Deleted LOCK.md

Code-Brain: Session S01 closed
Staged: .brain/ (ready to commit)
Summary: Font scaling + auth setup
Next session: S02
```

---

## Subcommand Detection

Check what the user said or passed as args:

- Contains `init` - execute **MODE: INIT**
- Contains `start` or "resume" or "where were we" or "brief me" - execute **MODE: START**
- Contains `close` or "end session" or "wrap up" - execute **MODE: CLOSE**
- Contains `status` or "what is the state" or "health check" - execute **MODE: STATUS**
- Contains `save` or "checkpoint" or "save progress" - execute **MODE: SAVE**
- Unclear - ask: *"Which mode? init / start / close / status / save"*

---

## Folder Structure

All files live inside `.brain/` at the project root.

```
.brain/
├── BRIEF.md          - ultra-compressed entry point (<200 tokens, always current)
├── BOOT.md           - full load order and JIT trigger map
├── HANDOFF.md        - session narrative (what happened, gaps, watch-outs)
├── NEXT.md           - action queue only (what to do next, in order)
├── STATE.md          - platform health and feature status
├── PATTERNS.md       - cross-session lessons accumulator (append-only)
├── LOCK.md           - active session lock (created at start, deleted at close)
├── ctx/
│   ├── CONVENTIONS.md
│   └── TOOLS.md
├── rules/
│   ├── DB.md
│   ├── AUTH.md
│   ├── API.md
│   └── PAYMENTS.md   (only if payments detected)
├── ref/
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   └── DECISIONS.md
└── sessions/
    ├── index.md
    ├── S{NN}/
    │   ├── objective.md
    │   ├── delta.md
    │   ├── log.md    (L2+ only)
    │   └── snapshot.md (L2+ only)
    └── S{NN}.summary.md
```

---

## MODE: INIT

> Scaffold `.brain/` for a new or existing project. Run once per project.

### Step 1 - Check if already initialized

If `.brain/BOOT.md` exists: tell the user `.brain/` already exists (Session SXX). Run `/code-brain start` to begin a session. Stop.

### Step 2 - Detect project stack

Scan the project root:

| File/Signal | Stack |
|---|---|
| `package.json` with `next` | Next.js |
| `package.json` with `react` | React |
| `package.json` (no framework) | Node.js |
| `requirements.txt` / `pyproject.toml` | Python |
| `Cargo.toml` | Rust |
| `go.mod` | Go |
| `pubspec.yaml` | Flutter/Dart |
| Nothing recognizable | Unknown |

If Unknown or unusual structure: ask the user for a one-paragraph project description or direct stack declaration. If detected: confirm briefly - "Detected: Next.js + TypeScript. Initializing Code-Brain..."

### Step 3 - Lightweight topology scan

- Read `package.json` / `requirements.txt` / equivalent for deps and versions
- Check for existing `README.md`, `CLAUDE.md`, any docs
- List top-level directories
- Run `git log --oneline -5` if git repo
- Note `.env.example` for env var patterns

### Step 4 - Create `.brain/` folder

Create files in this order. Use templates from `references/templates/`:

1. `ctx/CONVENTIONS.md` - fill from scan
2. `ctx/TOOLS.md` - fill from available MCPs and CLIs
3. `rules/DB.md` - only if DB detected
4. `rules/AUTH.md` - only if auth detected
5. `rules/API.md` - only if API routes detected
6. `rules/PAYMENTS.md` - only if payment library detected
7. `ref/ARCHITECTURE.md` - fill from scan
8. `ref/DATABASE.md` - fill from schema if detectable, else placeholder
9. `ref/DECISIONS.md` - empty, ready for first ADR
10. `PATTERNS.md` - empty, ready for first pattern
11. `sessions/index.md` - header row only
12. `STATE.md` - initial state (all features pending)
13. `NEXT.md` - empty queue (user fills first tasks)
14. `HANDOFF.md` - initial handoff (marks S00 = init)
15. `BRIEF.md` - write last (summarizes everything above)
16. `BOOT.md` - write last (references all above, defines load order)

Do NOT create `LOCK.md` during init. Lock is created only when a session starts.

### Step 5 - Confirm

```
Code-Brain initialized for [Project Name]
Stack: [detected stack]
Session: S00 (init) - run /code-brain start to begin S01
Files created: .brain/ (N files)
```

---

## MODE: START

> Begin a session. The fastest path to full context with minimum token spend.

### Step 1 - Check for active lock

If `.brain/LOCK.md` exists: warn the user - "Another session may be active. Check before proceeding. Run /code-brain status to see current state. Continue anyway? (yes/no)" Stop if no.

### Step 2 - Read BRIEF.md first (mandatory)

Read `.brain/BRIEF.md`. This is your fast orientation - under 200 tokens. Extract: session number, build health, single next action. If BRIEF.md does not exist: run MODE: INIT first.

### Step 3 - Read BOOT.md + HANDOFF.md + STATE.md

Read all three. Do NOT skip even if you remember the project.
- BOOT.md: load order, JIT trigger map, session number
- HANDOFF.md: what happened last session, known gaps, watch-outs
- STATE.md: feature completion, bugs, blockers, build health

### Step 4 - Read NEXT.md

Read the action queue. This is what you are doing this session - confirm with the user if the queue matches their intent, or ask what they want to work on if it is empty.

### Step 5 - Read ctx/CONVENTIONS.md + ctx/TOOLS.md

Read both. Declare available tools - which MCP servers are connected, which CLIs are accessible. Note any tool listed in TOOLS.md that is currently unavailable.

### Step 6 - Declare agent capabilities

State explicitly what you have available this session:
```
Available: [list connected MCP servers and CLIs]
Unavailable: [list anything in TOOLS.md that is missing]
```

If a task in NEXT.md requires an unavailable tool, flag it immediately.

### Step 7 - Assess session complexity

Ask the user what they want to accomplish this session if not already stated. Then classify:

| Level | Trigger | Documentation |
|---|---|---|
| L1 - Quick fix | Bug, typo, config tweak, style change | `objective.md` + `delta.md` |
| L2 - Feature | New component, endpoint, UI flow | All 4 session files |
| L3 - Schema/arch | DB migration, new service, refactor | All 4 + update relevant `ref/` files |
| L4 - Major | Auth system, payments, full feature, major refactor | All 4 + ADR entry + all relevant `ref/` updates |

State the level: "This looks like L2 (feature work). I will maintain full session docs."

### Step 8 - JIT load domain files

Load only what applies to this session:

| Touching... | Load |
|---|---|
| DB / ORM / schema | `rules/DB.md` + `ref/DATABASE.md` |
| Auth / sessions / permissions | `rules/AUTH.md` |
| API routes / endpoints | `rules/API.md` + `ref/ARCHITECTURE.md` |
| Payment flows | `rules/PAYMENTS.md` |
| Adding routes or pages | `ref/ARCHITECTURE.md` |
| Architectural decision | `ref/DECISIONS.md` |
| Recurring issue in this area | `PATTERNS.md` |

Do NOT load files for domains you are not touching.

### Step 9 - Create session folder and write objective.md

Create `.brain/sessions/S{NN}/`. Use template from `references/templates/session-files-template.md`.

Write `objective.md`. Do NOT touch any code until objective.md exists.

### Step 10 - Create LOCK.md

```markdown
# LOCK
Session: S{NN}
Started: {YYYY-MM-DD HH:MM}
Agent: Claude
```

### Step 11 - Confirm

```
Code-Brain: Session S{NN} started | L{1-4} | {YYYY-MM-DD}
Last session: [one-line from HANDOFF.md]
Today: [goal from objective.md]
Available tools: [list]
```

---

## MODE: CLOSE

> End the session. Write docs, compress history, update handoff, unlock.

### Step 1 - Write session files

Based on complexity level from session start. Use templates from `references/templates/session-files-template.md`.

Always write `delta.md`. For L2/L3/L4 also write `log.md` and `snapshot.md`.

### Step 2 - Write S{NN}.summary.md

Create `.brain/sessions/S{NN}.summary.md`:

```markdown
# S{NN} Summary - {YYYY-MM-DD}
Built: [one sentence: what was created or changed]
State: [TS: X errors | Build: passing/failing | Tests: X/X]
Next: [one sentence: what the next session should do first]
```

This is what future agents read instead of opening the full session folder.

### Step 3 - Update PATTERNS.md

If this session taught a lesson (a bug pattern, a stack quirk, a "don't do this" discovery) append it to PATTERNS.md now, not later. Use template from `references/templates/PATTERNS-template.md`. If nothing new was learned, skip.

### Step 4 - Overwrite NEXT.md

Update the action queue with what remains. Remove completed tasks. Add new ones discovered this session. Order by priority. Use template from `references/templates/NEXT-template.md`.

### Step 5 - Overwrite HANDOFF.md

Write it to a stranger who has never seen this project. Be specific - file names, function names, migration names, error messages. Use template from `references/templates/HANDOFF-template.md`.

### Step 6 - Update STATE.md

Mark completed features done. Update health checks. Update blockers. Keep under 60 lines. Use template from `references/templates/STATE-template.md`.

### Step 7 - Overwrite BRIEF.md

This is the most important update at close. Must be ≤200 tokens. Use template from `references/templates/BRIEF-template.md`.

```markdown
# [Project Name] - S{NN+1} ready
Build: [✅/❌] | TS: [clean/X errors] | Tests: [X/X]
Next: [single most important task, one line]
Session: S{NN} closed {YYYY-MM-DD} - next is S{NN+1}
Stack: [one-liner]
Brain: /code-brain start to begin S{NN+1}
```

### Step 8 - Overwrite BOOT.md

Update session number and health. Use template from `references/templates/BOOT-template.md`.

### Step 9 - Append to sessions/index.md

Append-only. Never edit past rows.

```
| S{NN} | {YYYY-MM-DD} | [one sentence summary] | {tags} | TS:{X} | Claude |
```

Tags: `init` `feat` `fix` `db` `auth` `payments` `refactor` `ci` `deploy` `storage` `api` `arch`

### Step 10 - Handle ADRs (L3/L4 only)

If a significant architectural decision was made, append to `ref/DECISIONS.md`. Use template from `references/templates/DECISIONS-template.md`.

### Step 11 - Update domain ref/ files (L3/L4 only)

- Schema changed - update `ref/DATABASE.md`
- Routes/components added - update `ref/ARCHITECTURE.md`
- New rule discovered from a bug - append to relevant `rules/*.md` as T-{N}

### Step 12 - Delete LOCK.md + stage files

Delete `.brain/LOCK.md`. Then run: `git add .brain/`

```
Code-Brain: Session S{NN} closed
Staged: .brain/ (ready to commit with your code changes)
Summary: [one line from S{NN}.summary.md]
Next session: S{NN+1}
```

Do NOT run `git commit`. The user commits manually.

---

## MODE: STATUS

> Read-only health check. No files created or modified. Safe to run anytime.

### Steps

1. Read `.brain/BRIEF.md` only
2. Output a 6-line summary:

```
Code-Brain Status: [Project Name]
Session: S{NN} (next: S{NN+1})
Build: [✅/❌] | TS: [clean/X errors] | Tests: [X/X]
Lock: [active (session in progress) / clear]
Next task: [one line from BRIEF.md]
Last updated: [date from BRIEF.md]
```

3. Stop. Do not read any other files unless the user asks for more detail.

---

## MODE: SAVE

> Mid-session checkpoint. Updates BRIEF.md and NEXT.md without closing the session.

### When to Use

- Long sessions where progress should be preserved mid-task
- Handing off to a second agent mid-session
- Before attempting a risky change
- Any time the user says "save progress" or "checkpoint"

### Steps

1. Update NEXT.md - mark completed tasks done, add new tasks discovered
2. Overwrite BRIEF.md with current state (same format as CLOSE Step 7)
3. Optionally append a checkpoint line to the session's `objective.md`:
   ```
   [CHECKPOINT {HH:MM}] - [one sentence: what was accomplished so far]
   ```
4. Do NOT update HANDOFF.md, STATE.md, BOOT.md, or sessions/index.md - those are close-only
5. Do NOT delete LOCK.md - session is still active

```
Code-Brain: Checkpoint saved
BRIEF.md and NEXT.md updated
Session S{NN} still active - run /code-brain close to end it
```

---

## Hard Rules

1. Never modify files inside a past session folder (`sessions/S{NN}/`). Add corrections in the current session only with a `[CORRECTION - S{NN}]` prefix.
2. Never auto-commit. Stage only (`git add .brain/`).
3. Never start writing code before `objective.md` exists.
4. HANDOFF.md is overwritten every session - it is not a log.
5. BRIEF.md is overwritten every session and every save - it is always the current state.
6. sessions/index.md is append-only - never edit past rows.
7. NEXT.md is the live action queue - update it whenever the queue changes, not just at close.
8. PATTERNS.md is append-only - never delete or overwrite past patterns.
9. LOCK.md is created at start and deleted at close. Never leave it orphaned.

---

## Related Skills

- **code-recon** — Map your codebase BEFORE running code-brain init
  - Use together: Run `map this repo` to understand structure, then `/code-brain init` to set up memory
  - Why pair them: code-recon informs better ARCHITECTURE.md and CONVENTIONS.md

---

## Skill Boundaries

**Does well:**
- Maintaining full context across multi-session projects with multiple agents
- Keeping documentation overhead proportional to change scope (L1-L4)
- Surfacing architectural decisions so agents do not re-propose rejected choices
- Compressing session history into scannable summaries
- Fast cold-start via BRIEF.md - any agent oriented in under 200 tokens

**Does not do:**
- Replace commit messages - delta files supplement, not substitute
- Auto-commit code - user always controls git commits
- Maintain context within a session - that is Claude's context window
- Auto-detect every edge case of every stack - fill in blanks when uncertain
- Work on projects that are not git repositories (needs `git log` access)
- Maintain documentation if `.brain/` folder is not committed regularly
