# Kevin Williams

**Revenue infrastructure, shipped and inspectable**

**GTM Systems · RevOps · AI Ops** — Atlanta, GA · **[krwilliams.dev →](https://krwilliams.dev)** · [Module Center →](https://krwilliams.dev/#index) · [Resume & PDF →](https://krwilliams.dev/#resume) · [LinkedIn →](https://www.linkedin.com/in/kevin-r-80b30873)

Seven years inside high-growth revenue teams—from frontline support and carrying a quota to owning the CRM, billing, and automation stack. Every tool in this portfolio is built in **TypeScript, Python, and Cloudflare** around one rule: **preview the change, require a human yes, and keep a 30-day undo.**

---

### Core Principles

| Clean Data | Safe AI | Built to Last |
| --- | --- | --- |
| CRM deals and Stripe billing reconciled to the exact dollar with zero silent drift | Human-in-the-loop approval locks before any live customer record mutates | Documented schemas, version control, 30-day undo snapshots, and zero black boxes |

---

### How Every System Gets Built

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/revops-ai-loop-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/revops-ai-loop-light.svg" />
  <img alt="How Every System Gets Built — Live Context to Human-in-the-Loop Gate to Auditable Execution" src="./assets/revops-ai-loop-light.svg" width="100%" />
</picture>

- **Read live data safely.** Pull real CRM, Stripe, and schema context in read-only mode so decisions never rely on stale exports.
- **Preview before writing.** Default to `DRY_RUN=true` and surface exact record + dollar impact before anything changes.
- **Require a human `yes`.** Route high-impact writes to Slack with a one-time approval lock and 30-day rollback snapshot.

---

### Selected Builds

#### Living Portfolio & Public Demos
- **[krwilliams.dev — Living Revenue Systems Portfolio →](https://krwilliams.dev)**  
  Interactive 4-tab portfolio (**Home · 94-Module Index · Resume & PDF · Contact**) featuring the searchable 94-architecture Module Center, interactive GTM Stack Proficiency dossier (**HubSpot · Salesforce · Clay · Stripe**), and human-in-the-loop architecture diagrams.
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

### Core GTM & Engineering Stack

| Layer | Tools |
| --- | --- |
| **Core GTM Pillars** | **HubSpot** *(RevOps Certified)* · **Salesforce** *(Admin & Platform App Builder)* · **Clay** · **Stripe** |
| **Extended Ops** | Outreach · Looker · Metabase · Slack · Linear · Notion · Intercom |
| **Build & Cloud** | TypeScript · Python · SQL · Cloudflare Workers (D1, KV, Queues, Vectorize) · Vercel · Supabase |
| **AI & Agents** | Claude Code · Codex · Cursor · MCP · OpenAI & Anthropic APIs |

---

Inspect all 94 architectures at **[krwilliams.dev →](https://krwilliams.dev)**, view the **[redacted resume PDF →](https://krwilliams.dev/resume.pdf)**, or **[connect on LinkedIn →](https://www.linkedin.com/in/kevin-r-80b30873)** *(open to full-time W-2 & contract roles — remote US or Atlanta hybrid)*.
