# Hi, I'm Kevin Williams

**GTM Systems · RevOps · AI Ops** - Atlanta, GA  
[Connect on LinkedIn →](https://www.linkedin.com/in/kevin-r-80b30873)

I'm a RevOps operator who builds. I turn messy GTM workflows, CRM data and scattered team knowledge into tools people can trust, and I learn the craft of software by shipping them.

My work sits where **Revenue Operations** meets **AI systems**: useful automation, with a person in control of what matters.

---

### What I work on

- **CRM and pipeline:** clean data, clear stages and reporting people believe
- **Connected systems:** keeping sales, billing and support tools in sync
- **AI agents and automation:** assistants that answer from live data and ask before they change it

### How I design AI for RevOps

```mermaid
flowchart LR
    Ask["Question or request"] --> Agent["AI agent"]
    Memory["Shared memory<br/>decisions, playbooks, lessons"] <--> Agent
    Data["Live CRM, billing<br/>and support data"] --> Agent
    Agent --> Preview["Preview the change"]
    Preview --> Approve{"Person approves?"}
    Approve -->|Yes| Write["Make the change"]
    Approve -->|No| Stop["Nothing changes"]
    Write --> Log["Log it, verify it,<br/>make it undoable"]
    Log --> Memory
```

- **Guardrails before autonomy.** Dry run by default, human approval for writes, and a log of every change.
- **Honest trade-offs.** I document what can break, not just the happy path.
- **Context that compounds.** Decisions and lessons carry forward, so agents don't start cold.

### Core stack

| | |
|---|---|
| **GTM and ops** | HubSpot, Salesforce, Stripe, Outreach, Slack, Linear, Notion, Intercom, Metabase |
| **Build** | TypeScript, Python, SQL, Node.js, Bun |
| **Cloud and data** | Cloudflare Workers, Vercel, Supabase (Postgres), Fly.io |
| **AI** | Claude Code, Codex, Cursor, MCP, OpenAI and Anthropic APIs |

### What's next

I'm building public demos of these patterns with made-up data. In the meantime, I'm happy to talk through how I'd approach a problem - [reach out on LinkedIn](https://www.linkedin.com/in/kevin-r-80b30873).
