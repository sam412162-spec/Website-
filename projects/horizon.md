# Horizon — Gym App

**Goal:** One app for gyms to run members: sign-up, membership plans, recurring payments,
and door/access control.

**Phase:** Planning

## MVP scope
- [ ] Member sign-up + profile (photo for front-desk check)
- [ ] Membership plans (monthly, annual, class packs, day pass)
- [ ] Recurring payments + failed-payment handling (auto-suspend access)
- [ ] Access control: member check-in (QR code in app / NFC / keypad PIN)
- [ ] Staff dashboard: active members, check-ins today, overdue payments
- [ ] Member app: digital card, billing history, freeze/cancel

## Open decisions
- [ ] Payments provider (Stripe Billing is the usual default; check local options)
- [ ] Access hardware — integrate with existing door controllers or sell our own QR reader?
- [ ] Platform: web app + PWA first, or native mobile?
- [ ] Single gym first, or multi-gym (SaaS) from day one?

## Milestones
1. Data model + auth
2. Plans & payments (test mode)
3. Check-in flow (QR) with access rules tied to payment status
4. Staff dashboard
5. Pilot with one real gym

## Decisions
- 2026-11-30: Pre-sell as a paid pilot before Feb (see `nomad.md`). One gym: R2,000 setup (50% upfront), then R500/month. 4–6 weeks. QR front-desk check-in only, no door hardware in the pilot.

## Ideas / Later
- Class booking, PT sessions, waitlists
- Usage analytics / churn alerts

## Log
- 2026-11-02 — Project file created.
- 2026-11-30: Pre-sell pilot decided as part of the nomad plan.
