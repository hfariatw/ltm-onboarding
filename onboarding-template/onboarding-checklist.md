# Onboarding checklist: <NAME>

Start date: `<date>` · Lead: `<name>` · Buddy: `<name>`

Each item: **what**, **done when**, and **ask** (who unblocks it).

## Week 1

### Accesses
- [ ] Request AI access first (Codeen), the most important access of all: it speeds up everything that follows. See the [Codeen quickstart](https://catalog.cosmos.appslatam.com/pages/genai/codeen/quickstart). Done when: Codeen is installed and answers a prompt in your editor. Ask: `<access owner>`
- [ ] Check your GitLab access, vital for every repository. Done when: you can sign in and see the team's groups and repositories. Ask: `<access owner>`
- [ ] Check your access to the spinal cord (`emp-discovery-workspace`) and brain (`emp-brain`) repositories, both vital. Done when: you can open both repositories on GitLab. Ask: `<access owner>`
- [ ] Request the remaining accesses in `access-checklist.md`. Done when: all accesses are granted. Ask: `<access owner>`

### Accounts and context
- [ ] Clone the team's spinal cord (`emp-discovery-workspace`) and brain (`emp-brain`) side by side in the same parent folder. Done when: both repos are on your machine and up to date. Ask: `<lead>`
- [ ] Get your onboarding context from the spinal cord and the brain: start at `index.md` and `_system/team.md` in the cord, then the `STATUS.md` of the active initiatives, `context/`, and the brain's glossary and recent meetings. Build your own glossary of domain terms and acronyms as you read. Done when: you can draw the team, the products and the active initiatives on one page. Ask: `<lead>`
- [ ] Fill in the [team sheet](https://docs.google.com/spreadsheets/d/1u6OMDUcM-1P7P1Jiu1NM9LMJN1XWkQOKwKYNtDNqYPA/edit?gid=0#gid=0) (info, performance partner, additional partners). Done when: your row is complete.

### Meet the team
- [ ] Complete `meetings-checklist.md`. Done when: leadership and your direct squad are met

### Local setup
Common prerequisites first, then one setup per repository. Never commit secrets: environment variables come from `<owner>`.

- [ ] Prerequisites and environment (`<tool versions>`). Done when: `<command>` succeeds

**eBiz** (app `latamxp-mobile`, core library `latam-mobile-core`)
- [ ] Clone the repositories and install dependencies. Done when: `<command>` succeeds
- [ ] Environment variables and access (`<owner>`). Done when: the app starts with no missing-variable errors
- [ ] Run on iOS. Done when: a debug build runs on a simulator and a device, and you can sign in to `<env>`
- [ ] Run on Android. Done when: same as iOS

**eLoy** (app `effp-mobile-app`)
- [ ] Clone the repository and install dependencies. Done when: `<command>` succeeds
- [ ] Environment variables and access (`<owner>`). Done when: the app starts with no missing-variable errors
- [ ] Run on iOS. Done when: a debug build runs on a simulator and a device, and you can sign in to `<env>`
- [ ] Run on Android. Done when: same as iOS

**emp-core** (`effp-mobile-core`, package `@latam-pass-mobile/core`)
- [ ] Clone the repository and install dependencies. Done when: `<command>` succeeds
- [ ] Build and test the library. Done when: `<command>` passes
- [ ] Link the local core into an app (eLoy and eBiz). Done when: a change in the core shows up in the running app

### Week 1 outcome
- [ ] Check-in with the lead (day 5): blockers, access status, questions

## First 30 days

### Tools and access
- [ ] GitLab, pipelines and Bitrise. Done when: you have triggered a pipeline on a branch and seen a Bitrise build
- [ ] Bruno (API client). Done when: you made a call against `<env>`
- [ ] Codeen and MCPs: run `setup-cord` in the spinal cord to turn on its MCP. Done when: it works in your editor
- [ ] GCP and Grafana. Done when: you found the dashboard for `<service>`
- [ ] Beta distribution: TestFlight (iOS) and Firebase (Android). Done when: you installed a beta build

### Architecture and strategy
- [ ] One App strategy: `context/strategy` in the spinal cord. Done when: you can explain it in two minutes
- [ ] EMP discovery and module structure: `context/systems` and `context/Core-technical-decisions/README` in the spinal cord
- [ ] Backend and BFF mapping: `context/spikes/emp-14-backend-service-mapping` in the spinal cord
- [ ] CMS and JetView architecture: `context/jetview-introduction` in the spinal cord
- [ ] Notifications: `context/spikes/emp-111-AppsFlyer-Salesforce-Push` in the spinal cord
- [ ] Feature flags (`<doc>`). Done when: you can toggle a flag in `<env>`
- [ ] Read the last two show-me-the-code sessions in `reviews/` and the `STATUS.md` of the active initiatives

### Development workflow
- [ ] Gitflow, branch and commit conventions (engineering docs portal)
- [ ] Open a merge request and get pipelines green. Done when: an MR is merged
- [ ] Code review process: review at least one MR as a reviewer
- [ ] Bitrise build monitoring and release process: `initiatives/apps-releases/STATUS.md` in the spinal cord

### Quality and observability
- [ ] Testing: unit, mutation, E2E (`<doc>`). Done when: you ran each suite locally
- [ ] Monitoring and alerts (Grafana and Embrace). Done when: you know where an alert for `<service>` would show up

### Ceremonies
- [ ] Facilitate a daily
- [ ] Facilitate a retro

### Milestones
- [ ] **First contribution**: card, MR or spike `<ID>`, merged or delivered
- [ ] Day-30 check-in with the lead and feedback on this template

## First 60 days
- [ ] Shadow an eBiz release
- [ ] Shadow an eLoy release
- [ ] Shadow an emp-core release
- [ ] Release champion for eBiz at least once
- [ ] Release champion for eLoy at least once
- [ ] Release champion for emp-core at least once
- [ ] Day-60 check-in

## First 90 days
- [ ] Own a small initiative or card end to end: `<ID>`
- [ ] Onboard the next joiner as buddy, or review this template with the owner
- [ ] Day-90 retrospective: what to change in this template (feed `friction-log.md` back)
