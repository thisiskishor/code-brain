# Code-Brain - [Project Name]
> Session: S{NN+1} | Health: [✅/⚠️/❌] | Last updated: {YYYY-MM-DD}

## Quick State
- Build: [✅/❌] | TS: [X errors / clean] | Tests: [X/X passing]
- Branch: [name] | Last commit: [hash] [message]
- Lock: [clear / active - check LOCK.md]

## Load Order (Every Session)

1. Read BRIEF.md first - fast orientation, under 200 tokens
2. Read HANDOFF.md + STATE.md + NEXT.md - mandatory, no exceptions
3. Read ctx/CONVENTIONS.md + ctx/TOOLS.md - declare available tools
4. Assess complexity (L1-L4) - load rules/ and ref/ as needed
5. Create sessions/S{NN+1}/objective.md before touching any code
6. Create LOCK.md to mark session active

## JIT Load Triggers

| Touching... | Load |
|---|---|
| DB / schema / ORM | `rules/DB.md` + `ref/DATABASE.md` |
| Auth / sessions / permissions | `rules/AUTH.md` |
| API routes / endpoints | `rules/API.md` + `ref/ARCHITECTURE.md` |
| Payment flows | `rules/PAYMENTS.md` |
| Adding routes or pages | `ref/ARCHITECTURE.md` |
| Architectural decision | `ref/DECISIONS.md` |
| Recurring issue in this area | `PATTERNS.md` |

## Session Number
Last closed: S{NN}. Next session is: S{NN+1}.
Verify by counting rows in sessions/index.md if unsure.

## Files Changed This Session (at close, fill this in)
[List major .brain/ files updated this session]
