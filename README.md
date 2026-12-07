# Hi, I'm Kevin Williams

**GTM Systems Analyst · RevOps · GTM Ops · AI Ops** — Atlanta, GA  
[Connect on LinkedIn →](https://www.linkedin.com/in/kevin-r-80b30873)

I'm a non-technical operator who builds production internal tools—and learns core software fundamentals (APIs, write guardrails, persistent state & context, deployment, version control, and operational trade-offs) by shipping them.

My work sits at the intersection of **Revenue Operations** and **AI Systems**: turning messy GTM workflows, CRM hygiene, and cross-tool knowledge into reliable, auditable, human-in-the-loop software.

---

### Core Stack

- **Languages & Runtimes:** TypeScript, Python, Node.js, Bun, SQL
- **Cloud & Data:** Cloudflare Workers (D1, KV, Queues, Vectorize, R2), Vercel, Supabase (Postgres), Fly.io, MCP
- **AI & Builder Workflow:** Claude Code, Codex, Cursor, OpenAI / Anthropic APIs, local embeddings (PGLite + `bge-small`)
- **GTM & Ops Surfaces:** Slack, HubSpot, Linear, Notion, Stripe, Outreach, Sybill, Intercom, Metabase

---

### Flagship Architecture (3-System Stack)

My flagship systems separate **stateless, guardrailed execution** from **shared persistent memory** and **daily operational cadence**:

```mermaid
flowchart LR
    subgraph Memory["grokbrain · Persistent Memory"]
        Vault["Git-Versioned Markdown Vault<br/>Embedded PGLite + Local Embeddings"]
    end

    subgraph Execution["kevbot · Guardrailed RevOps Agent"]
        SlackBot["Cloudflare Worker + Vectorize RAG<br/>Preview -> Approver 'yes' Gate -> Write Ledger"]
        Board["Next.js Read-Only Ops Board"]
    end

    subgraph Cadence["eos · Daily Operating System"]
        Chief["Bun + Tauri Local App + MCP Server<br/>Headless Claude Rhythms + Python Secret Guard"]
        Watchdog["Cloudflare Worker + D1 Watchdog"]
    end

    Vault <-->|"Decisions, lessons & playbooks"| SlackBot
    Vault <-->|"Context & skill packs"| Chief
    SlackBot --> Board
    Chief <--> Watchdog
```

| System | Role in the Stack | Key Engineering & Guardrails |
| --- | --- | --- |
| **`kevbot`** *(Private)* | **RevOps Slack Agent & Guardrailed Write Engine** | Cloudflare Worker + Next.js ops board. Answers GTM questions via live CRM/billing/ticketing tools + Vectorize RAG; gates every HubSpot/Linear mutation behind a preview, single-approver `yes` confirmation, one-shot execution claim, Supabase write ledger, and fail-closed `DRY_RUN` default. |
| **`grokbrain`** *(Private)* | **Shared Persistent Memory Vault & Hybrid Search** | Markdown knowledge vault backed by embedded PGLite + local `bge-small` embeddings (zero external embedding API keys) and Sigma.js graph clustering. Persists decisions, playbooks, and incident lessons across sessions and agents. |
| **`eos`** *(Private)* | **Daily Operating System & Headless Chief-of-Staff** | Local Bun + Tauri desktop app paired with a Cloudflare Worker + D1 delivery watchdog. Runs scheduled headless `claude -p` briefs/reviews with strict tool allowlists, per-run spend caps, deduped Slack DM delivery, an MCP server, and a Python policy/secret scrubber (`hermes-shield`). |

> **Repository Access:** Source repositories across this stack (30+ GTM, RevOps, MCP, and agent tooling systems) are sanitized and kept private. Live code walkthroughs and temporary read access are available during interviews—reach out via [LinkedIn](https://www.linkedin.com/in/kevin-r-80b30873).

---

### How I Build

- **Guardrails before autonomy:** Fail-closed dry-run defaults, explicit human approval gates on CRM/ticketing mutations, one-shot idempotency claims, and auditable Postgres/D1 ledgers.
- **Honest trade-offs:** Every system README documents known failure modes, rate-limit boundaries, and invariants that must not break—not just happy-path demos.
- **Compounding operational context:** Keeping durable institutional memory (`grokbrain`) decoupled from stateless edge workers (`kevbot`, `eos`) so agents stop starting every session cold.
