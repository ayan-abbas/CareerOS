# Career OS — Learning Path

---

## Depth Levels Explained

- **DEEP** — Master this thoroughly. You'll use it constantly, debug edge cases, and need strong intuition.
- **INTERMEDIATE** — Know how to use it practically. Understand the main concepts. OK to look up details when needed.
- **FOUNDATIONAL** — Basic understanding is enough. Know what it does, not every detail. Copy/paste examples are fine.
- **SKIP** — Don't learn this. LLM generates it. You review for correctness but don't write or study it.

---

## MUST LEARN (Core to Building Career OS)

These are non-negotiable. You'll be debugging and iterating on these constantly:

- [ ] **LangGraph** (1-2 days, hands-on learning) — **DEEP**
  - **State Graphs & Node Definitions** — The foundation
    - State as `TypedDict` (what data flows through the graph)
    - Nodes are async functions that read state, do work, return updated state
    - Example: `async def call_llm(state: MyState) -> dict:`
  
  - **Edges & Conditional Routing** — How nodes connect
    - Simple edges: `graph.add_edge("node_a", "node_b")`
    - Conditional edges: routing function reads state, returns next node name
    - Example: If `state["approval"] == "approved"`, go to write_to_db; else go to ask_again
  
  - **Human-in-the-Loop Approval Gates** — CRITICAL for Career OS
    - Pause graph before dangerous nodes (DB writes)
    - API returns state to frontend for user review
    - User approves/rejects, graph resumes from pause point
    - Example: Extract goal → [PAUSE] → User approves → Write to DB
  
  - **Checkpointing & Session Management** — Multi-turn conversations
    - After each node, state is saved (checkpoint)
    - Thread ID = conversation session identifier
    - Resume with same thread_id loads prior state + continues
    - Example: Discovery agent across 5 sessions with same thread_id
  
  - **Invoking & Streaming** — How FastAPI calls the graph
    - `await graph.ainvoke(state, config={"thread_id": id})` — wait for END
    - `async for event in graph.astream(state, config=...)` — stream each node output
  
  - **Integrating LLM Calls** — Nodes call Groq/Gemini
    - Node function: call LLM, parse JSON, return updated state
    - Structured output: JSONOutputParser for reliable responses
  
  - **Depth: Advanced** — You'll spend most time here. Learn by building small graphs, not reading theory. See "Quick Learning Path" below.

- [ ] **LangChain Refresher** (a few days of hands-on) — **INTERMEDIATE**
  - Runnable interface & chaining with `|`
  - JSONOutputParser (for structured agent outputs)
  - Message types and chat history
  - **Depth: Intermediate** — Know how to use it, not every detail. You're using LangChain *within* LangGraph, so this is secondary.

- [ ] **FastAPI Fundamentals** — **INTERMEDIATE**
  - Route definitions and request/response validation
  - Dependency injection (for DB sessions, user context)
  - CORS setup (one-time config, then forget about it)
  - Async patterns (basic understanding)
  - **Depth: Intermediate** — Build API endpoints confidently, but you don't need to optimize performance or know every advanced feature.

- [ ] **SQLAlchemy ORM** (hands-on with your data model) — **INTERMEDIATE**
  - Model definitions matching your schema
  - Session management & query patterns
  - Many-to-many relationships (your junction tables)
  - **Depth: Intermediate** — Write queries that work and understand joins. Don't memorize the API; use LLM for complex queries.

- [ ] **SQLite Fundamentals** — **FOUNDATIONAL**
  - WAL mode configuration (one-time, then done)
  - Basic schema design and indexes
  - **Depth: Foundational** — Understand why WAL is good. Know basic SQL. That's it.

- [ ] **APScheduler** — **INTERMEDIATE**
  - Cron scheduling inside FastAPI
  - Timezone-aware scheduling with `day_boundary_hour` (critical for your use case)
  - **Depth: Intermediate** — Build and test schedulers. Timezone logic is critical so understand it well.

- [ ] **Groq & Gemini API Integration** — **INTERMEDIATE**
  - How to swap between models in your agents
  - Structured JSON output modes
  - Token/cost tracking
  - **Depth: Intermediate** — Know how to configure each API and handle responses. Let LLM handle edge cases.

- [ ] **Timezone Handling** (critical for night shift support) — **DEEP**
  - When does "today" start? (`day_boundary_hour`)
  - UTC storage + local conversion at API boundary
  - **Depth: Deep** — This is a core requirement for your use case. Get this right.

- [ ] **Discovery Agent's Progressive Summarization** — **DEEP**
  - Sliding window context management
  - Generating & storing insights summaries
  - Pause/resume logic
  - **Depth: Deep** — This is a complex agent pattern unique to Career OS. Understand the algorithm thoroughly.

- [ ] **structlog** (basic setup) — **FOUNDATIONAL**
  - One logger per agent
  - What to log at each step (input, model used, latency, output)
  - **Depth: Foundational** — Just use it. Copy a working example, configure once, move on.

