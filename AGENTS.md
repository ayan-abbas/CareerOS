# CareerOS — Agent Notes

## Repo state
Pre-build / planning. **No source code exists yet** — no `api/`, `agents/`, `ui/`, no `package.json`, no `requirements.txt`.
The system spec lives in `build_plans/` (8 markdown files). Treat those files as the source of truth; do not invent a design that conflicts with them.

## Where to look first
For architecture, schema, agent behavior, or UI design questions, read the relevant file in `build_plans/`. The README's "Document Index" table maps each design file to its purpose.

Key files whose contents you should not guess:
- `build_plans/architecture.md` — components and data flow
- `build_plans/data-model.md` — SQLite schema (the goal graph, skills, profile, etc.)
- `build_plans/agent-design.md` and `agentic-workflows.md` — the 7 agents and their LangGraph state machines
- `build_plans/build-plan.md` — phased build order and planned project tree
- `build_plans/tech-stack.md` — every stack decision with rationale

## Architectural rules (do not violate)
- **All data flows through the FastAPI backend.** No direct frontend-to-DB or agent-to-DB access.
- **Memory is append-only and versioned.** Never delete or rewrite history. Schema changes go through agent-proposed, user-approved migrations.
- **Build in phase order:** Phase 0 (Discovery) → Phase 1 (Daily System) → Phase 2 (Intelligence). Do not build Phase 2 features or enable Phase 2 env vars early.

## Environment
Copy `.env.example` to `.env` and fill in. Required for Phase 0: `GEMINI_API_KEY`, `GROQ_API_KEY`, `TAVILY_API_KEY`. SQLite DB at `data/career_os.db` (gitignored). Default timezone is `Asia/Kolkata`. Do not commit `.env`.

## Tooling — none yet
There is no installed lint, formatter, typechecker, or test framework. Do not run `ruff`, `eslint`, `pytest`, `npm test`, etc. — they will fail. Planned: Python `ruff`, TypeScript `eslint + prettier`. When writing the first code, set up the matching tooling in the same change.

## Conventions to preserve
- **Timezone-aware scheduling.** The `.env.example` defines `DAY_BOUNDARY_HOUR`, `DAILY_BRIEF_TIME`, `EOD_REVIEW_TIME`, `WEEKLY_REVIEW_DAY`. Don't hardcode UTC.
- **Discovery Engine is multi-session** with checkpointed state. Use LangGraph persistence, not ad-hoc memory.
- **Human-in-the-loop approval** before any DB write from an agent.
- **Planned project tree** in `build_plans/build-plan.md` is aspirational, not real. Verify a path exists before importing from it.
