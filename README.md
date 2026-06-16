# Career OS — Personal Career Operating System
> A personal, agentic, LLM-powered system for career discovery, goal planning, progress coaching, and career intelligence.

**Owner:** Ayan  
**Status:** Planning / Pre-build  
**Last updated:** June 2026  
**Stack:** FastAPI · SQLite · LangGraph · Groq · Gemini · Tavily · React PWA · APScheduler

---

## What this is

Career OS is not a goal tracker. It is a **personal operating system for your career** — a system that deeply understands you (your skills, gaps, aspirations, constraints, personality), reasons about your career possibilities using real market data, and coaches you daily toward your goals.

The core loop:
1. **Discovery:** The system asks deep, probing questions to understand who you are, what you want, and what's realistic
2. **Exploration:** It searches the job market, finds career paths, and helps you compare 2-3 options with evidence
3. **Planning:** Your chosen path cascades into a skill-sequenced plan across flexible time horizons
4. **Daily coaching:** Every day, log what you did. The coach analyzes what you DIDN'T do, asks why, detects patterns, and gives specific improvement recommendations
5. **Adaptation:** Life events (hectic work, travel, burnout) automatically adjust expectations. Horizons stretch and compress based on real pace. Skills you develop at work get credit.

---

## North Star (Ayan's context)

**Current role:** Data / AI / ML Engineer at Intuitive AI (KnowledgeHub RAG platform)  
**2-year direction:** AI Researcher, with solid backend engineering fundamentals as the foundation  
**Key constraint:** Balancing company project work and personal growth simultaneously

---

## Key Differentiators

| Feature | What it means |
|---------|--------------|
| **Discovery Engine** | Multi-turn conversational agent that asks 100+ questions to deeply understand you before building any plan |
| **Skills: have AND lack** | Tracks what you can do AND what you can't. Gaps drive the plan. |
| **Web-augmented planning** | Searches job postings, salary data, career stories, and industry trends using Tavily during planning |
| **Coach mode** | Daily agent asks what you DIDN'T do, probes why, detects patterns, recommends specific improvements |
| **Life-aware** | Hectic work? Travel? The system adjusts pace, shifts tasks, and credits side-benefit skill gains |
| **Additive memory** | History is never deleted. Profile/skill changes are version-tracked. The system evolves safely. |
| **Accountability sharing** | Shareable read-only dashboards with per-partner permission controls |

---

## Document Index

| File | Contents |
|------|----------|
| `README.md` | This file — project overview and index |
| `architecture.md` | Full system architecture, components, data flow diagrams |
| `data-model.md` | SQLite schema — goals, skills, profile, resources, life events, governance |
| `agent-design.md` | All 7 agents — Discovery Engine, Planner, Daily Coach, Reflection, Conflict Resolver, Market Intel, Feed |
| `agentic-workflows.md` | LangGraph state machines, guardrails, approval gates, error handling for every agent |
| `tech-stack.md` | Every tool decision with rationale (incl. LangGraph, Tavily, PWA, memory governance) |
| `build-plan.md` | Phased build order — Phase 0 (Discovery), Phase 1 (Daily System), Phase 2 (Intelligence) |
| `frontend-design.md` | Complete UI design — 13 web screens, terminal TUI, Telegram bot, color system, navigation |

---

## Two-sentence summary of each layer

**Discovery Engine:** Multi-turn, multi-session conversational agent that asks deep questions, searches the web, and helps you go from "I want to do AI" to a validated, market-grounded career plan.

**User Profile & Skills:** Everything the system knows about you — aspirations, personality, constraints, skills you have, skills you lack, learning style, risk tolerance. All versioned, never deleted.

**Goal Graph (SQLite):** The operational database. Every goal, its parent, its horizon, its progress, pace, skill links — all queryable. Horizons are flexible (AI can recommend stretching/compressing).

**Cascade Engine:** The logic that propagates progress up the tree, adjusts for life events, validates skill dependencies, and triggers conflict detection.

**Daily Coach (Groq):** Runs daily in coach mode. Generates tasks, analyzes gaps, asks probing questions about skipped work, observes skill development signals, adjusts for life context.

**Planner Agent (Gemini Flash):** Runs infrequently. Takes your full profile + market data and builds or adjusts the cascade. Recommends resources based on your learning style.

**Memory Governance:** Append-only audit trail for all data changes. Schema can evolve via agent-proposed, user-approved migrations. Safe, predictable, reversible.

**Life Events:** Travel, hectic work, illness — the system adjusts expectations, credits side-benefit skills, and doesn't penalize you for being human.

**Resources:** Courses, books, papers tracked with unit-level progress. "Continue from Chapter 5, Section 3 of fast.ai."

**Accountability:** Shareable read-only dashboards for partners, with per-partner permission controls.

---

## Phase overview

- **Phase 0 (Discovery & Foundation):** Discovery Engine + data model + web search + path exploration + cascade generation. ~20-26 dev hours.
- **Phase 1 (Daily System):** Daily Coach + life events + resource tracking + conflict resolver + reflection + UI (PWA) + accountability. ~22-31 dev hours.
- **Phase 2 (Intelligence & Reach):** VPS + Telegram + market intel + nightly feed + Obsidian/Notion sync + Galaxy UI. ~23-31 dev hours.
