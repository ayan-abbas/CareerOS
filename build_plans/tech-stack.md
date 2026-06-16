# Career OS — Tech Stack Decisions

Every decision here is recorded with rationale so future-you (or a collaborator) understands why, not just what.

---

## Backend

### FastAPI (Python)
**Decision:** Yes  
**Rationale:** You already use it at Intuitive AI. Zero learning curve. Async support, automatic OpenAPI docs, pydantic validation. Perfect fit for a personal tool with a clean REST API.  
**Alternative considered:** Flask — rejected, less modern, more boilerplate.

### SQLite
**Decision:** Yes, for Phase 1  
**Rationale:** Zero infra, zero cost, runs on laptop. The goal graph and progress log are not high-concurrency workloads — this is a single-user personal tool. SQLite with WAL mode handles all Phase 1 needs perfectly. File sits in `data/career_os.db`.  
**Migration path:** When opening to multiple users (Phase 3+), migrate to PostgreSQL. Schema is portable, migration is straightforward with Alembic.  
**Alternative considered:** PostgreSQL from day one — rejected, overkill for a personal tool, adds Docker dependency unnecessarily early.

### APScheduler
**Decision:** Yes, runs inside FastAPI process  
**Rationale:** No separate service. No Docker container. No n8n to learn. A Python library that schedules jobs with cron syntax. Handles morning brief trigger, weekly review reminder, monthly replan suggestion. Install: `pip install apscheduler`.  
**Alternative considered:** n8n — rejected for Phase 1. You'd spend time learning a new tool to do something Python handles natively. n8n is worth it in Phase 2 for the multi-source feed pipeline.  
**Alternative considered:** Celery + Redis — rejected, massive overkill for a personal scheduler.

---

## LLM Layer

### Groq (`llama-3.3-70b-versatile`)
**Decision:** Primary model for daily/frequent agents  
**Rationale:** You already have the API key. Fast inference. Free tier is generous. `llama-3.3-70b-versatile` handles structured JSON output reliably for well-defined tasks. The daily feedback agent runs every day — cost and speed matter here.  
**Use for:** Daily Feedback Agent, Nightly Feed Agent (Phase 2), relevance scoring.

### Gemini 2.5 Flash
**Decision:** Primary model for planning/reasoning agents  
**Rationale:** You already have the API key. Long context window is important for the planner agent (full cascade + constraints + history). Better reasoning for complex multi-step planning tasks. Used sparingly — monthly replan, weekly reflection.  
**Use for:** Planner Agent, Reflection Agent, Market Intelligence Agent (Phase 2).

### OpenRouter (unified gateway)
**Decision:** Optional model routing layer, available from Phase 1  
**Rationale:** OpenRouter provides a single API endpoint and API key to access 500+ models from 60+ providers (OpenAI, Anthropic, Meta, Mistral, Google, DeepSeek, etc.) through an OpenAI-compatible interface. Useful for: experimenting with different models for each agent without managing multiple API keys, automatic fallbacks if a provider goes down, cost optimization by routing to cheaper providers.
**Integration:** OpenRouter's API is OpenAI-compatible — you can use the `openai` Python SDK with `base_url="https://openrouter.ai/api/v1"` and your OpenRouter API key. Zero code changes to switch a model from direct Groq to OpenRouter-routed Groq.
**Cost:** Free tier available for testing. Pay-per-token for production models — typically same price as direct provider, plus small OpenRouter margin.
**When to use:** When you want to try a new model (e.g., DeepSeek, Mistral) without getting a new API key. When Groq or Gemini has an outage and you need a fallback. When comparing model quality for a specific agent.
**Not a replacement for:** Direct API keys (Groq, Gemini) for your primary models. Direct calls are cheaper and lower-latency. Use OpenRouter for flexibility and fallbacks.

### Ollama (local)
**Decision:** Optional, Phase 2  
**Rationale:** For fully offline operation or when you want zero API cost. Llama 3.1 8B runs well on a modern laptop for lightweight tasks. Not needed in Phase 1.

---

## Agent Framework

### LangGraph
**Decision:** Primary agent orchestration framework  
**Rationale:** LangGraph provides explicit state machines for agentic workflows — you define every node (agent step), every edge (transition), and every state mutation. This gives maximum control and guardrails, which is critical for a system that modifies your career data.

