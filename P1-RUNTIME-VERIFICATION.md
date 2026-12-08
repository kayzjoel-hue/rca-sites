# P1 — RCA Phase 1 Preview Verification

**Status:** Phase 1 preview verification pending  
**Canonical repository:** `kayzjoel-hue/rca-sites`  
**Authorized work item:** [KX-LP-093](https://app.notion.com/p/414e52a1d2ea81f189b8c88139958f75)  
**Preview branch:** `kaizrug/rca-phase1-preview-2026-11-10`  
**Release boundary:** preview review only; no merge or production deployment.

## Current product boundary

Phase 1 provides an honest contact route. It does not expose an AI Concierge backend, online booking, online payment, automated trade intake, or verified supplier/catalogue transaction flow. The website must make these limits visible and must not present disabled or unconfigured integrations as working.

The prior `/api/health` check described an AI-key configuration contract. That contract is not a Phase 1 acceptance route while the AI feature/backend is removed. Do not add credentials or restore an AI route to satisfy the old check. Any future AI service requires a separate scoped design, privacy/security review, and authorization.

## Phase 1 preview acceptance

1. Confirm the Cloudflare preview belongs to the exact PR head SHA and record its URL and timestamp.
2. Confirm the root, `/booking/`, and `/trade/` routes load the expected RCA content. A protected-access sign-in page or generic HTTP 200 is not a route pass.
3. Check responsive layout at 320, 375, 390, 430, 768, 1024, and desktop widths; record viewport and observed result.
4. Check keyboard access, focus visibility, menu expanded state, Escape close, and close-on-navigation.
5. Check reduced-motion behavior, image loading, contrast, horizontal overflow, and browser console/network errors.
6. Confirm AI is not represented as functional, and booking/payment/trade placeholders are not actionable.
7. Inspect form labels, status/error presentation, and contact links without submitting externally. Delivery verification requires a separately authorized test.
8. Verify service/journey claims against the current RCA Services Catalog; flag unsupported claims rather than silently promoting them.
9. Record each check, failure, and evidence link in KX-LP-093. A failed or inaccessible check remains open.
10. If Cloudflare Access blocks the reviewer, record access as blocked. Do not treat the Access sign-in response as site verification or bypass the control.

## Evidence boundary

A branch commit proves source history. A successful Cloudflare preview deployment proves a preview artifact was built. Neither proves that a reviewer can access the preview, that the user journey works, that forms deliver, or that customers use or pay for the service.

## Completion and production gates

Phase 1 preview verification is complete only after the preview is accessible to an authorized reviewer, the checks above are exercised, and observed outcomes are recorded in KX-LP-093. Keep the PR draft and do not merge or deploy production under this work item.

Production requires a separate scoped human decision and release record covering the production project/domain/build settings, approved commit, integrations and data handling, legal/pricing claims, rollback, and post-deploy verification. Publication, actual use, payments, and customer outcomes are separate evidence events.
