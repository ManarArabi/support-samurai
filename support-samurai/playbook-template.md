# Support playbook: <owner name>

_Written by Support Samurai at the end of onboarding. Read before every scan. Edit it freely: your edits win._

Last refreshed: <date>

## 1. Profile

- Role supported: <Backend | Frontend | Scrum/Product | QA | other>
- Owner's Slack user id: <id>
- Channels watched: <#channel (id)>
- Reply mode: <draft (default) | direct-reply, scope: ...>
- Production bugs in direct-reply mode: <stay drafts | allowed>
- Data validation: <off | on>, read-only; databases listed in section 7
- Code repositories: <list> (required)
- Ticket tracker: <tool, project key, or none>
- When it's on: <days>, slots <e.g. 10:00-13:00, 14:00-17:00> (<timezone>); check every <5 | 30 | 60> min; follow-ups: <yes/no, how often>; daily refresh: <time>
- Where it runs: <local (computer must stay on and awake during slots) | cloud (runs with the laptop off; data checks via HTTPS or ask the owner)>
- Style: reply language <...>, tone <...>; notes language <...>; draft footer <none | text>

## 2. Never-reply list

Never reply to, mention or react on these people. Their threads always stay drafts for the owner.

| Name | Slack id | Note |
| --- | --- | --- |
|  |  |  |

## 3. Team map (confirmed by the owner on <date>)

| Name | Slack id | Role | Squad / area | Lead? |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

Product owners per area:

| Area / epic | Product owner | Slack id |
| --- | --- | --- |
|  |  |  |

## 4. Routing ("Who handles it")

| Triage | Who to mention |
| --- | --- |
| Own-side bug | <owner's squad lead>; QA asker opens the bug; other-role asker: propose a ticket to the owner |
| Other-side bug | Assignee of that side's subtask, else <that side's lead> |
| Missing requirement / unclear behavior | Product owner of the epic or story |
| Test-data / usage issue | Only the asker, with retest steps |
| API-design / breaking change | <responsible lead> |

## 5. Ticket conventions

- Hierarchy: <epic > story > subtasks>
- Story naming: <e.g. [Web][API] ...>
- Where bugs go: <...>
- Where API contracts live: <...>

## 6. Domain glossary

Real names from the code and the app. Use these, never loose synonyms.

| Term in the app | Name in the code | Note (what it is NOT) |
| --- | --- | --- |
|  |  |  |

## 7. Data sources

One row per database. Never write credentials here, only how to reach them (e.g. an env var name).

| Name | Environment | Engine | Backs (service / domain) | Read-only access | Notes |
| --- | --- | --- | --- | --- | --- |
| <e.g. main-staging> | staging | <Postgres / MongoDB / ...> | <service> | <env var STAGING_DB_URI> |  |
| <e.g. main-prod> | production | <...> | <service> | <env var PROD_DB_URI> | Extra care: minimal queries |

## 8. Pre-draft checklist

Copied from the skill at onboarding. Owner-added items go at the end.

1. Data checked (notes name the database queried), or the draft says plainly that it couldn't be.
2. Full code path traced. Confirmed vs hypothesis marked.
3. Full ids everywhere, never shortened.
4. Things named by their real names (section 6). Each id named with its type.
5. Calling it a bug means quoting the exact ticket text, with the key.
6. Production vs staging stated correctly.
7. No promise that the owner personally will fix it.
8. Other-role asker and work on the owner's side: propose a ticket first. API-design change: tag the responsible lead.
9. Not a never-reply person (section 2).
10. One draft per thread.
11. Footer, if set.
12. Clear, consistent, each item named separately.
13. Direct-reply mode only: every gate passes.

## 9. Lessons learned

One line per correction from the owner: date, what went wrong, the rule now.

- <date>: <what happened> -> <rule>
