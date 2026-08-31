# Hi, I'm Adhiraj

I spent the last few years running CRM at CARS24 (all of it, not just one
business line) -- CleverTap, WhatsApp/Gupshup, lifecycle journeys, retention.
Along the way I stopped waiting for engineering bandwidth and started
building my own tools with Claude Code: dashboard automations, audit
scripts, a decisioning agent, and (once I went independent) a set of job-search
automation tools for my own search.

I'm not a trained software engineer. I'm an operator who learned to build
with AI well enough to ship things that run in production and save real
hours every week. These repos are that work, sanitized for public sharing.

## What I've been building

**[clevertap-crm-toolkit](https://github.com/adiadhiraj07-ops/clevertap-crm-toolkit)**
CRM automation for CleverTap + Gupshup WhatsApp -- campaign personalization
audits, a WhatsApp template pipeline (Gupshup create -> Meta approval ->
CleverTap upload), a CleverTap Journey CLI, Playwright-driven dashboard
automation for cohort campaigns, push/WhatsApp senders, a Snowflake+Slack
reporting agent, and a showcase dashboard that fronts the whole suite.

**[personal-automation-toolkit](https://github.com/adiadhiraj07-ops/personal-automation-toolkit)**
What I built for my own job search: bulk auto-apply agents for two job
portals (with local-LLM screening-question answers, no API billing) and a
LinkedIn hiring-signal scraper.

**[nba-decisioning-engine](https://github.com/adiadhiraj07-ops/nba-decisioning-engine)**
An ongoing, long-term-vision project of mine: an LLM-driven Next-Best-Action
decisioning agent for lifecycle/retention CRM in an e-commerce/marketplace
context -- pulling behavioural and inventory signals, asking an LLM for the
single best next action per user, and routing it across channels with a
long-term memory layer.

## Pinned

- `clevertap-crm-toolkit`
- `personal-automation-toolkit`
- `nba-decisioning-engine`

---

*Everything here is sanitized: no employer credentials, no customer or
colleague personal data, no proprietary content. Each repo documents
exactly what was changed and why in its own `SANITIZATION_REPORT.md`.*