**Why LangGraph over ADK:**
- **Explicit control:** Every transition is a defined edge in a graph. No implicit "let the agent figure out what to do next."
- **Human-in-the-loop:** First-class support for approval gates. The user must confirm before any data mutation happens.
- **State persistence:** Built-in checkpointing for multi-session conversations (perfect for Discovery Engine)
- **Model-agnostic:** Works with Groq, Gemini, OpenRouter, Ollama — any LLM provider
- **Observability:** Every step is traceable. You can see exactly what happened, in what order, and why
- **Production-proven:** Used by Klarna, Uber, LinkedIn in production

**Why NOT ADK:**
- ADK is easier to start but less controllable. For a system that writes to your career database, "easy but implicit" is the wrong tradeoff.
- ADK's full power requires Google Cloud (Vertex AI). LangGraph is fully self-hosted.
- ADK doesn't enforce guardrails — you'd build them yourself anyway.

**Integration:**
- Each agent (Discovery, Planner, Daily Coach, etc.) is a LangGraph `StateGraph`
- Shared state schema per agent (defined in `agentic-workflows.md`)
- Human approval nodes before any DB write
- See `agentic-workflows.md` for full workflow definitions

**Learning curve:** LangGraph requires understanding graph theory concepts (nodes, edges, state). Budget 1-2 weeks for learning before building Phase 0.

---

## Cross-Cutting Concerns

### CORS
**Decision:** Configured in FastAPI from day one  
**Rationale:** React dev server runs on `localhost:5173`, FastAPI on `localhost:8000`. Without CORS, the first API call from the frontend will fail.
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],  # dev, add production URL later
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### Timezone Handling
**Decision:** All timestamps stored in UTC. User's local timezone stored in `settings.timezone`. Conversion happens at the API boundary.  
**Rationale:** Storing in UTC avoids DST bugs and makes the system portable. The `day_boundary_hour` in settings (default 4am) determines when a "new day" starts — critical for night shift workers.
**Implementation:** Use `pendulum` or `zoneinfo` (stdlib) for timezone conversion. APScheduler jobs use the user's timezone from settings.

### Authentication
**Decision:** No auth in Phase 1 (localhost only). Simple API key in Phase 2 (VPS).  
**Phase 1:** Relies on network isolation (localhost). Acceptable for a personal tool on your laptop.  
**Phase 2:** Add a single `API_KEY` env var. FastAPI middleware checks `Authorization: Bearer {key}` on all endpoints except `GET /share/{token}` (partner access uses its own token). ~10 lines of code.  
**Phase 3:** If multi-user, migrate to FastAPI-Users or Auth0.

### Logging
**Decision:** Python `structlog` for structured JSON logging  
**Rationale:** Structured logs (not print statements) let you filter by agent, session, or request. JSON format works with any log aggregator later.  
**Implementation:** One logger per agent. Every agent call logs: input summary, model used, latency, output summary, any errors.

### Developer Schema Migrations
**Decision:** Alembic for developer-driven schema changes during development  
**Rationale:** The `schema_migrations` table handles agent-proposed changes. But during dev, YOU change the schema constantly. Alembic tracks developer migrations so you don't lose data or write manual ALTER TABLE statements.  
**Setup:** `alembic init` in Phase 0.1. Takes 15 minutes.

### UUID Version
**Decision:** `uuid4()` (Python stdlib) for all primary keys  
**Rationale:** Random UUIDs, no sortability needed (sorting is by timestamps). No external dependency. 36-character strings in SQLite TEXT columns. Performance is fine for a single-user database with <100k rows.

### Discovery Context Management
**Decision:** Sliding window + progressive summarization  
**Rationale:** A 30-60 minute discovery conversation across multiple sessions can exceed even Gemini's context window. Instead of feeding the entire conversation history every turn, use a sliding window with summaries.

**Strategy:**
```
Turn 1-20:   Full conversation in context (fits easily)
Turn 21-40:  Turns 1-10 summarized into a "profile snapshot", turns 11-40 in full
Turn 41-60:  Turns 1-20 summarized, turns 21-60 in full
Turn 61+:    Progressive summarization — oldest third always summarized
```

