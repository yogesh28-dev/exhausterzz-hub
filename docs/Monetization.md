# 💰 Monetization

## Reality Check First

Before pricing tables: a solo-developer app with **zero users today** should not expect meaningful revenue in year one. This document defines the *pricing model* so it's ready when the product earns the right to charge — not a promise of near-term income. Free tier quality is what earns the trust that eventually converts to premium; treat this as a year-2+ concern.

---

## Free vs Premium — Feature Matrix

This fills the gap in the original `Business.md`, which listed tier names but didn't map every module to a tier.

| Module | Free | Premium |
|---|---|---|
| Dashboard (CPU/RAM/GPU/Disk) | ✅ Full | ✅ Full |
| RAM Cleaner | ✅ Full | ✅ Full |
| Temp Cleaner | ✅ Full | ✅ Full |
| DNS Flush | ✅ Full | ✅ Full |
| Startup Optimizer | ✅ Full | ✅ Full |
| Activity Log / Undo | ✅ Last 10 actions | ✅ Unlimited history |
| Emulator Optimizer | ✅ 1 emulator (BlueStacks) | ✅ All supported emulators |
| AI Assistant | ⚠️ 5 messages/day | ✅ Unlimited |
| Resource Monitor (live graphs) | ❌ | ✅ |
| Cloud Sync | ❌ | ✅ (once built, Phase 6+) |
| Community Profiles | ❌ | ✅ (once built) |
| Priority updates / early access | ❌ | ✅ |

**Principle:** every *safety* feature (undo, activity log) stays available for free, even if capped — never gate the thing that keeps users safe behind a paywall. Only convenience and scale features (unlimited AI, more emulators, cloud) are premium.

---

## Pricing

| Plan | Price | Notes |
|---|---|---|
| Free | ₹0 | Full core functionality, forever — not a crippled trial |
| Premium (Monthly) | ₹199/month | |
| Premium (Lifetime) | ₹1,499 one-time | Priced to reward early adopters before the product has a long track record |

**Payment processing (India):** Razorpay or Cashfree — both support UPI, which is the expected default payment method for the target audience. Full Stripe integration is lower priority since Stripe's India support is limited for individual/non-registered-business developers.

---

## Launch Sequencing

1. **Free-only for the first 3-6 months.** No payment integration in Phase 1-5 at all — get real usage feedback first.
2. **Add payments only once there's a retained user base** worth monetizing (a rough signal: people asking "is there a premium version?" unprompted).
3. Lifetime pricing should be revisited once there's real usage data — ₹1,499 is a starting hypothesis, not a fixed number.

---

## Future Revenue (Unscoped, No Timeline)

Kept from the original vision, explicitly marked as **not planned work** until the core product and Premium tier are validated:

- Sponsorships (hardware/driver brands)
- Affiliate links (peripherals, PC parts)
- Driver/hardware partnerships
- Gaming accessories store
- Cloud storage upsell

---

## What This Document Deliberately Does Not Promise

- No committed revenue targets for Year 1 — premature without users.
- No enterprise/B2B plan — out of scope for a consumer gaming tool at this stage.
