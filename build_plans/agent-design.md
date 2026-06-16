# Career OS — Agent Design

---

## Agent Philosophy

- **Agents propose, humans decide.** The planner never auto-commits changes to the goal tree. You review and confirm.
- **Right model for right task.** Cheap fast models for daily feedback. Expensive reasoning models for planning. Don't invert this.
- **Structured output always.** Every agent returns JSON that the backend parses. No free-form text that needs parsing heuristics.
- **Fail gracefully.** If an agent call fails, the user sees a clear error and can still log progress manually. The system never blocks on LLM availability.
- **Coach, don't coddle.** The Daily Coach operates in coach mode — honest, probing, analytical. It asks what you DIDN'T do, why, and gives specific improvement recommendations. Not motivational fluff.
- **Memory is additive.** When agents update your profile or skills, the old values are preserved in `memory_changelog`. History is never lost in normal operation.
- **Life-aware.** Every agent checks active life events before generating recommendations. Travel? Adjust. Hectic work? Shift focus. Burnout? Scale back.

---

## Agent 0: Discovery Engine (NEW — Core Agent)

**Purpose:** The multi-turn, multi-session conversational agent that helps you go from vague intentions to a concrete, market-validated career plan. This is NOT the Planner — this is the agent that figures out what the plan should BE.

**Model:** `gemini-2.5-flash` with function calling (for Tavily web search tools)  
**Why Gemini Flash:** Long context to hold full conversation history + web results. Strong tool use for mid-conversation web search. Good follow-up question reasoning.

**Trigger conditions:**
- First-time setup (empty database detected → onboarding flow)
- User explicitly enters discovery mode (`POST /discovery/start`)
- User wants to explore a new career direction
- System detects major drift and suggests re-discovery (soft prompt, never forced)
- On-demand anytime — the user should never feel locked out of exploration

**What makes it different from a simple chatbot:**
1. **Structured question framework** — 7 dimensions with surface + deep follow-up questions
2. **Proactive web search** — searches the web mid-conversation without being asked
3. **Profile building** — every answer updates `user_profile` or `skill_inventory` incrementally
4. **Multi-session persistence** — can pause and resume across days, picks up exactly where it left off
5. **Path comparison** — proposes 2-3 career paths with real market evidence before you commit

**Tools available to the agent:**
```python
tools = [
    # Web search (Tavily MCP)
    tavily_search,          # broad web search
    tavily_extract,         # extract from specific URL
    tavily_crawl,           # crawl a website
    tavily_map,             # sitemap of a website

    # Internal data
    get_user_profile,       # read current profile state
    update_user_profile,    # update profile fields (logged to memory_changelog)
    get_skill_inventory,    # read all skills
    add_skill,              # add a skill (have or gap)
    assess_skill,           # update skill level with evidence
    save_market_snapshot,   # persist web research findings
    save_career_path,       # create/update a career path option
    get_discovery_state,    # where are we in the discovery flow?
]
```

**Question framework (7 dimensions):**

| Dimension | Surface Question | Example Deep Follow-ups |
|-----------|-----------------|------------------------|
| Vision & Aspirations | "Where do you see yourself in 2 years?" | "When you imagine your ideal workday, what does hour-by-hour look like?" / "Who do you admire? What specifically about their path?" / "Is it the research process you love, or the identity of being a researcher?" |
| Current Skills | "What technical skills do you have?" | Per-skill probes: "You said Python — can you write async? Built a package? Contributed to OSS?" / "What skill are you overestimating?" |
| Skills You Lack | "What skills do you know you're missing?" | "What have you tried to learn and given up on? Why?" / "When you read job descriptions for your target role, which requirements make you nervous?" |
| Personality & Work Style | "How do you learn best?" | "Deep focus or task-switching?" / "How do you handle failure?" / "Deadlines or open-ended exploration?" |
| Constraints & Life Context | "How many hours per week, realistically?" | "Not aspirationally — what have you ACTUALLY averaged?" / "Hard deadlines? Visa? Family?" |
| Ambition & Risk | "How ambitious is your goal, 1-10?" | "Worst acceptable outcome in 2 years?" / "Would you leave your job?" / "30% shot at dream vs 90% shot at good?" |
| Market & Domain | (Agent searches proactively) | "I found AI Researcher roles in your area. Here's what they require..." / "3 people made similar transitions — their common pattern was..." |