**Implementation:**
1. After every 10 turns, the agent generates a structured summary of insights so far
2. Summary is saved to `discovery_sessions.insights_extracted`
3. On context reload: latest summary + recent turns + current profile state
4. Profile updates (stored in `user_profile`) act as a durable memory — even if conversation is summarized, the profile retains all facts
5. Pause/resume loads: summary + last 10 turns + full `user_profile` + full `skill_inventory`

---

## Scheduling / Automation

### APScheduler
**Decision:** Phase 1  
See Backend section above.

### n8n (self-hosted)
**Decision:** Phase 2 only  
**Rationale:** The Phase 2 nightly feed pipeline — 8+ RSS sources, relevance scoring, brief generation, Telegram delivery — is exactly the workflow n8n excels at. Visual node editor makes the multi-source pipeline easy to maintain without writing glue code. Self-hosted means free.  
**When to introduce:** When building the nightly feed agent. Not before.  
**Hosting:** Same VPS as the main app.

---

## Knowledge Layer

### Obsidian
**Decision:** Knowledge and learning layer (not the goal database)  
**Rationale:** Free for personal use. Local Markdown files — no vendor lock-in, no sync required. Bidirectional linking creates a knowledge graph of papers read, skills built, concepts understood. The graph view visualizes how your learning connects over time. Feeds rich context to agents via RAG or direct file reading.  
**Role in the system:** You maintain an Obsidian vault alongside the app. A Phase 2 sync job writes goal summaries to the vault as `.md` files. The vault also holds your reading notes, paper summaries, and skill breakdowns — context that makes the planner agent smarter when you provide it.  
**Not a replacement for:** SQLite. Obsidian is for human thinking, SQLite is for programmatic querying.

### Notion
**Decision:** Reflection and review layer (Phase 2)  
**Rationale:** You already use Notion extensively. The free tier is unlimited for individuals. Beautiful timeline and table views for weekly reviews. The Notion API (free) lets the backend sync summaries automatically.  
**Role in the system:** A sync job (runs hourly or on demand) pushes goal summaries and progress snapshots to a Notion database. You use Notion for weekly reviews and the "big picture" view. You don't write to Notion manually — the app writes it.  
**Not a replacement for:** SQLite. Never use Notion as the operational database.  
**API note:** Notion API rate limit is 3 requests/second. Batch updates, don't hammer it.

---

## Interaction Surface

### Web UI (React PWA)
**Decision:** Primary interface, works on both desktop and mobile  
**Rationale:** PWA (Progressive Web App) gives you mobile support without building a native app. Installable on phone home screen, works offline for cached data, responsive layout. React with Tailwind CSS. One codebase, all screen sizes.  
**Phase 0 scope:** Onboarding/discovery conversation UI with progress indicator.  
**Phase 1 scope:** Daily dashboard, check-in flow (including coach Q&A), goal tree, skill inventory (have + gap views), resource tracker, life events manager, weekly review form, accountability partner management, partner read-only dashboard.  
**Phase 2 scope:** Galaxy/spatial goal explorer, skill dependency graph, pace trend charts, feed display.  
**PWA setup:** `vite-plugin-pwa` handles service worker, manifest, and caching. Takes ~30 minutes to configure.

### Telegram Bot
**Decision:** Phase 2  
**Rationale:** The interaction surface you'll actually use daily once on VPS. Morning brief, progress logging, coach Q&A, life event logging, resource progress — all over Telegram.  
**Why not Phase 1:** Needs always-on server.

### CLI
**Decision:** Optional, always available  
**Rationale:** Quick logging without opening a browser. `python cli.py log --progress 0.7 --signal on_track`. Takes an hour to build.

---

## Infrastructure

### Development: Laptop
No server, no Docker, no DevOps. `uvicorn main:app --reload`. SQLite file in project folder.

### Phase 2: VPS Deployment
**Decision:** Any generic VPS provider (2 vCPU, 4GB RAM, 40GB SSD is sufficient)  
**Options:** Hetzner CX21 (~₹300/mo), DigitalOcean Basic ($12/mo), Linode Shared ($12/mo), AWS Lightsail ($10/mo)  
**Why generic:** The app is fully Dockerized — provider doesn't matter. Pick the cheapest with decent latency from your location.  
**Deployment:** Docker Compose. Services: FastAPI app, n8n (Phase 2).  
**Migration effort:** ~30 minutes if env vars are set up correctly from day one.

