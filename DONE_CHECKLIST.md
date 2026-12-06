# DONE checklist: Nail'd (piggy-nails-gallery)

This is the single list that decides when this project is finished. Source of truth for status; other guides are reference only. Derived from `todo.md` and `PRODUCT_STATUS.md` (state as of those files; not re-verified by running the app).

## Decision
This repo is the chosen nail-store stack. `nail-studio` and `Naildnails` are superseded; do not extend them.

## Done means
A real customer can find the store, pay by card, and receive a fulfilled order, with no manual steps from the owner except exceptions.

## Checklist (check only after actually verifying)

### Payments
- [ ] Stripe subscription products created (Starter / Trendsetter / VIP; see todo Phase 18)
- [ ] Live keys set in the host's secret store (never in git)
- [ ] Webhook endpoint registered for live mode; signature verification confirmed
- [ ] One end-to-end live-mode test purchase and refund completed

### Fulfillment (single supplier: CJ Dropshipping)
- [ ] Order-to-supplier fulfillment workflow implemented (todo Phase 18)
- [ ] Order management view shows status through delivery
- [ ] Failed supplier calls retry and surface in the admin view (no silent loss)
- [ ] One real test order delivered to a real address

### Email
- [ ] SendGrid key set; sender/domain verified
- [ ] Order confirmation and subscription emails received in a real inbox (not spam)

### Release
- [ ] Production deploy on the real domain, HTTPS
- [ ] `bash scripts/local-ci.sh` passes (hosted Actions are billing-locked; see PRODUCT_STATUS.md)
- [ ] Open PR #6 merged or closed
- [ ] Terms, Privacy, Returns pages published and linked at checkout
- [ ] Android APK: optional for launch; do after web is live

### Hygiene
- [ ] Secret scan clean (see Privacy note)
- [ ] README links to this checklist; extra setup guides moved under `docs/`

## Privacy note (action needed)
This repo is public. `STRIPE_LIVE_ACTIVATION.md` and `SENDGRID_IMPLEMENTATION.md` contain the owner's full name and a personal email address. The Stripe and SendGrid guides contain placeholder keys only (no real keys were found in the files reviewed). Recommended: make the repo private, or remove those details and rewrite history if you want them gone from the public record.

## Human-only steps
Stripe identity/bank verification, supplier account and sample orders, final product and price approval, domain/DNS, legal wording review.

## Kill / pause rule
If there is no paying customer within 30 days of going live, pause paid acquisition and revisit pricing, product mix or supplier before building anything new.