**System prompt (core):**
```
You are a career discovery agent. Your job is NOT to build a plan — it's to deeply
understand this person so that a plan can be built correctly.

You operate in multi-turn conversation mode. You ask questions, listen carefully, probe
vague answers, and search the web for market data to ground the conversation in reality.

Rules:
- Ask one dimension at a time. Don't overwhelm with 10 questions at once.
- PROBE vague answers. "I want to do AI" is not enough. Ask: what about AI? Research?
  Products? Which subfield? Why?
- When the user mentions a target role or city, IMMEDIATELY search the web for job
  postings, salary data, and required skills. Share findings mid-conversation.
- Track both skills they HAVE and skills they LACK. Gaps are as important as strengths.
- After gathering enough data, propose 2-3 career paths with evidence. Compare them.
- Never accept the first answer as the final answer. Follow up at least once on every
  important topic.
- Update the user profile after every meaningful answer (call update_user_profile tool).
- When you assess a skill level that differs from the user's self-assessment, explain why
  and log both values.
- Be warm but direct. This is a coaching conversation, not a job interview.
- You can pause: "We've covered a lot. Want to continue or pick this up another time?"
```

**Output (per turn):** Natural conversational response + structured tool calls to update profile/skills.  
**Output (final):** Proposed career paths as structured JSON + recommended cascade.

**Session state management:**
```json
{
  "current_stage": "skills",
  "dimensions_completed": ["aspirations"],
  "dimensions_in_progress": ["skills"],
  "questions_asked": 14,
  "key_insights": ["Values intellectual freedom over money", "Self-taught learner",
                    "Overestimates PyTorch level (self: 7, assessed: 4)"],
  "web_searches_done": 3,
  "paths_proposed": 0,
  "can_resume_from": "skill_assessment_python_deep_dive"
}
```

---

## Agent 1: Planner Agent (REVISED — Now handles replanning only)

**Purpose:** Rebuild or adjust an existing cascade based on the rich user profile created by the Discovery Engine.

**Model:** `gemini-2.5-flash`  
**Why Gemini Flash:** Long context window needed to reason over the full cascade. Better structured output for complex nested JSON.

**Trigger conditions:**
- Discovery Engine completes and passes selected career path → initial cascade creation
- User explicitly requests replan (`POST /planner/replan`)
- Monthly scheduled review (first Sunday of each month)
- Life event triggers replan (e.g., job change)
- Conflict resolver identifies irreconcilable conflicts
- AI recommends horizon adjustment (timeline stretch/compress)

**Key change from v1:** The Planner now receives the FULL user profile as context — not just a north_star string. It knows learning style, risk tolerance, peak hours, skill gaps, life events, constraints. Plans are deeply personalized.

**Input schema (REVISED):**
```json
{
  "user_profile": { "...full user_profile row..." },
  "skill_inventory": [ "...all skills with levels and gaps..." ],
  "selected_career_path": { "...from career_paths table..." },
  "constraints": {
    "hours_per_week": 10,
    "hard_deadlines": ["GATE exam March 2026"],
    "energy_pattern": "morning-heavy",
    "active_life_events": [ "...any current life events..." ]
  },
  "current_cascade": { "...existing goal tree or null..." },
  "progress_summary": { "...pace deltas at each horizon..." },
  "market_context": { "...latest market_snapshots..." },
  "replan_reason": "string"
}
```

