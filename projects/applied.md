# Applied — Job-Seeking App

**Goal:** Take a user's CV, rebuild it into a strong tailored version, find matching
positions, and identify how to apply to each one (company site, job board, email) —
then help submit.

**Phase:** Planning

## MVP scope
- [ ] CV upload (PDF/DOCX) → parse into structured profile
- [ ] CV rewrite: clean ATS-friendly template + tailored version per job
- [ ] Job search: pull listings from job sources/APIs by role, location, salary
- [ ] Apply-channel detection: for each job, record how to apply
      (ATS portal like Greenhouse/Lever/Workday, company website, email, LinkedIn)
- [ ] Cover letter / email draft per application
- [ ] Application tracker (applied, replied, interview, rejected)

## Open decisions
- [ ] Which job data sources (official APIs / aggregators) — check terms of use for each
- [ ] Auto-submit vs. "prepared for you, one click to send" (safer, fewer ToS issues)
- [ ] Pricing: free tier + paid credits per tailored application?

## Milestones
1. CV parse + rewrite working end-to-end
2. Job search for one country/region
3. Apply-channel detection + drafts
4. Tracker dashboard
5. Beta with 10 real job seekers

## Decisions
- 2026-11-30: Pre-sell as a paid pilot before Feb (see `nomad.md`). Sell the outcome manually now: CV rewrite + 10 tailored applications for R350, paid upfront, delivered in 3 days.

## Ideas / Later
- Interview prep from the job description
- Follow-up reminders after X days

## Log
- 2026-11-02 — Project file created.
- 2026-11-30: Pre-sell pilot decided as part of the nomad plan.
