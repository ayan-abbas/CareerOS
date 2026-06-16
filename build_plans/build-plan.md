# Career OS — Build Plan

---

## Guiding principle

**Build the thing that understands you first.** Before tracking progress, the system must deeply understand WHO you are, WHAT you want, and WHY. The Discovery Engine is the foundation. Without it, every plan is built on shallow assumptions.

Second principle: **Build the thing that changes your behavior.** A fancy UI you spend weeks building but don't use daily is wasted effort. The daily coach that you open every morning is the product.

---

## Project Structure

```
career-os/
  api/
    main.py
    routers/
      goals.py
      progress.py
      planner.py
      daily.py
      discovery.py
      skills.py
      resources.py
      life_events.py
      accountability.py
      conflicts.py
      memory.py
      weekly_review.py
      settings.py
      status.py
    models/
      goal.py
      progress.py
      user_profile.py
      skill.py
      discovery.py
      career_path.py
      life_event.py
      resource.py
      accountability.py
      memory.py
      settings.py
      daily_task.py
    services/
      cascade_engine.py
      pace_calculator.py
      conflict_detector.py
      memory_governance.py
      search_strategy.py
      streak_calculator.py
      day_boundary.py
  agents/
    graphs/                        # LangGraph state graphs
      discovery_graph.py
      daily_coach_graph.py
      planner_graph.py
      reflection_graph.py
      conflict_resolver_graph.py
      market_intel_graph.py
      nightly_feed_graph.py
    states/                        # Pydantic state schemas per agent
      discovery_state.py
      daily_coach_state.py
      planner_state.py
      reflection_state.py
    tools/                         # Agent tools (DB reads, web search)
      db_tools.py
      tavily_tools.py
      profile_tools.py
  scheduler/
    jobs.py
  ui/                            # React PWA
    src/
      pages/
        Onboarding.tsx
        Dashboard.tsx
        DailyCheckin.tsx
        GoalTree.tsx
        SkillInventory.tsx
        Resources.tsx
        LifeEvents.tsx
        WeeklyReview.tsx
        PartnerDashboard.tsx
        Settings.tsx
        About.tsx
      components/
        ...
  data/
    career_os.db
  alembic/                       # Developer schema migrations
    versions/
  .env
  requirements.txt
  Dockerfile
  docker-compose.yml
```

---

## Effort Summary

| Phase | Steps | Estimated Dev Hours | Your Time |
|-------|-------|-------------------|-----------|
| Phase 0 — Discovery & Data Foundation | 0.1–0.6 | 20–28 hours | 1–2 hours |
| Phase 1 — Daily System | 1.1–1.8 | 29–40 hours | Ongoing daily use |
| Phase 2 — Intelligence & Reach | 2.1–2.8 | 29–42 hours | — |
| **Total** | **22 steps** | **~78–110 hours** | — |

---

## Phase 0 — Discovery Engine & Data Foundation

**Goal:** The system deeply understands you and helps you create a validated career plan. All memory infrastructure is in place.

**Definition of done:** You've gone through full discovery, explored career paths with real market data, selected a path, and have a cascade that you believe in — not because an AI told you to, but because the AI helped you think it through.

---

### Step 0.1: Extended data model + memory governance
*Estimated effort: 3–4 hours*

- Set up FastAPI project structure
- Create SQLite database with WAL mode
- Implement ALL tables (see `data-model.md`):
  - Core: `goals`, `progress_events`, `pace_snapshots`, `daily_briefs`, `replan_history`
  - Profile: `user_profile`
  - Skills: `skill_inventory`, `skill_assessments`, `goal_skills`
  - Discovery: `discovery_sessions`, `career_paths`
  - Life context: `life_events`, `timeline_adjustments`
  - Daily: `daily_checkins`
  - Resources: `resources`, `resource_progress_log`
  - Market: `market_snapshots`
  - Accountability: `accountability_partners`
  - Governance: `memory_changelog`, `schema_migrations`, `goal_conflicts`
- Implement the `memory_changelog` trigger — every write to profile/skills/goals auto-logs to changelog
- Implement the `schema_migrations` approval flow (propose → approve → apply → log)
- CRUD endpoints for all tables
- Basic unit tests for changelog and governance

**Validation:** Can you insert a skill, update it, and see both old and new values in `memory_changelog`? Can you propose a schema migration and approve it?

---

### Step 0.2: Discovery Engine — conversation core
*Estimated effort: 6–8 hours*