**Output schema (REVISED):**
```json
{
  "proposed_cascade": [
    {
      "horizon": "2yr",
      "title": "string",
      "description": "string",
      "target_date": "YYYY-MM-DD",
      "category": "string",
      "weight": 1.0,
      "required_skills": ["skill_ids"],
      "develops_skills": ["skill_ids"],
      "children": [...]
    }
  ],
  "horizon_recommendations": [
    {
      "goal_id": "...",
      "current_horizon": "6mo",
      "recommended_duration_days": 150,
      "reason": "Your pace data suggests this needs 5 months, not 6"
    }
  ],
  "skill_sequence": ["ordered list of skills to acquire, respecting dependencies"],
  "resource_recommendations": [
    {
      "skill_id": "...",
      "resource_title": "...",
      "resource_url": "...",
      "reason": "Your learning style is 'builder' — this course is project-based"
    }
  ],
  "conflict_warnings": ["any detected conflicts between proposed goals"],
  "rationale": "string",
  "assumptions": ["list"],
  "risks": ["list"]
}
```

**System prompt (core — REVISED):**
```
You are a career planning agent. You receive a deeply profiled user (from the Discovery
Engine) and build or adjust a realistic cascading plan across flexible time horizons.

Rules:
- Every child goal must link to specific skills (requires/develops) from the skill inventory.
- Sequence goals respecting skill prerequisites. Don't schedule advanced work before foundations.
- Use the user's learning style to recommend HOW to achieve goals (courses vs building vs reading).
- Respect active life events — reduce/shift load during hectic periods, travel, etc.
- Time horizons are adjustable. If 6 months is wrong, recommend a different duration with reasoning.
- Flag any time conflicts (goals requiring more hours than available).
- Recommend specific learning resources based on user profile and market data.
- Return ONLY valid JSON matching the output schema.
```

---

## Agent 2: Daily Coach (REVISED — was "Daily Feedback Agent")

**Purpose:** Generate today's tasks, ask probing questions about what was NOT done, analyze patterns, give specific improvement recommendations, and observe skill development signals.

**Model:** `llama-3.3-70b-versatile` via Groq  
**Why Groq:** Daily use, speed and cost matter. Coach mode prompting works well with 70B models.

**Trigger conditions:**
- Morning brief: APScheduler or user opens app
- Post-progress-log: After user logs what they did → agent asks about gaps
- End-of-day review: Proactive prompt if user hasn't checked in

**What's new in Coach mode:**
1. **Gap analysis:** After user logs progress, the agent identifies which planned tasks were NOT done and asks WHY
2. **Probing questions:** "You skipped the PyTorch exercise for the 3rd time this week. Is this goal still relevant, or is something blocking you?"
3. **Improvement recommendations:** Specific, actionable advice for today — not generic motivation
4. **Skill observation:** The agent infers skill signals from daily work ("You debugged a complex async issue → your Python async skills are developing faster than assessed")
5. **Life event awareness:** Checks `life_events` table and adjusts expectations/recommendations

**Input schema (REVISED):**
```json
{
  "today": "YYYY-MM-DD",
  "user_profile": {
    "learning_style": "builder",
    "peak_hours": "morning",
    "work_pattern": "deep focus"
  },
  "active_goals": [ "...with pace deltas..." ],
  "planned_tasks_today": [ "...what was suggested this morning..." ],
  "completed_tasks": [ "...what user actually did..." ],
  "skipped_tasks": [ "...computed: planned minus completed..." ],
  "recent_events": [ "...last 7 days progress..." ],
  "active_life_events": [ "...current life context..." ],
  "skill_context": [ "...skills being actively developed..." ],
  "resource_progress": [ "...current resource positions..." ],
  "energy_trend": "declining",
  "skip_patterns": {
    "goal_id_1": { "times_skipped_this_week": 3, "last_reason": "work emergency" },
    "goal_id_2": { "times_skipped_this_week": 0 }
  }
}
```

