# NEXT.md - Action Queue
> Updated: S02 2026-05-18

## Queue

1. [ ] Wire up /api/billing/portal - handler at routes/billing.ts:89, needs Stripe portal session call + redirect URL from env
2. [ ] Add rate limiting to /api/billing/checkout - currently unprotected, use express-rate-limit matching pattern in middleware/auth.ts
3. [ ] Write integration tests for billing routes - 0% coverage, start with checkout and webhook
4. [ ] Remove dead files: services/paddle.ts, services/chargebee.ts - confirmed no imports anywhere

## Blocked
- Email receipts after checkout - blocked by: Resend API key not yet provisioned (waiting on Kishor)

## Parked (not this sprint)
- Team/org multi-tenancy - deferred until core billing is stable
