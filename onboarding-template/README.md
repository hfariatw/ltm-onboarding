# Onboarding template: <TEAM>

A checklist-based onboarding for a new engineer joining `<TEAM>`. Draft extracted from a real onboarding; replace every `<...>` before use.

## Files

| File | Purpose |
|---|---|
| `onboarding-checklist.md` | The plan by time (week 1, 30, 60, 90 days) and by topic |
| `access-checklist.md` | Every system, who grants it, lead time, how to verify it |
| `meetings-checklist.md` | People to meet, what to ask each one |
| `friction-log.md` | Running log of what was missing, wrong or slow. Feeds the next version of this template |

## How to use

**New joiner**
1. Copy this folder to `onboarding-<your-name>/` (outside the template).
2. Day 1: request every access in `access-checklist.md`. Lead times are long, so start them first.
3. Tick items as `- [x]` and add the date in the notes column.
4. Log every snag in `friction-log.md` as it happens, one line each.

**Lead / buddy**
- Review progress at day 7, 30, 60 and 90.
- Fix the owner of each item before the joiner starts (`<owner>` fields).

**Template owner**
- After each onboarding, merge the friction log back into this folder and bump the version below.

## Conventions

- Checkboxes: `- [ ]` open, `- [x]` done. No other markers.
- Language: `<LANGUAGE>`.
- No secrets in these files: never paste tokens, keys or passwords. Name the env var instead.
- Dates are `YYYY-MM-DD`.

## Version

- Version: 0.1 (draft)
- Last updated: `<date>`
- Owner: `<name>`
- Based on: onboarding of `<first joiner>`, `<start date>`
