# Career OS — Architecture

---

## System Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                            CAREER OS v2                                │
│                                                                        │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                     INTERACTION SURFACES                         │  │
│  │  Web UI (React PWA — mobile + desktop)  ·  Telegram  ·  CLI    │  │
│  │  Accountability Partner View (read-only, per-partner perms)     │  │
│  └────────────────────────────────┬─────────────────────────────────┘  │
│                                   │                                    │
│                                   ▼                                    │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                       FastAPI Backend                            │  │
│  │  /discovery/*  /goals/*  /progress/*  /daily/*  /skills/*       │  │
│  │  /resources/*  /life-events/*  /accountability/*  /conflicts/*  │  │
│  └────────────────────────────────┬─────────────────────────────────┘  │
│                                   │                                    │
│         ┌─────────────────────────┼─────────────────────────┐         │
│         ▼                         ▼                         ▼         │
│  ┌─────────────────┐  ┌────────────────────┐  ┌────────────────────┐  │
│  │  DISCOVERY       │  │  PLANNING LAYER    │  │  EXECUTION LAYER   │  │
│  │  ENGINE          │  │                    │  │                    │  │
│  │                  │  │  Planner Agent     │  │  Daily Coach       │  │
│  │  Multi-turn      │  │  (replan/cascade)  │  │  (tasks + gaps +   │  │
│  │  conversation    │  │                    │  │   coaching +       │  │
│  │  + Web search    │  │  Conflict Resolver │  │   skill signals)   │  │
│  │  (Tavily MCP)    │  │  (detect + suggest)│  │                    │  │
│  │  + Profile       │  │                    │  │  Reflection Agent  │  │
│  │  builder         │  │  Horizon Adjuster  │  │  (weekly review)   │  │
│  │                  │  │  (stretch/compress) │  │                    │  │
│  └─────────┬────────┘  └─────────┬──────────┘  └──────────┬─────────┘  │
│            │                     │                         │           │
│            └─────────────────────┼─────────────────────────┘           │
│                                  ▼                                     │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                     DATA & MEMORY LAYER                          │  │
│  │                                                                  │  │
│  │  ┌───────────────┐  ┌──────────────┐  ┌────────────────────┐    │  │
│  │  │  Goal Graph   │  │  User Profile │  │  Skill Inventory  │    │  │
│  │  │  + Cascade    │  │  + Discovery  │  │  (have + gap +    │    │  │
│  │  │  Engine       │  │  Sessions     │  │   assessments)    │    │  │
│  │  └───────────────┘  └──────────────┘  └────────────────────┘    │  │
│  │                                                                  │  │
│  │  ┌───────────────┐  ┌──────────────┐  ┌────────────────────┐    │  │
│  │  │  Life Events  │  │  Resources   │  │  Market Snapshots  │    │  │
│  │  │  + Timeline   │  │  + Progress  │  │                    │    │  │
│  │  │  Adjustments  │  │  Logs        │  │                    │    │  │
│  │  └───────────────┘  └──────────────┘  └────────────────────┘    │  │
│  │                                                                  │  │
│  │  ┌───────────────┐  ┌──────────────┐  ┌────────────────────┐    │  │
│  │  │  Memory       │  │  Schema      │  │  Goal Conflicts    │    │  │
│  │  │  Changelog    │  │  Migrations  │  │                    │    │  │
│  │  │  (audit trail)│  │  (governed)  │  │                    │    │  │
│  │  └───────────────┘  └──────────────┘  └────────────────────┘    │  │
│  │                                                                  │  │
│  │  ┌───────────────────────────────────────────────────────────┐   │  │
│  │  │  Accountability Partners (per-partner permission views)   │   │  │
│  │  └───────────────────────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                  │                                     │
│                                  ▼                                     │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                  INTELLIGENCE LAYER (Phase 2)                    │  │
│  │  Market Intel Agent  ·  Nightly Feed Agent  ·  Skill Gap Scan   │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                        │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                  SECONDARY PLANES (Phase 2)                      │  │
│  │  Obsidian Vault  ·  Notion Sync  ·  Telegram Bot                │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Component Descriptions

### FastAPI Backend
The central hub. All reads and writes go through here. Exposes a clean REST API so every secondary integration (Obsidian sync, Notion sync, Hermes skill, Telegram bot) just calls endpoints.

Key endpoint groups:
- **Discovery:** `POST /discovery/start`, `POST /discovery/message`, `GET /discovery/state`, `POST /discovery/resume`
- **Goals:** `GET /goals/tree`, `POST /goals`, `PATCH /goals/{id}`, `GET /goals/{id}/pace`
- **Progress:** `POST /progress/event`, `GET /progress/history`
- **Daily:** `GET /daily/brief`, `POST /daily/checkin`, `GET /daily/review`, `GET /daily/tasks/{date}`, `POST /daily/feedback`
- **Skills:** `GET /skills`, `POST /skills`, `GET /skills/gaps`, `PATCH /skills/{id}/assess`, `POST /skills/gap-scan`
- **Resources:** `GET /resources`, `POST /resources`, `PATCH /resources/{id}/progress`
- **Life Events:** `GET /life-events`, `POST /life-events`, `PATCH /life-events/{id}`
- **Weekly Review:** `POST /weekly-review`, `GET /weekly-review/reflection`, `GET /weekly-review/history`
- **Accountability:** `GET /share/{token}`, `GET /partners`, `POST /partners`, `PATCH /partners/{id}/permissions`, `DELETE /partners/{id}`
- **Settings:** `GET /settings`, `PATCH /settings`
- **Conflicts:** `GET /conflicts`, `POST /conflicts/{id}/resolve`
- **Planner:** `POST /planner/replan`, `POST /planner/replan/{goal_id}`, `GET /planner/horizon-recommendations`
- **Status:** `GET /status` (returns system state: onboarding needed, current phase, streak count)
- **Memory:** `GET /memory/changelog`, `GET /memory/migrations`, `POST /memory/migrations/{id}/approve`

### SQLite Database
The operational source of truth. **Append-only by default.** Core tables: `goals`, `progress_events`, `user_profile`, `skill_inventory`, `skill_assessments`, `discovery_sessions`, `career_paths`, `life_events`, `resources`, `daily_checkins`, `accountability_partners`, `memory_changelog`, `schema_migrations`, `goal_conflicts`, `timeline_adjustments`, `market_snapshots`, `goal_skills`, `resource_progress_log`, `pace_snapshots`, `daily_briefs`, `replan_history`.

See `data-model.md` for full schema.

### Cascade Engine
A pure Python module (no LLM). Now enhanced with:
- **Life event awareness:** Adjusts `expected_progress` when life events reduce capacity
- **Skill dependency checking:** Validates that prerequisite skills are being developed before dependent goals
- **Conflict detection trigger:** After every cascade recompute, checks for time/priority/dependency conflicts
- **Horizon flexibility:** Supports custom horizon durations, not just fixed 2yr/1yr/6mo/etc.

### Discovery Engine (NEW)
The multi-turn conversational agent that helps you go from vague intentions to a concrete, validated career plan. Uses Gemini 2.5 Flash with Tavily MCP tools for web search. Stores all conversation state in `discovery_sessions`, updates `user_profile` and `skill_inventory` incrementally. See `agent-design.md` for full design.

### Daily Coach (REVISED — was Daily Feedback Agent)
Now operates in **coach mode**: generates tasks, analyzes gaps (what you didn't do), asks probing questions, gives improvement recommendations, observes skill development signals, and adjusts for active life events. See `agent-design.md` for full design.

### Memory Governance Layer (NEW)
Ensures all data changes are:
1. **Logged:** Every mutation to profile/skills/goals recorded in `memory_changelog`
2. **Additive:** Default workflow never deletes data — old values preserved alongside new
3. **Evolvable:** Agents can propose new tables/columns via `schema_migrations` (user approves)
4. **Reversible:** Every schema migration has a rollback SQL

### Conflict Resolver (NEW)
Runs after cascade changes and weekly. Detects time overcommitment, skill dependency violations, priority clashes, and impossible deadlines. Flags conflicts and suggests resolutions. User decides.

### Accountability Layer (NEW)
Generates shareable links with per-partner granular permissions. Partners see a read-only dashboard showing only what you've allowed (goal tree, progress, pace, daily tasks, skills, etc.). No login required — token-based access.

### APScheduler
Runs inside the FastAPI process. Handles:
- Morning daily brief (configurable time)
- End-of-day review prompt (if no check-in logged)
- Weekly review trigger (Sunday evening)
- Monthly replan suggestion
- Weekly conflict scan
- Monthly market intelligence scan

---

## Data Flow — Daily Progress Update (REVISED)

```
User opens app / Telegram bot
        │
        ▼
Morning: Daily Coach generates 3 tasks (considering life events, skills, resources)
        │
        ▼
User does work during the day
        │
        ▼
End of day: User logs what they DID
        │
        ▼
POST /daily/checkin
        │
        ├── System computes what was NOT done (planned tasks - completed tasks)
        │
        ▼
Daily Coach enters COACH MODE:
  → "You completed tasks 1 and 3. You didn't work on task 2 (PyTorch). Why?"
  → User responds
  → Coach analyzes: pattern detection, improvement recommendations
  → Coach observes: skill signals from today's work
  → Coach adjusts: life event context (if traveling, hectic work, etc.)
        │
        ▼
POST /progress/event (for each goal updated)
        │
        ▼
Cascade Engine recomputes:
  → Pace deltas (adjusted for active life events)
  → Skill dependency check
  → Conflict detection trigger
        │
        ▼
Response: diagnosis + recommendations + skill observations + updated tomorrow brief
        │
        ▼
All interactions logged to daily_checkins (append-only)
All profile/skill changes logged to memory_changelog
```

---

## Data Flow — Discovery / Onboarding

```
User opens app for the first time (or enters re-discovery mode)
        │
        ▼
POST /discovery/start
        │
        ▼
Discovery Engine starts multi-turn conversation:
  Stage 1: Aspirations → updates user_profile
  Stage 2: Skills audit → populates skill_inventory (have + gap)
  Stage 3: Life context → populates life_events, constraints
  Stage 4: Market research → Tavily web search → saves market_snapshots
  Stage 5: Path exploration → proposes 2-3 career_paths
  Stage 6: Path selection → user commits to a path
  Stage 7: Cascade generation → Planner Agent builds cascade
        │
        ▼
Each stage: POST /discovery/message (user's response)
        → Agent processes, asks follow-up, updates data
        → Conversation logged to discovery_sessions
        → All data changes logged to memory_changelog
        │
        ▼
User can pause at any stage → state saved
User returns → POST /discovery/resume → picks up where left off
        │
        ▼
Final: Goals written to DB, resources saved, skill sequence established
```

---

## Data Flow — Life Event Handling

```
User logs a life event (or agent detects pattern and suggests one)
        │
        ▼
POST /life-events
  { type: "hectic_work", impact: "reduced_capacity",
    capacity_during: 0.4,
    accelerated_skills: ["debugging", "system_design"],
    decelerated_skills: ["ml_theory", "paper_reading"] }
        │
        ▼
Cascade Engine adjusts expected_progress for affected goals
  → Does NOT mark user as "behind" for the impacted period
  → DOES note accelerated skills in relevant skill assessments
        │
        ▼
Daily Coach adapts next brief:
  → Reduces task load proportionally
  → Shifts focus to what's possible (reading on plane, not coding)
  → Acknowledges side benefits ("Your work sprint is building system design skills")
        │
        ▼
Timeline adjustments logged to timeline_adjustments (append-only)
Planner may recommend horizon stretching if event is significant
```

---

## Data Flow — Planner Agent (Replan) — REVISED

```
User requests replan (or monthly trigger, or life event, or conflict detected)
        │
        ▼
GET full context:
  → user_profile (aspirations, style, constraints)
  → skill_inventory (have, gap, learning, with levels)
  → selected career_path
  → current goal tree + pace deltas
  → active life_events
  → recent market_snapshots
  → resource progress
        │
        ▼
Planner Agent reasons over full context
  → Builds cascade with skill-linked goals
  → Recommends horizon adjustments (stretch/compress) with reasoning
  → Recommends learning resources based on user's learning style
  → Flags potential conflicts
        │
        ▼
Conflict Resolver checks proposed cascade
  → Flags time overcommits, dependency violations, impossible deadlines
  → Suggests resolutions
        │
        ▼
User reviews:
  → Proposed cascade
  → Horizon adjustments
  → Conflict resolutions
  → Resource recommendations
        │
        ▼
User confirms → bulk write to goals, goal_skills, resources, timeline_adjustments
All changes logged to replan_history + memory_changelog
```

---

## Data Flow — Accountability Partner View

```
Partner clicks shareable link: /share/{access_token}
        │
        ▼
Backend validates token → loads partner permissions
        │
        ▼
Generates read-only dashboard with ONLY permitted data:
  → Goal tree (filtered to max_horizon_depth)
  → Progress percentages (if can_see_progress)
  → Pace indicators (if can_see_pace)
  → Daily tasks (if can_see_daily_tasks)
  → Skills (if can_see_skills)
  → Resources (if can_see_resources)
        │
        ▼
No login required. No write access. Token = access.
Partner sees a clean, read-only progress dashboard.
```

---

## Integration Seam (How Phase 2 plugs in)

Every Phase 2 feature integrates through the same REST API. No changes to core code needed.

| Phase 2 Feature | Integration method |
|---|---|
| Telegram bot | Calls `/daily/brief`, `POST /daily/checkin`, `/discovery/message` |
| Nightly feed agent | Reads `/goals/tree` + `/skills` to score relevance of feed items |
| Obsidian sync | Reads `/goals/tree` + `/skills`, writes `.md` files to vault folder |
| Notion sync | Reads `/goals/tree`, writes summaries via Notion API |
| ActivityWatch | POSTs passive progress events based on tracked time |
| Accountability partner | `GET /share/{token}` — read-only filtered view |

---

## Deployment

**Phase 1:** Laptop only. `uvicorn main:app --reload`. SQLite file in project root.

**Phase 2:** Any cheap VPS (Hetzner, DigitalOcean, Linode, AWS Lightsail — ~₹300-500/month). Docker Compose. Same codebase, env var swap.

Migration requirement: All config (DB path, API keys, host) must come from environment variables from day one. No hardcoded `localhost`. SQLite file path from `DATABASE_URL` env var.
