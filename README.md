# Code-Brain - Persistent Memory for Claude Code

**Original Author:** Kishor Gartaula ([@thisiskishor](https://github.com/thisiskishor))  
**License:** MIT — Use freely, modify, and share with attribution (see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for details)

---

Claude forgets everything when a session ends. Code-Brain fixes that.

It gives Claude a structured brain for your project - session memory, agent handoffs, and context that survives restarts, new sessions, and multiple agents working on the same codebase. Every session starts fully briefed. Every session ends with a clean handoff. Nothing forgotten, duplicated, or contradicted.

---

## What It Does

Code-Brain adds a `.brain/` folder to your project. Claude reads and writes this folder to maintain memory across sessions.

**Five commands:**

| Command | What it does |
|---|---|
| `/code-brain init` | Scaffold the `.brain/` folder for a new or existing project |
| `/code-brain start` | Begin a session - read state, get context, create session folder |
| `/code-brain close` | End a session - write docs, update handoff, stage files |
| `/code-brain status` | Quick read-only health check - no files modified |
| `/code-brain save` | Mid-session checkpoint - update BRIEF and action queue without closing |

**What lives in `.brain/`:**

- `BRIEF.md` - ultra-compressed entry point, under 200 tokens, always current. Any agent reads this first and gets oriented in seconds.
- `NEXT.md` - the live action queue. What to do next, in priority order.
- `HANDOFF.md` - session narrative written to a stranger. What happened, what to watch out for, known gaps.
- `STATE.md` - platform health and feature status.
- `PATTERNS.md` - cross-session lessons accumulator. Bugs this project taught you, append-only.
- `BOOT.md` - full load order and JIT trigger map.
- `ctx/` - conventions and tools (stable, cache-eligible).
- `rules/` - domain-specific rules (DB, auth, API, payments) - loaded only when relevant.
- `ref/` - architecture, database schema, and decision records.
- `sessions/` - per-session logs compressed into scannable summaries.

**Token-efficient by design:**

Code-Brain uses a tiered loading system. Not every file is loaded every session - only what the current task actually needs. A simple bug fix loads ~1500 tokens of context. A major feature loads ~4500. See `code-brain/references/token-guide.md` for exact estimates and load tiers.

---

## Install

### Option A - Download as ZIP (easiest)

1. Click the green **Code** button at the top of this page
2. Click **Download ZIP**
3. Extract the ZIP
4. Copy the `code-brain` folder into your Claude skills directory:

**Mac/Linux:**
```bash
mkdir -p ~/.claude/skills/skills/meta
cp -r code-brain ~/.claude/skills/skills/meta/
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory "$env:USERPROFILE\.claude\skills\skills\meta" -Force
Copy-Item -Recurse code-brain "$env:USERPROFILE\.claude\skills\skills\meta\"
```

### Option B - Clone the repo

```bash
git clone https://github.com/thisiskishor/code-brain.git
cp -r code-brain/code-brain ~/.claude/skills/skills/meta/
```

That is it. No restart needed. Claude loads the skill automatically.

---

## How to Use

### Starting a new project

```
/code-brain init
```

Claude scans your project, detects the stack, and scaffolds the `.brain/` folder with all templates filled in.

### Beginning a work session

```
/code-brain start
```

Claude reads BRIEF.md first (fast orientation), then HANDOFF.md, STATE.md, and NEXT.md. It declares what tools are available, assesses session complexity (L1-L4), and creates the session folder before touching any code.

### Ending a session

```
/code-brain close
```

Claude writes session documentation, updates the action queue, overwrites HANDOFF.md and BRIEF.md with current state, and stages all `.brain/` files for your commit. You commit manually.

### Quick health check

```
/code-brain status
```

Reads only BRIEF.md and outputs a 6-line summary. Safe to run anytime, mid-session, from any agent.

### Mid-session checkpoint

```
/code-brain save
```

Updates BRIEF.md and NEXT.md without closing the session. Useful before a risky change or when handing off to a second agent mid-task.

---

## Session Complexity Levels

Code-Brain scales documentation overhead to match the size of the change:

| Level | When | Documentation |
|---|---|---|
| L1 - Quick fix | Bug, typo, config tweak | objective.md + delta.md |
| L2 - Feature | New component, endpoint, UI flow | All 4 session files |
| L3 - Schema/arch | DB migration, refactor, new service | All 4 + update ref/ files |
| L4 - Major | Auth, payments, full feature | All 4 + ADR entry + all ref/ updates |

---

## What a Real `.brain/` Looks Like

See the [`examples/example-project/.brain/`](examples/example-project/.brain/) folder - a fully populated `.brain/` directory after three sessions on a real SaaS project (Next.js + Supabase + Stripe). Shows exactly what Code-Brain produces.

---

## Files

```
.
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── code-brain/
│   ├── SKILL.md                              - main skill (modes + logic)
│   └── references/
│       ├── token-guide.md                    - token cost estimates and load tiers
│       └── templates/
│           ├── BRIEF-template.md
│           ├── BOOT-template.md
│           ├── HANDOFF-template.md
│           ├── NEXT-template.md
│           ├── STATE-template.md
│           ├── PATTERNS-template.md
│           ├── CONVENTIONS-template.md
│           ├── TOOLS-template.md
│           ├── DECISIONS-template.md
│           ├── session-files-template.md
│           └── rules-template.md
└── examples/
    └── example-project/
        └── .brain/                           - real populated .brain/ after 3 sessions
            ├── BRIEF.md
            ├── NEXT.md
            ├── HANDOFF.md
            ├── PATTERNS.md
            └── sessions/
                └── index.md
```

---

## License & Attribution

This work is licensed under the MIT License with an **attribution requirement**.

If you modify and republish this skill, you must:
- Retain the copyright notice (Kishor Gartaula)
- Include attribution to the original author
- Include the full LICENSE file

See [NOTICE.md](NOTICE.md) for details.

**Original author:** [Kishor Gartaula](https://github.com/thisiskishor) — [kishorgartaula.com.np](https://www.kishorgartaula.com.np)