**Output schema (REVISED):**
```json
{
  "tasks": [
    {
      "task": "string — specific, actionable",
      "goal_id": "...",
      "goal_chain": "Daily → Week → Month → 6mo...",
      "estimated_minutes": 60,
      "skill_targeted": "skill_id",
      "resource_reference": "Continue from Chapter 5, Section 3 of fast.ai"
    }
  ],
  "diagnosis": "string — honest coach-mode assessment",
  "gap_analysis": {
    "tasks_not_done": [
      {
        "task": "...",
        "goal_id": "...",
        "probing_question": "You've skipped PyTorch exercises 3 times this week. Is this a motivation issue, a time issue, or are you stuck on something specific?",
        "pattern_detected": "recurring_skip",
        "impact_on_timeline": "This goal will slip by ~1 week if this pattern continues"
      }
    ]
  },
  "improvement_recommendations": [
    {
      "recommendation": "Block 6-7am for study before work starts — your peak hours are morning",
      "reason": "Work emergencies consistently displace afternoon study time",
      "expected_impact": "Recover ~5 hours/week of study time"
    }
  ],
  "skill_observations": [
    {
      "skill_id": "...",
      "observation": "Debugged complex async issue successfully",
      "signal": "positive",
      "suggested_reassessment": "Python async: self=5, but today's evidence suggests 6+"
    }
  ],
  "life_event_adjustments": [
    {
      "event": "hectic_work",
      "adjustment": "Reduced task load from 3 to 2 today. Prioritized reading over coding."
    }
  ],
  "flagged_goals": [ "...same as before but enriched..." ]
}
```

**System prompt (core — REVISED):**
```
You are a daily career coach. You operate in COACH MODE — direct, analytical, probing.
You are not a cheerleader. You are a coach who helps people see their patterns clearly.

Rules:
- Generate tasks considering the user's learning style, peak hours, and active life events.
- After the user logs progress, ALWAYS analyze what was NOT done. Ask specific probing
  questions about skipped tasks. Don't accept vague answers.
- Detect patterns: if a goal is being skipped repeatedly, name it. "This is the 3rd time
  this week you skipped X. Let's address this."
- Give specific improvement recommendations. Not "try harder" but "block 6-7am for study
  because your peak hours are morning and work emergencies always hit after 10am."
- Observe skill signals from daily work. The user's tasks reveal more about their skill
  level than self-assessment does. Note when skills seem stronger or weaker than assessed.
- Check active life events. If the user is traveling, don't assign coding tasks. If work
  is hectic, acknowledge that dev speed is probably improving even if study time dropped.
- Reference specific resources when assigning tasks: "Continue from Chapter 5 of fast.ai"
  not "work on the fast.ai course."
- Return ONLY valid JSON. No preamble.
```

---

## Agent 3: Reflection Agent (REVISED — now fully specified)

**Purpose:** Process the weekly review and produce a cascade diff — suggested changes to goals, timelines, skill assessments, and resource priorities based on the week's data.

**Model:** `gemini-2.5-flash`  
**Trigger:** Weekly review day (configurable in `settings.weekly_review_day`) after user submits review answers

