# Kevin Williams

**GTM Systems · RevOps · AI Ops** — Atlanta, GA · **[krwilliams.dev →](https://krwilliams.dev)** · [LinkedIn →](https://www.linkedin.com/in/kevin-r-80b30873)

I'm a RevOps operator who builds. I turn messy GTM workflows, CRM data, and scattered team knowledge into internal tools people can trust—learning core software fundamentals (APIs, write guardrails, persistent state, deployment, and operational trade-offs) by shipping them.

My work sits where **Revenue Operations** meets **AI systems**: practical automation that moves fast, with a human firmly in control of what changes.

---

### What I Build

| CRM & Pipeline Integrity | Connected GTM Systems | Guardrailed AI Ops |
| --- | --- | --- |
| Clean schemas, disciplined lifecycle stages, and reporting teams actually trust | Bidirectional syncs and health watchdogs keeping sales, billing, and support aligned | Agents that answer from live data, preview every mutation, and ask before writing |

---

### How I Design AI for RevOps

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/revops-ai-loop-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/revops-ai-loop-light.svg" />
  <img alt="How I Design AI for RevOps — Live Context to Human-in-the-Loop Gate to Auditable Execution" src="./assets/revops-ai-loop-light.svg" width="100%" />
</picture>

- **Guardrails before autonomy.** Fail-closed dry-run defaults, explicit human approval on writes, one-shot execution locks, and an audit log you can unwind.
- **Honest trade-offs.** Documenting failure modes, rate limits, and invariants that must not break—not just the happy path.
- **Context that compounds.** Separating durable institutional memory from stateless runs so agents don't start every session cold.

---

### Selected Builds

#### Public Interactive Workbench & Demos
- **[krwilliams.dev — Personal Engineering Workbench →](https://krwilliams.dev)**  
  Interactive 94-system GTM & AI architecture index, 3-tool live sandbox (AI write-gate proxy, CRM ↔ Stripe MRR bridge calculator, and lead-routing failover ladder), and production teardowns.
- **[Sample GTM Systems Check →](https://kevinwilliams-34.github.io/gtm-systems-check-sample/)** · [View Code](https://github.com/kevinwilliams-34/gtm-systems-check-sample)  
  A zero-dependency Python RevOps audit on synthetic SaaS data: reconciles CRM vs. billing MRR to the exact dollar with an assertion-checked bridge, catches misrouted leads to departed reps, flags AI notetakers overwriting human edits within 48 hours, normalizes status/domain drift, and previews every fix before anything changes.

#### Production Patterns *(Private Repos — Live Walkthroughs Available)*

| System Pattern | Stack | Architecture & Guardrails |
| --- | --- | --- |
| **Guardrailed RevOps Slack Agent & Ops Board** | Cloudflare Workers · Vectorize · Queues · Supabase · Next.js | Answers GTM asks from live CRM, billing, and ticketing APIs + RAG; gates every write behind a diff preview, single-approver `yes` confirmation, one-shot execution claim, Supabase write ledger, and fail-closed `DRY_RUN`. |
| **Shared Persistent Memory Vault & Local Search** | Python · Markdown · Embedded PGLite · Local Embeddings · Sigma.js | Git-versioned knowledge vault with hybrid keyword + local vector search (zero external embedding keys) and graph clustering so agents retain decisions, playbooks, and incident lessons across sessions. |
| **Daily Operating System & Headless Chief-of-Staff** | TypeScript (Bun) · Tauri · Cloudflare Workers + D1 · MCP · Python | Scheduled headless morning briefs and meeting prep enforcing strict tool allowlists, spend caps, deduped Slack DMs via a 1-minute watchdog cron, and a Python policy/secret scrubber. |
| **CRM Governance & Billing-to-CRM Pipelines** | TypeScript · Python · Hono · Cloudflare D1/R2 · Vercel | CRM property governance CLI/dashboard, nightly billing-to-CRM deduplication, bidirectional outreach task syncs, call-scoring engines, and Svix-verified webhook monitors. |

---

### Core Stack

| Layer | Tools |
| --- | --- |
| **GTM & Ops** | HubSpot · Salesforce · Stripe · Outreach · Slack · Linear · Notion · Intercom · Metabase |
| **Build** | TypeScript · Python · SQL · Node.js · Bun |
| **Cloud & Data** | Cloudflare Workers (D1, KV, Queues, Vectorize) · Vercel · Supabase (Postgres) · Fly.io |
| **AI & Agents** | Claude Code · Codex · Cursor · MCP · OpenAI & Anthropic APIs |

---

Explore the full interactive workbench at **[krwilliams.dev →](https://krwilliams.dev)** or **[reach out on LinkedIn →](https://www.linkedin.com/in/kevin-r-80b30873)**.