---

## NICE-TO-KNOW (Understand at a High Level, Learn as You Build)

You don't need deep expertise upfront, but understand the *concepts*:

- [ ] **Alembic Migrations** — **FOUNDATIONAL**
  - Understand that it tracks schema changes, but you can use LLM to generate migrations
  - **Depth: Foundational** — Know the concept. Let the LLM generate migration files, you review them.

- [ ] **Pydantic V2** — **FOUNDATIONAL**
  - Learn as you write request models (LLM can help)
  - **Depth: Foundational** — Pick it up while building routes. Don't study it separately.

- [ ] **UUID & Timestamps** — **FOUNDATIONAL**
  - Basic usage, let LLM handle boilerplate
  - **Depth: Foundational** — Understand `uuid4()` generates random IDs, know that timestamps are UTC. That's enough.

- [ ] **OpenRouter** — **FOUNDATIONAL**
  - Nice-to-know for fallbacks, skip in Phase 1
  - **Depth: Foundational** — Optional. Only learn if you decide to implement model fallbacks.

---

## SAFE TO DELEGATE (Don't Learn These; Use an LLM)

These are well-understood problems with standard solutions. The LLM can generate them correctly:

- [ ] **React/Frontend Development** — **SKIP**
  - Functional components, hooks, state management — have the LLM generate this
  - You review the UI, not the React code
  - **Depth: None** — Completely delegate. Review output for UX quality, not code quality.

- [ ] **Tailwind CSS** — **SKIP**
  - LLM generates responsive designs
  - **Depth: None** — Don't learn this. You tell the LLM "make it mobile-friendly," it handles it.

- [ ] **PWA Setup** — **SKIP**
  - `vite-plugin-pwa` is templated, set once and forget
  - **Depth: None** — Copy template from docs, configure once in Phase 1, never touch again.

- [ ] **HTTP Client Setup** — **SKIP**
  - Fetch or axios boilerplate, LLM handles
  - **Depth: None** — LLM generates all API calls. You validate endpoints match your backend.

- [ ] **Alembic Boilerplate** — **SKIP**
  - LLM generates migrations from your models
  - **Depth: None** — Run `alembic init` once, then let LLM generate migration files.

- [ ] **Phase 2+ Tech** — **SKIP FOR NOW**
  - n8n, Telegram Bot SDK, Notion API, Ollama
  - **Depth: None** — Learn when you build Phase 2. Not relevant now.

---

## Quick Learning Path (1-2 Days of Hands-On Practice)

**Don't study theory. Build small graphs to learn.**

### Day 1 (Half Day): Core Concepts via Building

1. **Build a Toy Graph** (30 min)
   - 3 nodes: `start` → `llm_call` → `extract_json` → `END`
   - State: `{"messages": list, "extracted": dict}`
   - Test locally with dummy data
   - Goal: Understand nodes read state, return dict, state merges

2. **Add Conditional Routing** (30 min)
   - After `llm_call`, route based on output
   - If JSON is valid → `extract_json`
   - If invalid → `retry_llm`
   - Goal: Understand routing function returns node name

3. **Add an Approval Gate** (30 min)
   - Add a `wait_for_approval` node after extraction
   - Pause graph at that node (checkpoint)
   - Simulate resuming with approval decision
   - Goal: Understand pause/resume + thread_id

### Day 2: Integration with FastAPI + Database

1. **FastAPI Route Invokes Graph** (30 min)
   - POST `/start-discovery` → invoke graph with thread_id
   - GET `/discovery/{thread_id}` → get current state
   - POST `/approve-goal/{thread_id}` → resume graph with approval
   - Goal: Graph runs from FastAPI, not just local tests

2. **LLM Integration** (30 min)
   - One node calls Groq API
   - Parse structured JSON (JSONOutputParser)
   - Error handling if parse fails
   - Goal: Real LLM call inside graph node

3. **Checkpoint Persistence** (30 min)
   - Configure SQLite Saver for checkpoints
   - Verify graph resumes from correct state after pause
   - Goal: Multi-turn conversations work

### That's It

You now understand LangGraph well enough to build all 7 agents. Everything else is repetition with different prompts and logic.

---

## Full Timeline (After Quick Learning)

- **Days 1-2:** Quick LangGraph hands-on (above)
- **Days 3-4:** FastAPI + SQLAlchemy + your data model (2 days)
- **Days 5-6:** APScheduler + timezone handling (1-2 days)
- **Days 7-8:** Integration testing + first agent build (1-2 days)

**Then:** Start Phase 0.1 (Discovery Agent). Use LLM to generate boilerplate (migrations, frontend, React). You focus on agent logic and guardrails.

---

## Context

This learning path focuses on what **you** need to deeply understand to build and debug Career OS. Everything else can be delegated to the LLM, as long as you understand the *concepts* and can validate the output. The goal is to get you productive on the agent logic and backend orchestration — the core of the system — without getting stuck on frontend or DevOps work.