- Implement Discovery Engine agent using Gemini 2.5 Flash with function calling
- Build multi-turn conversation manager with session persistence
- Implement the 7-dimension question framework:
  1. Vision & Aspirations
  2. Current Skills (deep dive, per-skill probing)
  3. Skills You Lack (gap identification)
  4. Personality & Work Style
  5. Constraints & Life Context
  6. Ambition & Risk Calibration
  7. Market & Domain Exploration (web-augmented)
- Profile builder that updates `user_profile` incrementally after each answer
- Skill inventory builder that populates both `have` and `gap` skills
- Stage tracking + pause/resume capability
- Conversation log storage in `discovery_sessions`

**Validation:** Can you have a 30-minute multi-turn conversation where the agent asks deep follow-ups, probes vague answers, and incrementally builds a rich user profile? Can you close the app and resume exactly where you left off?

---

### Step 0.3: Web search integration (Tavily MCP)
*Estimated effort: 4–6 hours*

- Integrate Tavily MCP tools as Discovery Engine agent tools:
  - `tavily_search` — broad web search
  - `tavily_extract` — extract from specific URL
  - `tavily_crawl` — crawl a website
  - `tavily_map` — sitemap
- Build search strategy layer:
  - Job posting search by role + location
  - Salary data search
  - Career transition stories
  - Industry trend analysis
  - Company intelligence
  - Learning resource discovery
- Market snapshot storage in `market_snapshots`
- Result synthesis: turn raw search results into actionable insights within conversation
- Skill demand updating: search results feed into `skill_inventory.market_demand`

**Validation:** During a discovery conversation, does the agent proactively search for "AI Researcher roles in [your city]" when you mention your target role? Does it share meaningful findings and adjust its questions based on market data?

---

### Step 0.4: Career path exploration engine
*Estimated effort: 3–4 hours*

- Path generation: from profile + skills + market data → propose 2-3 career paths
- Path comparison matrix: timeline, risk, demand, salary, skill overlap, pros/cons
- Skill gap analysis per path: what's missing for each path
- Shared foundations detection: which skills apply to multiple paths
- Path selection flow: user commits → cascade generation triggered
- Store in `career_paths` table (explored paths preserved even if rejected)

**Validation:** After discovery, does the agent propose 2-3 distinct paths with real market evidence? Can you compare them? Does selecting a path feel like an informed decision?

---

### Step 0.5: Cascade engine + Planner Agent
*Estimated effort: 3–4 hours*

- Implement cascade engine (pure Python):
  - Weighted progress propagation (bottom-up)
  - Pace delta computation
  - **Life event adjustment** (reduce expected_progress during reduced capacity periods)
  - **Skill dependency validation** (check prerequisite skills before scheduling dependent goals)
  - **Flexible horizons** (support custom duration, not just fixed 2yr/1yr/etc.)
- Implement Planner Agent using Gemini 2.5 Flash:
  - Receives full user profile, skills, career path, market data, constraints
  - Builds cascade with skill-linked goals
  - Recommends horizon adjustments
  - Recommends learning resources based on learning style
  - Proposes → user reviews → confirms → writes to DB
- Implement conflict detection trigger after cascade changes

**Validation:** Run the full pipeline: discovery → path selection → cascade generation. Is the resulting plan deeply personalized to your profile? Does it sequence skills correctly? Does it recommend resources that match your learning style?

---

### Step 0.6: Run your own discovery
*Estimated effort: 1–2 hours of YOUR time*

- Go through the full onboarding flow
- Let the agent ask you everything
- Review market research findings
- Explore and compare career paths
- Select a path, review the generated cascade
- Validate against your actual intuition — does this plan feel right?

**Validation:** Do you feel the system understands you better than any tool you've used before? Does the plan reflect your real situation, not just a generic career template?

---

### Phase 0 complete checkpoint

- [ ] User profile is deeply populated (not just name and goal)
- [ ] Skills are tracked: what you have AND what you lack
- [ ] At least 2 career paths were explored with real market data
- [ ] The cascade is skill-sequenced and timeline-realistic
- [ ] Memory changelog captures every data change
- [ ] Conversation logs are preserved and resumable

---

## Phase 1 — The Daily System

**Goal:** A working daily coaching loop that changes your behavior. Runs on your laptop.

**Definition of done:** You use it every day. The coach asks what you did and what you didn't do. The feedback actually influences what you do next.

**Prerequisites:** Phase 0 is complete. You have a validated cascade.

