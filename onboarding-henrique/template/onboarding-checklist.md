# Onboarding checklist: <NAME>

Start date: `<date>` · Lead: `<name>` · Buddy: `<name>`

Each item: **what**, **done when**, and **ask** (who unblocks it). Order matters: accounts, repos, local setup, CI and stores, backend.

## Week 1

### Accounts and context
- [ ] Request all accesses in `access-checklist.md` (day 1). Done when: every request has a ticket or message and a date. Ask: `<access owner>`
- [ ] Team overview: products, structure, key contacts. Done when: you can draw the team and the products on one page. Ask: `<lead>`
- [ ] Domain glossary and acronyms. Done when: you have a personal glossary of at least `<N>` terms. Ask: `<buddy>`
- [ ] Fill in the team sheet (info, performance partner, additional partners). Done when: your row is complete. Link: `<team sheet URL>`

### Local setup
- [ ] Prerequisites and environment (`<tool versions>`). Done when: `<command>` succeeds
- [ ] Environment variables and secrets, obtained from `<owner>`, never from files in git. Done when: the app starts with no missing-variable errors
- [ ] Run the app on iOS. Done when: a debug build runs on a simulator and device, and you can sign in to `<env>`
- [ ] Run the app on Android. Done when: same as above
- [ ] Meet the team: start `meetings-checklist.md`. Done when: leadership and your direct squad are met

### Week 1 outcome
- [ ] Check-in with the lead (day 5): blockers, access status, questions

## First 30 days

### Tools and access
- [ ] Source control, pipelines and build system. Done when: you have triggered a pipeline on a branch
- [ ] API client (`<tool>`). Done when: you made a call against `<env>`
- [ ] AI tooling and MCP (`<tool>`). Done when: it works in your editor
- [ ] Cloud console and dashboards (`<tools>`). Done when: you found the dashboard for `<service>`
- [ ] Beta distribution (iOS and Android). Done when: you installed a beta build

### Architecture and strategy
- [ ] Product strategy (`<doc>`). Done when: you can explain it in two minutes
- [ ] Module and repository structure (`<doc>`)
- [ ] Backend and BFF mapping (`<doc>`)
- [ ] CMS or server-driven UI architecture (`<doc>`)
- [ ] Notifications (`<doc>`)
- [ ] Feature flags (`<doc>`). Done when: you can toggle a flag in `<env>`
- [ ] Read the last `<N>` sprint or code reviews and the active initiative status files

### Development workflow
- [ ] Branching and commit conventions (`<doc>`)
- [ ] Open a merge request and get pipelines green. Done when: an MR is merged
- [ ] Code review process: review at least one MR as a reviewer
- [ ] Build monitoring and release process (`<doc>`)

### Quality and observability
- [ ] Testing: unit, mutation, E2E (`<doc>`). Done when: you ran each suite locally
- [ ] Monitoring and alerts (`<tools>`). Done when: you know where an alert for `<service>` would show up

### Ceremonies
- [ ] Facilitate a daily
- [ ] Facilitate a retro

### Milestones
- [ ] **First contribution**: card, MR or spike `<ID>`, merged or delivered
- [ ] Day-30 check-in with the lead and feedback on this template

## First 60 days
- [ ] Shadow a release for `<app A>`
- [ ] Shadow a release for `<app B>`
- [ ] Release champion for `<app A>` at least once
- [ ] Release champion for `<app B>` at least once
- [ ] Day-60 check-in

## First 90 days
- [ ] Own a small initiative or card end to end: `<ID>`
- [ ] Onboard the next joiner as buddy, or review this template with the owner
- [ ] Day-90 retrospective: what to change in this template (feed `friction-log.md` back)
