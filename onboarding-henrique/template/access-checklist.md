# Access checklist: <NAME>

Request everything on day 1. Record the date requested and the date granted, so the lead-time column of the next version is real data.

Columns: **Grants** = who approves. **How** = form, ticket or message. **Lead time** = typical, fill from experience. **Verify** = how you know it works.

| Done | System | Grants | How | Lead time | Verify | Requested | Granted |
|---|---|---|---|---|---|---|---|
| - [ ] | Company account | `<owner>` | `<how>` | `<days>` | Sign in | | |
| - [ ] | Mail, drive, calendar | `<owner>` | `<how>` | `<days>` | Open a shared doc | | |
| - [ ] | Chat | `<owner>` | `<how>` | `<days>` | Post in `<channel>` | | |
| - [ ] | Issue tracker | `<owner>` | `<how>` | `<days>` | Open the board | | |
| - [ ] | Engineering docs portal | `<owner>` | `<how>` | `<days>` | Open `<URL>` | | |
| - [ ] | Team drive, wiki and whiteboard (only if the team uses them) | `<owner>` | `<how>` | `<days>` | | | |
| - [ ] | AI tooling | `<owner>` | `<how>` | `<days>` | `<command>` | | |

## Product and planning repos
| Done | System | Grants | How | Lead time | Verify |
|---|---|---|---|---|---|
| - [ ] | Product workspace repo | `<owner>` | `<how>` | `<days>` | Clone it |
| - [ ] | Brain or knowledge repo | `<owner>` | `<how>` | `<days>` | Clone it |

## Mobile: `<app A>`
| Done | System | Grants | How | Lead time | Verify |
|---|---|---|---|---|---|
| - [ ] | App repository | `<owner>` | `<how>` | `<days>` | Clone and build |
| - [ ] | Library repositories | `<owner>` | `<how>` | `<days>` | Clone |
| - [ ] | iOS beta distribution | `<owner>` | `<how>` | `<days>` | Install a build |
| - [ ] | Android beta distribution | `<owner>` | `<how>` | `<days>` | Install a build |
| - [ ] | CI / build service | `<owner>` | `<how>` | `<days>` | See a build log |
| - [ ] | Play Store console | `<owner>` | `<how>` | `<days>` | Open the app page |
| - [ ] | App Store Connect | `<owner>` | `<how>` | `<days>` | Open the app page |

## Mobile: `<app B>`
Same rows as `<app A>`, plus any extra repositories the team owns.

## Backend and platform
| Done | System | Grants | How | Lead time | Verify |
|---|---|---|---|---|---|
| - [ ] | Cloud console | `<owner>` | `<how>` | `<days>` | List `<project>` |
| - [ ] | Dashboards and alerts | `<owner>` | `<how>` | `<days>` | Open `<dashboard>` |
| - [ ] | Firebase | `<owner>` | `<how>` | `<days>` | Open the project |
| - [ ] | Server-driven UI / CMS, DEV | `<owner>` | `<how>` | `<days>` | Sign in |
| - [ ] | Server-driven UI / CMS, INTG | `<owner>` | `<how>` | `<days>` | Sign in |
| - [ ] | Server-driven UI / CMS, PROD | `<owner>` | `<how>` | `<days>` | Sign in (read-only if possible) |

## Secrets
Name the environment variables each tool needs. Never write their values here.

| Variable | Used by | Obtained from |
|---|---|---|
| `<VAR_NAME>` | `<tool>` | `<owner>` |
