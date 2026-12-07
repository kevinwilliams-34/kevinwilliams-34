# Hi, I'm Kevin Williams

**GTM Systems Analyst · RevOps · GTM Ops · AI Ops** — Atlanta, GA  
[LinkedIn](https://www.linkedin.com/in/kevin-r-80b30873)

I'm a non-technical operator who builds production internal tools—and learns core software fundamentals (APIs, write guardrails, persistent state & context, deployment, version control, and operational trade-offs) by shipping them.

My work sits at the intersection of **Revenue Operations** and **AI Systems**: turning messy GTM workflows, CRM hygiene, and cross-tool knowledge into reliable, auditable, human-in-the-loop software.

---

### Core Stack

- **Languages & Runtimes:** TypeScript, Python, Node.js, Bun, SQL
- **Cloud & Data:** Cloudflare Workers (D1, KV, Queues, Vectorize, R2), Vercel, Supabase (Postgres), MCP
- **AI & Builder Workflow:** Claude Code, Codex, Cursor, OpenAI / Anthropic APIs, local embeddings (PGLite)
- **GTM & Ops Surfaces:** Slack, HubSpot, Linear, Notion, Stripe, Outreach, Intercom, Metabase

---

### Flagship Systems

These three repositories form one cohesive GTM / AI Ops stack—covering **guardrailed execution**, **shared persistent memory**, and **daily operational cadence**:

| System | Role in the Stack | Key Engineering & Guardrails |
| --- | --- | --- |
| [**`kevbot`**](https://github.com/kevinwilliams-34/kevbot) | **RevOps Slack Agent & Guardrailed Write Engine** | Cloudflare Worker + Next.js ops board. Answers GTM questions via live CRM/billing/ticketing tools + Vectorize RAG; gates every HubSpot/Linear mutation behind a preview, single-approver `yes` confirmation, one-shot execution claim, Supabase write ledger, and fail-closed `DRY_RUN` default. |
| [**`grokbrain`**](https://github.com/kevinwilliams-34/grokbrain) | **Shared Persistent Memory Vault & Hybrid Search** | Markdown knowledge vault backed by embedded PGLite + local `bge-small` embeddings (no external embedding keys) and Sigma.js graph clustering. Persists decisions, playbooks, and lessons across sessions and agents. |
| [**`eos`**](https://github.com/kevinwilliams-34/eos) | **Daily Operating System & Headless Chief-of-Staff** | Local Bun + Tauri app paired with a Cloudflare Worker + D1 watchdog. Runs scheduled headless `claude -p` briefs/reviews with strict tool allowlists, spend caps, deduped Slack DM delivery, an MCP server, and a Python policy/secret guard (`hermes-shield`). |

---

### How I Build

- **Guardrails before autonomy:** Dry-run by default, explicit human approval gates on writes, one-shot idempotency keys, and auditable ledgers.
- **Honest trade-offs:** Every flagship README documents known gaps, failure modes, and what not to break—not just happy-path demos.
- **Persistent context:** Separating durable operational memory (`grokbrain`) from stateless execution (`kevbot`, `eos`) so agents compound context instead of starting cold.
