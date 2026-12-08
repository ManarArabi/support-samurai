<p align="center">
  <img src="assets/logo.svg" alt="Support Samurai: a katana over a red sun" width="720">
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-c8102e">
  <img alt="Claude skill" src="https://img.shields.io/badge/Claude-skill-d4a017">
  <img alt="Mode: drafts only" src="https://img.shields.io/badge/mode-drafts%20only-2b2f3a">
  <img alt="Direct reply: experimental" src="https://img.shields.io/badge/direct%20reply-experimental-7d8792">
</p>

# ⚔️ Support Samurai

*A Slack dev-support skill for Claude. It guards your team's support channel, studies every question against the code, and only draws its sword (sends) when you say so.*

A Claude skill that acts as a dev-support teammate on a Slack channel. It watches the channel, triages questions for your role (Backend, Frontend, Scrum/Product, QA, or another), checks the answer against the code, the tickets and, if you allow it, read-only data, and prepares a reply.

> **Current release: drafts only.** The skill saves each reply as a Slack draft in the thread. You read it, edit it if needed, and send it yourself. It does not send anything on your behalf unless you explicitly turn on the experimental direct-reply mode described below.

> 📜 **Your playbook.** Setup ends by writing a playbook: one document with your profile, team map, routing, databases, checklist and "Lessons learned". It's yours to read and edit, and your edits win. Every scan reads it first, every correction you make becomes a new lesson in it, and a daily refresh keeps it current. Start from [`playbook-template.md`](support-samurai/playbook-template.md) if you want to fill it in yourself.

## What it does

- **Onboarding (first run).** Asks, one step at a time: your role, the channel(s) to watch, whether and how to validate answers against read-only data, access to your code repositories (required) and ticket tracker, then builds a map of people, squads and code domains and asks you to confirm it. Then when it's on (days and time slots, several per day if you like, checking every 5, 30 or 60 minutes), where it runs (local or cloud), reply style, people it must never reply to, and the reply mode.
- **Playbook.** At the end of onboarding it writes a playbook you can read and edit: your profile, never-reply list, team map, routing, ticket conventions, domain glossary, checklist, and a "Lessons learned" section that grows with each correction. Every scan reads it first, and a daily refresh keeps it current. See [`support-samurai/playbook-template.md`](support-samurai/playbook-template.md).
- **Each scan.** Picks up new questions (👀), triages them (own-side bug, other-side bug, missing requirement, test-data/usage issue, decision needed), routes it to the right person (subtask assignee, lead or product owner, mentioned by Slack id), traces the full code path, checks the data, and marks what is confirmed vs a hypothesis.
- **Stale data check.** For precomputed data (feeds, caches, aggregates, search indexes), it compares when the data was built with when its inputs changed, and tells "out of date" apart from "wrong".
- **Status reactions.** 👀 while it works, ⏳ while a thread waits on someone (product, the asker, a fix), ✅ once answered.
- **Time slots.** No scans outside your days and slots; the first scan of a slot picks up everything that came in meanwhile, oldest first.
- **Pre-draft checklist.** Every reply passes a checklist before it is saved: data checked, full ids, real domain names, ticket quote before calling anything a bug, production vs staging stated correctly, no personal promises, and more.
- **Notifications.** Tells you immediately about production bugs and about anything waiting on your permission. Reminds you about pending drafts at most hourly.
- **Learning.** Turns your corrections into rules it follows next time.

## Commands

| Say | What happens |
| --- | --- |
| `pause support` / `resume support` | Stop and restart scans and reminders. Resuming picks up everything that came in meanwhile. |
| `what's pending?` | Lists unsent drafts, threads waiting on someone (and on whom), and open bugs with ticket keys. |
| `reply directly` / `go back to drafts` | Switches reply mode. |

## Worked example

See [examples/library-app.md](examples/library-app.md) for a fictional thread, its draft and its notes.

## Reply modes

| Mode | Default | What happens |
| --- | --- | --- |
| Draft | **Yes** | Each reply is saved as a Slack draft with a notes block for you. You approve and send every one. |
| Direct reply | No (opt-in, **experimental**) | Replies that pass every check are posted directly as you. Everything else still becomes a draft. |

Direct-reply mode is only turned on when you ask for it, during onboarding or later ("reply directly"). Even then the skill falls back to a draft when:

- the answer is not fully confirmed (any hypothesis),
- the asker or anyone tagged is on your never-reply list,
- it's a production bug (unless you allowed direct replies for those),
- the reply would open or promise a ticket, take an API-design position, or commit anyone to a date,
- the thread is outside the scope you set, or you or a teammate already replied.

You get a short log of every reply it posts. Say "go back to drafts" at any time to switch back.

## Requirements

- Claude with skills support (Claude.ai, Claude Code, or the Claude desktop app).
- A Slack connector that can read the channel and save drafts (and post messages, for direct-reply mode).
- **Required:** read access to your code repositories (GitHub or similar). Onboarding doesn't finish without it.
- Recommended: a ticket tracker connector (Jira, Linear, ...) and **read-only** access to your databases. Several are supported (e.g. staging and production, or one per service), each with its own read-only access method.
- A scheduler (scheduled tasks or triggers) for the periodic scan.

## Install

**Claude.ai / desktop app:** zip the `support-samurai` folder and upload it under Settings > Capabilities > Skills.

```bash
git clone https://github.com/ManarArabi/support-samurai.git
cd support-samurai
zip -r support-samurai.zip support-samurai
```

**Claude Code (personal):**

```bash
mkdir -p ~/.claude/skills
cp -r support-samurai ~/.claude/skills/
```

**Claude Code (one project):** copy the folder into `.claude/skills/` in that repository.

### Setup choices

During setup the skill asks, among other things:

- **When it's on:** which days and which time slots in your timezone. A day can have several slots, e.g. 10:00-13:00 and 14:00-17:00. It scans only inside them.
- **Where it runs:**
  - **Local:** on your computer. Keep it on and awake during your slots. Best when data checks need your machine (VPN, direct database connection, local env vars).
  - **Cloud:** as scheduled cloud tasks, whether your laptop is on or off. Cloud usually can't reach databases behind a VPN, so data checks need an HTTPS route, or it asks you instead.

  It explains the tradeoff and recommends one based on how it reaches your data.

Then start a session and say "set up Support Samurai" (or "set up Slack dev support"). The skill runs onboarding on first use and saves your answers as a support profile in memory.

## Safety

- Data access must be read-only. The skill never writes, updates or deletes data.
- It never stores or repeats credentials. If you paste one in chat, rotate it.
- Outside direct-reply mode, nothing is sent without your approval.

## License

MIT. See [LICENSE](LICENSE).
