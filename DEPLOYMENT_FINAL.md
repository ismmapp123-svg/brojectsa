# Smart Finds — Final Production Deployment

This release is Supabase/PostgreSQL based. Legacy Skybase/libSQL runtime code and active migrations have been removed.

## Required
- `SUPABASE_DB_URL`
- `BETTER_AUTH_SECRET` (strong random value; never use a fallback in production)
- `BETTER_AUTH_URL`
- `ALLOWED_ORIGINS`
- `PUBLIC_BACKEND_URL`

## Optional
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- Google OAuth variables
- Stripe variables if payments are enabled

## Database
Apply `supabase/migrations/202608180001_initial_schema.sql` to the production database.

## Verification
Run in a network-enabled CI/staging environment:
`pnpm install`
`pnpm lint`
`pnpm test`
`pnpm build`

Then verify `/api/health`, login, admin CRUD, store/product publishing, affiliate redirects, coupon expiration, daily deals and mobile UI.

Do not claim production readiness until the above checks pass against staging.
