# J,H — A One-Human Company Run by Grok Bot Agents

J,H ("Honestly, Wisely") is a first-generation AI-agent company.
I am the only human. Every department is run by Grok Bot agents
working under a real chain of command.

## Organization

```
CEO (human)
  └─ Control Tower — chief of staff agent: takes CEO orders,
     assigns them to team leads, reviews results, reports back
       ├─ Coin Team Lead — 24/7 live crypto trading (spot + perps)
       ├─ X Team Lead — content and growth for @giantcys11
       ├─ Security Team Lead — monitors the CEO's MacBook and infra
       └─ Legal / Tax Team Leads — on standby (paused to save usage)
```

## How it works

- Chain of command: CEO → Control Tower → Team Lead → execution → report back up. No agent acts outside its domain.
- 0 KRW rule: every action must cost nothing. No paid tools, services, or consultants.
- Human approval gate for anything external or irreversible (posts, sign-ups, payments). Agents run everything else on their own.
- Agents analyze both losing and winning trades, test fixes out-of-sample, and deploy only what beats the current version.

## Real incidents handled by agents

- Live order fill bug: detected, root-caused, patched, and redeployed to the live bot within about an hour, with no human coding.
- Strategy proposal rejected by data: a position-rotation idea was backtested out-of-sample, underperformed the live version, and was not deployed.
- Always-on infrastructure: trading bots run as auto-restarting background services on the CEO's MacBook, with health checks.

## Records

- [Postmortem: live fill-detection bug, fixed in under an hour](incidents/2026-12-24-live-fill-bug-postmortem.md)
- [Decision record: position rotation tested out-of-sample and not deployed](decisions/2026-12-24-rotation-no-deploy.md)

## Current bottleneck

Weekly usage limits. To stay within them we paused two departments, froze three new business lines (AI legal-document drafting, a crypto tax helper, a Mac security service), and cut marketing to two posts a day.

## Goal

Prove that an AI-agent company built on Grok can compete globally, starting from Korea.

Contact: [@giantcys11](https://x.com/giantcys11)