---

### Step 1.1: Daily Coach Agent
*Estimated effort: 4–5 hours*

- Implement Daily Coach (Groq llama-3.3-70b) in **coach mode**:
  - Morning brief: 3 tasks considering life events, skills, resources
  - Post-update: gap analysis (what you DIDN'T do), probing questions
  - Improvement recommendations (specific, not motivational)
  - Skill observations from daily work
  - Life event awareness (adjusts recommendations)
- `GET /daily/brief` endpoint
- `POST /daily/checkin` endpoint (logs what was done AND what was missed)
- End-of-day review flow (coach asks about skipped tasks)
- APScheduler: morning brief, end-of-day prompt

**Validation:** Log a progress event. Does the coach ask you why you skipped task 2? Does it detect patterns ("3rd time this week")? Does it give specific improvement advice? Does it adjust for a life event?

---

### Step 1.2: Life events + timeline adjustment
*Estimated effort: 2–3 hours*

- `POST /life-events` endpoint with full impact model
- Cascade engine integration: adjust expected_progress during events
- Side effect tracking: accelerated vs decelerated skills
- Timeline adjustment logging + user approval flow
- Planner trigger for significant life events

**Validation:** Log "hectic work week" as a life event. Does the system reduce tomorrow's task load? Does it acknowledge that your dev skills are improving? Does it NOT penalize your pace for reduced study time?

---

### Step 1.3: Resource tracking
*Estimated effort: 2–3 hours*

- `POST /resources` endpoint (add courses, books, papers, etc.)
- `PATCH /resources/{id}/progress` endpoint (log chapters/lectures completed)
- `resource_progress_log` append-only tracking
- Daily Coach integration: "Continue from Chapter 5, Section 3 of fast.ai"
- Agent recommendations: suggest resources based on skill gaps + learning style

**Validation:** Add a course (e.g., fast.ai). Log progress (completed lectures 1-4). Does the morning brief reference "Continue from lecture 5"? When you add a new skill gap, does the agent suggest specific resources?

---

### Step 1.4: Conflict Resolver
*Estimated effort: 2–3 hours*

- Implement Conflict Resolver agent (Groq)
- Time overcommit detection
- Skill dependency violation detection
- Deadline feasibility check
- Resolution suggestions with alternatives
- `GET /conflicts` and `POST /conflicts/{id}/resolve` endpoints
- Integration: runs after every replan + weekly scan

**Validation:** Create a situation with conflicting goals (more hours needed than available). Does the system flag it? Is the suggested resolution reasonable?

---

### Step 1.5: Reflection Agent + weekly review
*Estimated effort: 2–3 hours*

- Implement Reflection Agent (Gemini Flash) with enriched context (daily_checkins, life events, skill observations)
- Weekly review form (5 questions)
- APScheduler: Sunday 8pm prompt

**Validation:** Complete a full weekly review after 7 days of use. Does the agent's assessment match your experience? Does it surface patterns from daily check-ins?

---

### Step 1.6: Skill Gap Scanner (moved from Phase 2)
*Estimated effort: 2–3 hours*

The skill gap scan is cheap to build once you have the skill inventory and Tavily. No reason to wait for Phase 2.

- Builds on Tavily infra from Phase 0
- On-demand scan: search job postings for your target role
- Extract skill requirements from postings
- Compare against `skill_inventory` — flag gaps
- Auto-create `gap` entries in `skill_inventory` with `market_demand` data
- Surface results in UI: "These 3 skills appear in 80% of AI Researcher postings but you don't have them"

**Validation:** Run a scan for your target role. Does it find skills you hadn't thought of? Are the market demand assessments reasonable?

---

### Step 1.7: Minimal UI (React PWA)
*Estimated effort: 12–16 hours*

See `frontend-design.md` for complete screen-by-screen specification.

**React + Vite + Tailwind + shadcn/ui, configured as a PWA** so it works on mobile browsers like a native app.

Core screens (13 total):
1. **Onboarding / Discovery chat** with progress indicator (Step X/7)
2. **Daily dashboard** ("Today") — 3 tasks, pace summary, flags, life events
3. **Daily check-in** — log done/skipped, coach Q&A, improvement recommendations
4. **Goal tree** — expandable tree with progress bars, pace colors, skill tags
5. **Goal detail** — pace trend, skills, resources, children, edit/pause/replan
6. **Skill inventory** — dual view: "Skills I Have" + "Skills I Need" (gaps)
7. **Resource tracker** — courses/books/papers with unit-level progress
8. **Life events manager** — active, upcoming, past, impact visualization
9. **Weekly review** — 5 questions + reflection agent output + suggested changes
10. **Accountability partner dashboard** (read-only, token-based)
11. **Partner management** — add/edit/revoke, set permissions
12. **Settings** — schedule, theme, coach intensity, data export, integrations
13. **About / How to Use** — self-documenting explanation of every concept

**Validation:** Can you complete your entire daily interaction — read brief, do work, log progress, answer coach questions, see feedback — in under 3 minutes on your phone?

---

### Step 1.8: Accountability partner view
*Estimated effort: 3–4 hours*

- `POST /partners` — add partner, set granular permissions
- `GET /share/{token}` — read-only dashboard endpoint
- UI: Partner management screen (add/edit/revoke)
- UI: Partner dashboard (clean, read-only, permission-filtered)
- Token generation + validation

**Validation:** Add a friend as a partner with "goal tree + progress only" permissions. Share the link. Can they see your goals and progress but NOT your daily tasks or skills?

---

### Phase 1 complete checkpoint

- [ ] Do I open the app every morning?
- [ ] Does the daily coach ask what I DIDN'T do and probe why?
- [ ] Do life events correctly adjust my pace expectations?
- [ ] Can I track progress within learning resources?
- [ ] Does the system detect goal conflicts?
- [ ] Have I run at least one skill gap scan against the market?
- [ ] Have I completed at least one weekly review?
- [ ] Does the app work on my phone?
- [ ] Is one accountability partner seeing my progress?
- [ ] Can a new user understand the About page without external help?

If all yes: Phase 1 is done. Use it for 2–4 weeks. Let gaps reveal themselves through use.

---

## Phase 2 — Intelligence and Reach

**Goal:** Make the system proactive and connected to the outside world.

**Prerequisites:** Phase 1 is stable and you use it daily. You have a VPS set up.

---

### Step 2.1: VPS deployment
*Estimated effort: 2–3 hours*

- Dockerize the FastAPI app
- `docker-compose.yml` (app + optional n8n)
- Deploy to any VPS provider (Hetzner, DigitalOcean, Linode, AWS Lightsail, etc.)
- All config from env vars — provider-agnostic
- Verify all Phase 0 + 1 features work on VPS
- Set up HTTPS (Let's Encrypt / Caddy)

---

### Step 2.2: Telegram bot
*Estimated effort: 3–4 hours*

- Morning brief pushed to Telegram
- Reply with progress: `/log 70 on_track`
- Coach mode over Telegram (gap analysis Q&A)
- Discovery mode over Telegram (if desired)
- Life event logging: `/event travel 5 days`
- Resource progress: `/reading fastai lecture 5`
- Weekly review prompt

---

### Step 2.3: Market Intelligence Agent (now incremental — gap scan already in Phase 1)
*Estimated effort: 2–3 hours*

- Builds on Tavily infra from Phase 0 + skill gap scanner from Phase 1
- Monthly automated scan: job postings, salary trends, emerging skills
- Comparison with last month's `market_snapshots` (trend detection)
- Automated report: "What changed in the market since last month"
- Surface in UI as a monthly market brief

---

### Step 2.4: Nightly feed agent (REVISED — now uses Tavily + RSS)
*Estimated effort: 4–6 hours*

- Tier 1: RSS feed subscriptions (`feedparser`) — ArXiv, HuggingFace, lab blogs
- Tier 2: Tavily weekly source discovery — trending repos, blog posts, tutorials
- Relevance scoring against goal graph + skill inventory (including gaps)
- Skill gap flagging: "This paper uses JAX — that's in your gap list"
- Personalized brief generation
- Delivery: Telegram or saved to feed file
- New high-quality sources auto-promoted to RSS subscriptions

---

### Step 2.5: Obsidian Knowledge Synthesis (Karpathy LLM Wiki pattern)
*Estimated effort: 4–6 hours*

NOT a simple data dump. A **Synthesis Agent** that reads raw data from SQLite and builds interconnected, human-readable wiki pages in your Obsidian vault. See detailed explanation in this document's appendix.

- Synthesis Agent (Groq or Gemini Flash, runs weekly or on-demand)
- Reads: `daily_checkins`, `progress_events`, `skill_assessments`, `discovery_sessions`, `market_snapshots`
- Writes structured pages, NOT raw logs:
  - `Goals/ML-Foundations.md` — synthesized progress narrative, blockers, breakthroughs
  - `Skills/PyTorch.md` — skill journey, assessment history, linked resources, market context
  - `Patterns/Morning-Focus.md` — "You consistently perform better before 11am" (extracted from 6 weeks of data)
  - `Blockers/Work-Emergencies.md` — "Work emergencies displaced study 12 times in 6 weeks"
  - `Resources/FastAI-Notes.md` — your takeaways from the course, linked to skill development
  - `Market/AI-Researcher-Jun-2026.md` — synthesized market research snapshot
- Incremental updates: only processes data since last sync (tracked via timestamp)
- Cross-links everything with `[[wikilinks]]`
- The vault becomes a searchable, interlinked knowledge base of your career journey

---

### Step 2.6: Terminal TUI (Textual)
*Estimated effort: 4–5 hours*

Full interactive terminal UI using Python's Textual framework. Not a simple CLI — a real dashboard with mouse support, scrolling, interactive widgets.

- Main dashboard (pace summary, today's tasks, flags)
- Quick log (interactive form: done/skipped, progress slider, notes)
- Goal tree (expandable, navigable with arrow keys)
- Skill view (have/gap tabs)
- CLI quick commands for scripting (`career log`, `career today`, `career skills --gaps`)

See `frontend-design.md` for full TUI screen designs.

**Validation:** Can you log progress, view your goal tree, and check skill gaps entirely from the terminal?

---

### Step 2.7: Notion sync
*Estimated effort: 2–3 hours*

- Weekly sync to Notion database
- Timeline view of cascading goals
- Monthly review auto-generated pages

---

### Step 2.8: Galaxy UI
*Estimated effort: 8–12 hours*

Now you build the fancy visualization. By this point you know exactly what data matters.

- D3.js or React Flow spatial goal explorer
- Skill dependency graph visualization
- Resource progress integrated into goal nodes
- Life event timeline overlay
- Accountability partner view themes

## Phase 3 — Multi-user (if it gets there)

Not planned in detail yet. Key changes:
- Migrate SQLite → PostgreSQL
- Add auth (FastAPI-Users or Auth0)
- Multi-tenancy in all tables (add `user_id` foreign key)
- Replace file-based Obsidian sync with user-specific vault paths

---

## Time estimates summary (v2)

| Step | Phase | Effort |
|------|-------|--------|
| 0.1 Scaffold + data model + governance | 0 | 3–4h |
| 0.2 Discovery Engine — conversation core | 0 | 6–8h |
| 0.3 Tavily web search integration | 0 | 4–6h |
| 0.4 Career path exploration engine | 0 | 3–4h |
| 0.5 Cascade engine + Planner Agent | 0 | 3–4h |
| 0.6 Run your own discovery (your time) | 0 | 1–2h |
| **Phase 0 total** | | **~20–28h** |
| 1.1 Daily Coach Agent | 1 | 4–5h |
| 1.2 Life Events + Timeline adjustment | 1 | 2–3h |
| 1.3 Resource tracking | 1 | 2–3h |
| 1.4 Conflict Resolver Agent | 1 | 2–3h |
| 1.5 Reflection Agent + weekly review | 1 | 2–3h |
| 1.6 Skill Gap Scanner | 1 | 2–3h |
| 1.7 Minimal UI (React PWA, 13 screens) | 1 | 12–16h |
| 1.8 Accountability partner view | 1 | 3–4h |
| **Phase 1 total** | | **~29–40h** |
| 2.1 VPS deployment + auth | 2 | 2–3h |
| 2.2 Telegram bot | 2 | 3–4h |
| 2.3 Market Intelligence (monthly) | 2 | 2–3h |
| 2.4 Nightly feed (Tavily + RSS) | 2 | 4–6h |
| 2.5 Obsidian Knowledge Synthesis | 2 | 4–6h |
| 2.6 Terminal TUI (Textual) | 2 | 4–5h |
| 2.7 Notion sync | 2 | 2–3h |
| 2.8 Galaxy UI | 2 | 8–12h |
| **Phase 2 total** | | **~29–42h** |

---

## What not to build (yet)

These are good ideas that will dilute your focus in Phase 1:

- ActivityWatch integration — interesting but passive data isn't the bottleneck, consistent active logging is
- Graph RAG over Obsidian vault — powerful, but you need the vault to be mature first (Phase 2.5 gives you the vault)
- Multi-user auth — this is a personal system; don't add auth complexity until Phase 3
