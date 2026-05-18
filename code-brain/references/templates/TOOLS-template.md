# Tools - [Project Name]
> Read at session start. Declare what is actually available before relying on any tool.

## MCP Servers
| Tool | Status | Notes |
|---|---|---|
| Supabase MCP | connected / missing | project ID: [id] |
| Vercel MCP | connected / missing | team: [name] |
| [Other] | connected / missing | [notes] |

## CLI Tools
| Tool | Command | Notes |
|---|---|---|
| TypeScript | `npx tsc --noEmit` | Run after every major change |
| [Linter] | `[command]` | [notes] |
| [Test runner] | `[command]` | [notes] |

## External Services
| Service | Status | Notes |
|---|---|---|
| [Service] | connected / missing | [notes] |

## Git Identity
> Verify before every push on multi-project machines.
- Remote: [git remote -v output]
- Email: [git config user.email]
- Rule: never use `git config --global` - it corrupts identity for other projects

## Agent Capability Declaration
> Filled in at session start by the agent.
- Session S{NN}: Available: [list] | Missing: [list]
