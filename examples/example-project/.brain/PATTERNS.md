# PATTERNS.md - Cross-Session Lessons
> Append-only. Never delete or overwrite past entries.

---

## P-001 - Supabase Client Import
Date: 2026-05-16 | Session: S01 | Area: db

**What happened:** Imported Supabase client directly in a route handler instead of going through /lib/db/. Caused duplicate client instances and auth session inconsistencies in middleware.
**Root cause:** The createClientComponentClient and createServerActionClient functions behave differently - mixing them breaks cookie-based auth.
**Rule:** All DB calls go through /lib/db/client.ts. Never import from @supabase/supabase-js directly in routes or components.
```ts
// Correct
import { db } from '@/lib/db/client'

// Wrong - do not do this
import { createClient } from '@supabase/supabase-js'
```

---

## P-002 - Stripe Webhook Signature Verification Order
Date: 2026-05-18 | Session: S02 | Area: payments

**What happened:** Parsed req.body as JSON before passing to stripe.webhooks.constructEvent. Signature verification always failed because the raw body was needed, not the parsed object.
**Root cause:** Stripe signs the raw request body. Any transformation before verification breaks the signature.
**Rule:** The Stripe webhook route must use express.raw() middleware, not express.json(). The raw body must be passed directly to constructEvent.
```ts
// Correct - in middleware setup
app.post('/api/billing/webhook', express.raw({type: 'application/json'}), handleWebhook)

// Wrong
app.post('/api/billing/webhook', express.json(), handleWebhook)
```
