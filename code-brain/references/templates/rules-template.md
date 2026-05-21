# Domain Rules Templates

Each rules file lives in `.brain/rules/`. Load only the file relevant to what you are working on.

---

## rules/DB.md

```markdown
# DB Rules - [Project Name]
> Load only when writing DB code. Each rule is a pattern that caused a real bug.
> Append new rules as T-{N} when a bug teaches you something.

### T-1 - [Rule Name]
[One sentence: what to do or not do]
[Code example if helpful - correct vs wrong]

<!-- Add rules here as bugs teach them. Never delete past rules. -->
```

---

## rules/AUTH.md

```markdown
# Auth Rules - [Project Name]
> Load only when working on auth, sessions, permissions, or middleware.

### T-1 - [Rule Name]
[One sentence: what to do or not do]
[Code example if helpful]
```

---

## rules/API.md

```markdown
# API Rules - [Project Name]
> Load only when adding or modifying API routes or endpoints.

### T-1 - [Rule Name]
[One sentence: what to do or not do]
[Code example if helpful]
```

---

## rules/PAYMENTS.md

```markdown
# Payments Rules - [Project Name]
> Load only when working on payment flows, webhooks, or billing.
> Payment bugs cost real money. Read this file completely before touching any payment code.

### T-1 - [Rule Name]
[One sentence: what to do or not do]
[Code example if helpful]
```
