# Stripe Overlay v2

Use `apps/server/services/stripe-payments.ts` for every Stripe resource
creation. The wrapper always overwrites `skywork_project_scope_id` and
`skywork_environment` metadata with the FC-injected values; callers cannot
supply or remove the project scope.

For Checkout, the wrapper also always scopes the generated PaymentIntent for
`mode=payment` and the generated Subscription for `mode=subscription`.

For a fixed-price payment button, use the installed standard entrypoint:
`POST /api/payments/checkout`. Browser code should call
`submitStripeCheckoutForm()` from
`apps/client/src/lib/payments.ts`, or submit a normal form to
`stripeCheckoutFormAction()`. Keep amount, currency, and product name as
server-side constants in `apps/server/routes/payments.route.ts`; never accept
price from the browser.

Checkout return URLs must be generated server-side with
`resolveTrustedCheckoutContext(request)`: use the request `Origin` or `Referer`
origin, fall back to `SKYWORK_CHECKOUT_BASE_URL`, and fail closed if neither
exists. Do not accept `success_url`, `cancel_url`, or return-origin fields from
browser input.

Default return routes are `/payment/success?session_id={CHECKOUT_SESSION_ID}`
and `/payment/cancel`; keep both public and outside auth guards.

JSON Checkout failures return safe machine-readable diagnostics in `error.code`
and optional `error.stripe.*`; browser/form error pages stay generic.

Do not instantiate Stripe or call `*.create` outside the wrapper. Do not place
keys in source, logs, request parameters, or artifacts. Gateway supplies all
runtime variables after the user completes Stripe setup in the product UI.

The public webhook path is `/api/public/payments/webhook?env=sandbox|live`.
Extend its verified event branch with site-specific order or subscription state
updates. Dashboard data contains only resources made through this v2 overlay;
Stripe Search indexing can delay visibility after a payment.
