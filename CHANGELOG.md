# Changelog

---

## [1.1.0] - 2026-05-21

### Added

- **"When to Use This Skill" section** - use cases and personas for solo developers, team projects, large codebases, async teams, complex features, and architectural decision tracking
- **"How to Use (Invocation Examples)" section** - detailed trigger examples for all 5 modes: init, start, save, close, status with both command and natural language variants
- **"Worked Example: Complete Session Lifecycle"** - realistic walkthrough showing init → start → save → close flow on a Next.js project with example outputs
- **"Pre-flight Checklist"** - setup requirements before initializing Code-Brain
- **"Related Skills" section** - recommendation to pair with code-recon for topology mapping
- **Enhanced author attribution** - prominent link to GitHub profile and personal website
- **Proper MIT licensing** - LICENSE file with copyright notice and attribution requirement
- **NOTICE.md** - attribution requirements for modifications and republishing
- **CONTRIBUTING.md updates** - clear attribution expectations for contributors

---

## [1.0.0] - 2026-05-18

Initial release of Code-Brain - rebuilt and significantly expanded from the earlier �AI Brain / Cortex Protocol� prototype that I created to build live, complex projects.

### Core (from AI Brain Protocol base)
- `/code-brain init` - scaffold `.brain/` folder with stack auto-detection
- `/code-brain start` - begin a session with full context load
- `/code-brain close` - end a session with documentation, compression, and handoff
- L1-L4 session complexity levels that scale documentation overhead to match change size
- JIT domain file loading - load only what the current task needs
- HANDOFF.md written-to-a-stranger principle
- ADR system in ref/DECISIONS.md to anchor rejected architectural decisions
- Compressed session summaries (S{NN}.summary.md) so future agents read summaries, not full session logs
- Append-only sessions/index.md with searchable tags

### New in 1.0.0
- `BRIEF.md` - ultra-compressed entry point (under 200 tokens, always overwritten at close/save). Any agent reads this first and gets oriented in seconds without loading the full context stack.
- `NEXT.md` - dedicated action queue, split from HANDOFF.md. Live, prioritized, updated mid-session. HANDOFF.md is now session narrative only.
- `PATTERNS.md` - cross-session lessons accumulator. Project-specific bugs, stack quirks, and "never do this here" discoveries. Append-only, persists indefinitely.
- `/code-brain status` - read-only health check. Reads only BRIEF.md and outputs a 6-line summary. Safe to run anytime, from any agent, mid-session.
- `/code-brain save` - mid-session checkpoint. Updates BRIEF.md and NEXT.md without closing. Useful before risky changes or mid-task agent handoffs.
- `LOCK.md` - active session lock. Created at start, deleted at close. Warns parallel agents that a session is in progress.
- Agent capability declaration at session start - Claude declares exactly which MCP servers and CLIs are available, and flags any task in NEXT.md that requires an unavailable tool.
- `references/token-guide.md` - explicit token cost estimates per file and minimum viable load paths by task complexity.
- Restructured as a multi-file skill - SKILL.md stays lean, all templates live in `references/templates/` and are loaded only when needed.
