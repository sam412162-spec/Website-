# Horizon — Gym App

**Goal:** One app for gyms to run members: sign-up, membership plans, recurring payments,
and door/access control.

**Phase:** Built — ready for hands-on testing with sample data

**Code:** github.com/sam412162-spec/Horizen-Appp (`horizen-app/` Expo app, `horizen-backend/` Node + Postgres + Paystack)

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
- _none yet_

## Ideas / Later
- Class booking, PT sessions, waitlists
- Usage analytics / churn alerts

## Log
- 2026-11-02 — Project file created.
- 2026-11-26 — Status check: app runs (onboarding → login → home with QR check-in, membership, classes tabs) on sample data; backend 24/24 tests pass; both typecheck clean. Still to build: web admin panel, GymMaster import, password reset, door device hookup, one real Paystack test payment.
- 2026-11-26 — Rebranded app to "More than movement" (terracotta #AA7155, sand #C6AD9D, ink). Cover on start screen, swirl pattern on all screens. On Horizen-Appp branch `claude/amazing-ride-4esmf3`, not merged to main yet.
