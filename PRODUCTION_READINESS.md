# Smart Finds — Production Readiness

## Architecture
- Frontend: apps/client
- API: apps/server (Hono)
- Database: Supabase PostgreSQL via postgres.js + Drizzle ORM
- Authentication: Better Auth + Drizzle PostgreSQL adapter

## Required production variables
Use `.env.production.example` as the source of truth. Never commit real secrets.

## Database deployment
Apply `supabase/migrations/202608180001_initial_schema.sql` to the production Supabase project. For ongoing production changes, use versioned migrations and CI/CD rather than editing production tables manually.

## Security baseline
RLS is enabled on application tables and no anonymous policies are granted by default. The API server performs authorization. Enable SSL enforcement and review Security Advisor/Performance Advisor in Supabase before launch.

## Verification
Run in a network-enabled environment:
- `pnpm install --frozen-lockfile`
- `pnpm lint`
- `pnpm test`
- `pnpm build`
- `pnpm --filter server build`

Then deploy to staging and verify `/api/health`, authentication, admin CRUD, affiliate redirects, daily deals, coupon expiry, and mobile UI before production.