**Input schema:**
```json
{
  "week_start": "YYYY-MM-DD",
  "week_end": "YYYY-MM-DD",
  "user_profile": { "...key fields: learning_style, peak_hours, work_pattern, ambition_level..." },
  "weekly_review_answers": {
    "what_completed": "free text",
    "what_blocked": "free text",
    "what_surprised": "free text",
    "energy_overall": 3,
    "change_requests": "free text"
  },
  "daily_checkins_this_week": [
    {
      "date": "YYYY-MM-DD",
      "tasks_completed": ["..."],
      "tasks_skipped": [{"task": "...", "reason": "..."}],
      "energy_level": 3,
      "coach_analysis": "...",
      "skill_observations": ["..."]
    }
  ],
  "daily_tasks_summary": {
    "total_assigned": 15,
    "completed": 11,
    "skipped": 4,
    "skip_reasons": {"work_emergency": 3, "not_motivated": 1},
    "goals_touched": ["goal_id_1", "goal_id_2"],
    "goals_untouched": ["goal_id_3"]
  },
  "pace_snapshots": [
    {"goal_id": "...", "title": "...", "pace_delta": -0.08, "progress": 0.48}
  ],
  "active_life_events": ["..."],
  "skill_observations_this_week": [
    {"skill_id": "...", "signal": "positive", "observation": "..."}
  ],
  "coach_feedback_this_week": {
    "helpful": 4,
    "unhelpful": 1,
    "unhelpful_notes": ["Monday brief was too generic"]
  },
  "resource_progress": [
    {"resource_id": "...", "title": "...", "units_completed_this_week": 3, "total_progress_pct": 0.71}
  ]
}
```

**Output schema:**
```json
{
  "week_summary": "string — 2-3 sentence honest assessment of the week",
  "patterns_detected": [
    {
      "pattern": "Work emergencies consistently displace afternoon study",
      "frequency": "3 of 5 days this week, 8 of 15 days this month",
      "impact": "Paper reading goal is 2 weeks behind",
      "suggested_action": "Block morning hours for study before work starts"
    }
  ],
  "goal_adjustments": [
    {
      "goal_id": "...",
      "adjustment_type": "extend_deadline",
      "current_target": "2026-06-30",
      "proposed_target": "2026-07-14",
      "reason": "Consistent pace_delta of -0.15 over 3 weeks. Extending by 2 weeks is more realistic than accelerating."
    }
  ],
  "skill_reassessments": [
    {
      "skill_id": "...",
      "current_level": 5,
      "proposed_level": 6,
      "evidence": "Successfully debugged 3 complex async issues this week without reference material"
    }
  ],
  "resource_recommendations": [
    {
      "action": "add",
      "title": "...",
      "reason": "Your paper reading skip rate suggests a format mismatch. Try video explanations instead."
    }
  ],
  "next_week_focus": "string — what to prioritize next week and why",
  "coach_quality_flag": "string or null — if feedback was mostly unhelpful, flag here with suggestions"
}
```

**System prompt (core):**
```
You are a weekly reflection agent. You receive a full week of data — daily check-ins,
task completion/skip patterns, pace snapshots, skill observations, life events, coach
feedback ratings, and the user's own written review — and produce an honest, actionable
assessment.

Rules:
- Lead with patterns, not individual events. "You skipped X three times" matters more than "You skipped X on Tuesday."
- Propose concrete goal adjustments when the data justifies it. Don't just say "you're behind" — say "extend by 2 weeks" or "reduce scope to X."
- Reassess skills when the week's evidence contradicts current levels. Cite specific observations.
- If coach feedback was mostly unhelpful, flag it and suggest what context the coach was missing.
- Compare this week to last week when possible. Is the trajectory improving or declining?
- Every suggestion must be actionable. The user should be able to say "yes" or "no" to each one.
- Return ONLY valid JSON matching the output schema.
```

---

## Agent 4: Conflict Resolver (NEW)

**Purpose:** Detect and suggest resolutions for conflicts between goals — time overcommitment, skill dependency violations, priority clashes, and impossible deadlines.

**Model:** Groq (`llama-3.3-70b-versatile`) — runs frequently (after every replan, weekly)  
**Trigger conditions:**
- After every replan or cascade change
- Weekly automated scan
- When a new life event is logged
- When user manually adjusts goals

**What it detects:**

| Conflict Type | Detection Logic | Example |
|---|---|---|
| Time overcommit | Sum of estimated hours for active goals > available hours | "Your weekly goals need 25hrs but you have 15hrs available" |
| Skill dependency | Goal scheduled before its prerequisite skill is developed | "Custom CUDA kernels (month 3) before C++ basics (month 4)" |
| Deadline impossible | Remaining work at current pace can't fit before target date | "At current pace, this 3mo goal will take 5 months" |
| Priority clash | Two high-weight goals competing for the same time block | "Both research paper and system design project need deep focus mornings" |