### Environment Variable Requirements (from day one)
```env
DATABASE_URL=sqlite:///./data/career_os.db
GROQ_API_KEY=...
GEMINI_API_KEY=...
TAVILY_API_KEY=...              # Web search for Discovery Engine + Market Intel
OPENROUTER_API_KEY=...          # Optional: unified model gateway for fallbacks + experimentation
ENVIRONMENT=development   # or 'production'
DAILY_BRIEF_TIME=07:00    # cron trigger time
EOD_REVIEW_TIME=21:00     # end-of-day coach prompt
TELEGRAM_BOT_TOKEN=...    # Phase 2
NOTION_API_KEY=...         # Phase 2
```

---

## What was explicitly rejected and why

| Tool | Rejected for | Reason |
|------|-------------|--------|
| n8n (Phase 1) | Core scheduling | Learning overhead, Python does it natively |
| PostgreSQL (Phase 1) | Database | Overkill, adds infra dependency |
| Celery + Redis | Task queue | Massive overkill for a personal scheduler |
| Google ADK | Agent framework | Less control over agent transitions. LangGraph's explicit state machines give tighter guardrails for safety-critical workflows |
| LangChain (raw) | Agent framework | LangGraph (part of LangChain ecosystem) is used directly. Raw LangChain chain-of-calls is too implicit |
| Pinecone / Qdrant | Vector DB | Not needed in Phase 1; Obsidian vault + direct file context is sufficient |
| Firebase | Backend | Vendor lock-in, not needed for single-user tool |
| Vercel / Netlify | Hosting | Frontend-only, need full Python backend |
| Native mobile app | Mobile access | PWA provides installable mobile experience without separate codebase |

---

## Web Search Layer

### Tavily (via MCP)
**Decision:** Primary web search provider for Discovery Engine and Market Intelligence  
**Rationale:** Already configured as an MCP tool in the workspace. Provides clean, structured search results optimized for AI consumption. Four tools available:
- `tavily_search` — broad web search (job postings, career stories, trends)
- `tavily_extract` — extract structured data from a specific URL (job descriptions, course details)
- `tavily_crawl` — deep crawl of a website (company career pages, course syllabi)
- `tavily_map` — get sitemap/structure of a website  
**Cost:** Tavily has a free tier (1,000 searches/month). Paid plans start at $20/month for 10,000 searches. For a personal tool with monthly market research + on-demand discovery, the free tier is likely sufficient.  
**Use for:** Discovery Engine (during onboarding and re-discovery conversations), Market Intelligence Agent (monthly scans), Resource recommendation (finding courses/books).  
**Integration:** Exposed as function-calling tools to Gemini 2.5 Flash agents. The agent decides when to search — no separate orchestration needed.

---

## Memory & Governance

### Append-only data model + memory_changelog
**Decision:** All profile/skill/goal mutations are logged to an audit trail  
**Rationale:** When the AI updates your profile or skill assessment, you need to be able to see what changed, when, and why. The `memory_changelog` table captures every mutation. This is not just for debugging — it's core to the trust model. You should never wonder "why does the system think I'm a 4 in PyTorch?"  
**Implementation:** SQLite triggers or application-level middleware that auto-logs before every UPDATE/INSERT on governed tables.

### Schema migrations (agent-proposed)
**Decision:** Agents can propose new tables/columns, user approves  
**Rationale:** As the system learns more about you, it may need to track things not anticipated in the initial schema. Rather than hardcoding every possible field, the system can evolve. Guardrails: only additive changes (ADD TABLE/COLUMN), never destructive, always reversible, rate-limited, user-approved.  
**Risk:** Schema bloat. Mitigated by rate limiting (max 2 proposals/week) and user approval.

---

## Accountability

### Token-based shareable links
**Decision:** Partner access via unique URLs, no login required  
**Rationale:** Accountability partners shouldn't need to create accounts. A unique token in the URL provides access. Granular per-partner permissions control what's visible. Revoking access is instant (deactivate the partner record).  
**Security:** Tokens are UUIDs (unguessable). HTTPS required in production. No sensitive data (aspirations, values, constraints) is ever exposed to partners — only goal progress, pace, and optionally skills/resources.
