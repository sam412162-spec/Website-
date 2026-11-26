# Applied — Job-Seeking App

**Goal:** Take a user's CV, rebuild it into a strong tailored version, find matching
positions, and identify how to apply to each one (company site, job board, email) —
then help submit.

**Phase:** Early prototype — job-browsing UI built; CV rewrite / apply flow not started

**Code:** github.com/sam412162-spec/Applied- (Expo + Supabase). Newest work is on branch `claude/testable-app-version-gf4acl`, not yet merged to `main`.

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
- _none yet_

## Ideas / Later
- Interview prep from the job description
- Follow-up reminders after X days

## Log
- 2026-11-02 — Project file created.
- 2026-11-26 — Status check: app builds, typechecks, shows sign-in screen. Sign-in needs live Supabase (couldn't reach it from the cloud sandbox). Home/Search/Saved use mock job data; only Profile talks to the database. No CV upload/rewrite or apply flow yet.