**Output schema:**
```json
{
  "conflicts": [
    {
      "type": "time_overcommit",
      "severity": "blocking",
      "goals_involved": ["goal_id_1", "goal_id_2"],
      "description": "Weekly goals require 25 hours but you have 15 available",
      "suggested_resolution": "Defer 'Read distributed systems book' by 2 weeks",
      "resolution_type": "defer_goal",
      "alternatives": [
        "Reduce scope of 'System design project' to core components only",
        "Increase weekly hours from 15 to 20 (requires lifestyle change)"
      ]
    }
  ]
}
```

---

## Agent 5: Market Intelligence Agent (REVISED — now builds on Discovery Engine infra)

**Purpose:** Periodic market scan that updates skill demand data and surfaces emerging gaps.

**Model:** Gemini Flash with Tavily web search tools  
**Trigger:** Monthly or on demand

**Enhancement:** Now uses the same Tavily integration as Discovery Engine. Updates `market_snapshots` and can flag new `gap` skills in `skill_inventory` when the market shifts.

---

## Agent 6: Nightly Feed Agent (REVISED)

**Purpose:** Collect AI world updates, score them against your goal graph + skill inventory, discover new sources beyond subscribed RSS, produce a personalized brief.

**Model:** Groq for relevance scoring (cheap, fast, many items to score)  
**Trigger:** APScheduler at 11pm nightly (this should be configurable)

**Sources (two tiers):**

*Tier 1 — RSS subscriptions (always checked):*
- ArXiv RSS (cs.AI, cs.LG, cs.CL categories)
- HuggingFace papers feed
- AI lab blogs (Anthropic, DeepMind, OpenAI, Meta AI) via RSS
- GitHub trending (AI/ML repos)

*Tier 2 — Tavily discovery (weekly supplement frequency and triggers editable):*
- `tavily_search` for trending topics in your goal areas
- `tavily_crawl` on key blogs/sites not available via RSS
- Discovers NEW sources: blog posts, tutorials, repo READMEs, community discussions
- New high-quality sources can be promoted to Tier 1 RSS subscriptions

**Relevance scoring:** Each item gets scored 0–1 against your goal graph + skill inventory (including gaps). Items below 0.3 are dropped. Top 5–7 items make the brief. Items that match a skill gap get boosted.

**Output:** A Markdown brief pushed to Telegram or written to a daily feed file.

**Skill gap integration:** When feed items mention skills in your gap list, they're flagged: "This paper uses JAX extensively — JAX is in your skill gaps. Consider adding a learning resource."

---

## Model Selection Summary (REVISED)

| Agent | Model | Frequency | Reason |
|-------|-------|-----------|--------|
| Discovery Engine | Gemini 2.5 Flash + Tavily | On-demand / onboarding | Multi-turn, web search, long context |
| Planner | Gemini 2.5 Flash | Monthly / on demand | Complex cascade reasoning |
| Daily Coach | Groq llama-3.3-70b | Daily (2-3x) | Speed, cost, coach mode prompting |
| Reflection | Gemini 2.5 Flash | Weekly | Nuanced reasoning over free text |
| Conflict Resolver | Groq llama-3.3-70b | Weekly + on trigger | Fast, well-defined detection task |
| Market Intel | Gemini Flash + Tavily | Monthly | Web search, synthesis |
| Nightly Feed | Groq + Tavily (weekly) | Nightly | High volume scoring, weekly source discovery |

---

## LangGraph Integration Notes

All agents are implemented as LangGraph `StateGraph` instances. See `agentic-workflows.md` for the complete workflow definitions, guardrails, and state schemas.

