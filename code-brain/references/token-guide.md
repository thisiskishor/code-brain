# Token Budget Guide

Use this to decide what to load and what to skip based on how much context you have available.

---

## Estimated Token Costs Per File

| File | Estimated Tokens | Load Priority |
|---|---|---|
| BRIEF.md | ~150 | Always first |
| BOOT.md | ~300 | Always at start |
| HANDOFF.md | ~400 | Always at start |
| NEXT.md | ~150 | Always at start |
| STATE.md | ~300 | Always at start |
| ctx/CONVENTIONS.md | ~500 | Always at start |
| ctx/TOOLS.md | ~200 | Always at start |
| PATTERNS.md | ~200-800 (grows over time) | JIT - when area has known patterns |
| rules/DB.md | ~200-600 (grows over time) | JIT - DB work only |
| rules/AUTH.md | ~200-400 | JIT - auth work only |
| rules/API.md | ~200-400 | JIT - API work only |
| rules/PAYMENTS.md | ~200-500 | JIT - payment work only |
| ref/ARCHITECTURE.md | ~400-800 | JIT - structural changes only |
| ref/DATABASE.md | ~400-1000 | JIT - schema work only |
| ref/DECISIONS.md | ~300-1000 (grows over time) | JIT - architectural decisions only |
| sessions/S{NN}.summary.md | ~80 each | On-demand - past session lookup |
| sessions/S{NN}/ folder | ~600-1500 | Avoid - use summary instead |

---

## Minimum Viable Load by Task Type

### L1 - Quick fix (bug, typo, config)
Minimum load: ~1500 tokens
```
BRIEF.md + BOOT.md + HANDOFF.md + NEXT.md + CONVENTIONS.md + TOOLS.md
```
Skip: STATE.md, all rules/, all ref/, PATTERNS.md

### L2 - Feature (new component, endpoint, UI)
Standard load: ~2500 tokens
```
All L1 files + STATE.md + relevant rules/ file + relevant ref/ file
```

### L3 - Schema or architecture change
Extended load: ~3500 tokens
```
All L2 files + ref/DATABASE.md or ref/ARCHITECTURE.md + PATTERNS.md
```

### L4 - Major feature (auth, payments, full refactor)
Full load: ~4500+ tokens
```
All L3 files + ref/DECISIONS.md + all relevant rules/ files
```

---

## When Context Window is Getting Tight

If you are in a long session and context is filling up:

1. Stop loading new files - work from what is already loaded
2. Run /code-brain save to preserve current state in BRIEF.md and NEXT.md
3. If you need a fresh start: close the session and start a new one
4. Never summarize loaded files inside the context window to "save space" - that introduces errors

## What to Never Skip

Regardless of task size or token pressure, always read:
- BRIEF.md - fast orientation, no exceptions
- NEXT.md - action queue, no exceptions
- HANDOFF.md - gap awareness, no exceptions

Skipping these is how agents duplicate work, miss blockers, or contradict past decisions.

---

## BRIEF.md Token Budget Rule

BRIEF.md must stay under 200 tokens. If it grows beyond that:
- Remove the stack line (recoverable from BOOT.md)
- Shorten the Next line to just the task name
- If still over 200 tokens, something is wrong with what was written there

BRIEF.md is a headline, not a summary. If it feels long, it is wrong.
