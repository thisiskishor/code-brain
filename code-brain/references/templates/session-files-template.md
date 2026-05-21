# Session Files Templates

All four session files live inside `.brain/sessions/S{NN}/`.

---

## objective.md (all levels - write before touching code)

```markdown
# Session S{NN} - Objective
> Date: {YYYY-MM-DD} | Complexity: L{1-4}

## Goal
[One paragraph: what this session will accomplish and why]

## Scope
1. [Specific task]
2. [Specific task]
3. [...]

## Success Criteria
- [ ] [How to verify this session succeeded]
- [ ] [What to test at close]

## Domain Files Loaded
- [List which rules/ and ref/ files were loaded, or "none (L1)"]

## Checkpoints
[Filled in during /code-brain save - format: [HH:MM] one sentence progress note]
```

---

## delta.md (all levels - write at close)

```markdown
# S{NN} - Changes Delta

## DB Changes
[none | migration name + what it does]

## New API Endpoints
[none | METHOD /path - what it does]

## Dependencies Added
[none | package@version - why added]

## Env Vars Added
[none | VAR_NAME - purpose]

## Config Changes
[none | what changed and why]
```

---

## log.md (L2/L3/L4 only - write at close)

```markdown
# S{NN} - Implementation Log

## Files Created
- `path/to/file` - [what it does]

## Files Modified
- `path/to/file` - [what changed and why]

## Files Deleted
- `path/to/file` - [why removed]
```

---

## snapshot.md (L2/L3/L4 only - write at close)

```markdown
# S{NN} - Project State Snapshot

## What Works Now
[Feature by feature - what is built and verified]

## What Does Not Exist Yet
[Planned features not yet built]

## Active Bugs and Known Issues
[Anything broken or incomplete - be specific, include file/line if known]

## Git State
- Branch: [branch name]
- Last commit: [hash] [message]
- Uncommitted changes: [yes/no - list if yes]
```

---

## S{NN}.summary.md (all levels - write at close, lives in sessions/ not sessions/S{NN}/)

```markdown
# S{NN} Summary - {YYYY-MM-DD}
Built: [one sentence: what was created or changed]
State: [TS: X errors | Build: passing/failing | Tests: X/X]
Next: [one sentence: what the next session should do first]
```