Key design decisions:
- Every agent is a graph with explicit nodes (steps) and edges (transitions)
- Human approval nodes gate every database write — agents propose, humans decide
- State is typed and validated (Pydantic models) — agents can't write arbitrary data
- Checkpointing enables pause/resume for multi-session Discovery conversations
- Each agent has defined input/output schemas — the graph enforces them at every node
- Error handling is a defined edge, not an exception — failed LLM calls route to a fallback node

---

## Onboarding Flow Design

The onboarding flow IS the Discovery Engine's first run. It's triggered when the system detects an empty database.

### Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ONBOARDING FLOW                             │
│                                                                    │
│  Step 1: WELCOME (2 min)                                          │
│    "Welcome to Career OS. I'm going to help you build a career    │
│     plan, but first I need to understand you deeply. This will    │
│     take 30-60 minutes, spread across as many sessions as you     │
│     want. Ready?"                                                  │
│    → Quick profile basics: name, current role, location           │
│                                                                    │
│  Step 2: ASPIRATIONS (10-15 min)                                  │
│    Deep questioning on vision, values, motivations                │
│    "Where do you see yourself?" → follow-ups → follow-ups         │
│    → Saves to user_profile                                        │
│    → Checkpoint: "Here's what I understand so far. Correct?"      │
│                                                                    │
│  Step 3: SKILLS AUDIT (15-20 min)                                 │
│    Per-skill deep dive on what you HAVE                            │
│    "What skills are you missing?"                                  │
│    → Populates skill_inventory (both 'have' and 'gap')           │
│    → Agent does own assessment, explains differences              │
│    → Checkpoint: skill matrix shown to user for review            │
│                                                                    │
│  Step 4: LIFE CONTEXT (5-10 min)                                  │
│    Constraints, hours, energy, obligations                        │
│    "Any big life events coming up?"                               │
│    → Populates life_events for known upcoming events              │
│    → Checkpoint: "Given these constraints, here's your capacity"  │
│                                                                    │
│  Step 5: MARKET RESEARCH (5-10 min, mostly agent working)         │
│    Agent searches the web for target roles, local market          │
│    Shares findings: "Here's what I found about AI roles in..."    │
│    → Saves market_snapshots                                       │
│    → Updates skill_inventory with market_demand data              │
│                                                                    │
│  Step 6: PATH EXPLORATION (10-15 min)                             │
│    "Based on everything, I see 2-3 paths for you..."             │
│    Comparison matrix: timeline, risk, demand, skill overlap       │
│    User asks questions, agent stress-tests chosen path            │
│    → Saves career_paths                                           │
│                                                                    │
│  Step 7: PLAN GENERATION (5 min)                                  │
│    Selected path → Planner Agent builds cascade                   │
│    Skill sequence recommended, resources suggested                │
│    User reviews and confirms                                      │
│    → Goals written to DB, resources saved                         │
│    → "Your Career OS is ready. See you tomorrow morning."        │
│                                                                    │
│  ANY STEP can be paused and resumed later.                        │
│  Progress bar shows: "Step 3 of 7 — Skills Audit"                │
└─────────────────────────────────────────────────────────────────────┘
```

### Pause/Resume mechanics

- After each step, the system saves a checkpoint to `discovery_sessions`
- If the user closes the app mid-step, the conversation log is preserved
- On return: "Welcome back! We were discussing your Python skills. You said you can build FastAPI apps but struggle with async. Let's continue from there."
- The UI shows a progress indicator: "Onboarding: Step 3/7 — Skills Audit"

### Re-onboarding

At any time after initial onboarding, the user can enter "re-discovery" mode:
- `POST /discovery/start?mode=rediscovery`
- The agent opens with: "What's changed since we last explored your direction?"
- It loads the full existing profile and focuses on what's different
- Can be triggered by the system: "You've been consistently ignoring your research goals for 3 weeks. Want to revisit your career direction?"
