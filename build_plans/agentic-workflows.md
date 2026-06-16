# Career OS — Agentic Workflows & Guardrails

This document defines the **exact control flow** for every agent in the system. Each agent is a LangGraph `StateGraph` with explicit nodes, edges, state schemas, and guardrails. Nothing is implicit — every transition, every data mutation, every error path is defined here.

---

## Design Principles

1. **Agents propose, the graph enforces, humans approve.** No agent writes to the database without passing through a validation node and (for governed tables) a human approval gate.
2. **State is typed.** Every agent has a Pydantic state schema. The graph cannot produce state that violates the schema.
3. **Errors are edges, not exceptions.** When an LLM call fails, the graph routes to a defined error-handling node — not an unhandled exception.
4. **Every node is observable.** LangGraph's built-in tracing logs every node execution, state mutation, and tool call. You can replay any agent run.
5. **Human-in-the-loop is structural.** Approval gates are nodes in the graph, not optional checks you might forget to add.

---

## Guardrail Categories

| Guardrail | What it prevents | Implementation |
|-----------|-----------------|----------------|
| **Output validation** | Malformed JSON, missing fields, out-of-range values | Pydantic model validation at every node output |
| **Write gating** | Unauthorized DB writes | Human approval node before any write to governed tables |
| **Rate limiting** | Agent spam, runaway loops | Max iterations per graph execution (configurable, default 50) |
| **Tool restrictions** | Agent calling tools it shouldn't | Tool allowlist per agent — Discovery can search the web, Daily Coach cannot |
| **Schema enforcement** | Agent inventing fields | Typed state schemas — only defined fields can exist |
| **Scope limiting** | Agent drifting off-topic | System prompt boundary checks + output format validation |
| **Rollback** | Bad mutations | Every write logs to `memory_changelog` with old_value — reversible |

---

## Common Patterns

### Human Approval Gate

Used before any write to governed tables (`user_profile`, `skill_inventory`, `goals`, `settings`).

```
                    ┌──────────────┐
                    │  Agent Node  │
                    │  (proposes)  │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │  Validate    │
                    │  (Pydantic)  │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │  Human Gate  │◄─── User sees: "The agent wants to
                    │  (approve?)  │     update your PyTorch level from
                    └──┬───────┬───┘     5 to 6. Approve?"
                       │       │
                  ┌────▼──┐ ┌──▼────┐
                  │ Write │ │ Skip  │
                  │ to DB │ │ (log) │
                  └───────┘ └───────┘
```

**Auto-approval exceptions:** During active Discovery sessions, profile updates are auto-approved (the user is actively telling the agent about themselves). Skill assessments always require approval.

### Error Handling Edge

Every LLM call node has a defined error edge:

```
                    ┌──────────────┐
                    │  LLM Call    │
                    └──┬───────┬───┘
                       │       │
                  success    error (timeout, malformed, rate limit)
                       │       │
                  ┌────▼──┐ ┌──▼──────────┐
                  │ Next  │ │ Error Node  │
                  │ Node  │ │ - retry 1x  │
                  └───────┘ │ - if fail:  │
                            │   fallback  │
                            │   or notify │
                            └─────────────┘
```

**Retry policy:** 1 retry with exponential backoff. If retry fails:
- For daily tasks: use last cached brief, notify user "Coach unavailable, showing yesterday's tasks"
- For discovery: save conversation state, tell user to try again later
- For planning: abort, show error, no data is mutated

### Tool Call Validation

Tools return raw data. A validation node checks it before it enters state:

```
                    ┌──────────────┐
                    │  Tool Call   │
                    │  (Tavily)    │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │  Validate    │
                    │  Response    │
                    │  (not empty, │
                    │   parseable) │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │  Update      │
                    │  State       │
                    └──────────────┘
```

---

## Agent 0: Discovery Engine Graph

The most complex graph — multi-turn, multi-session, with web search and incremental profile building.

### State Schema

```python
from pydantic import BaseModel, Field
from typing import Optional
from enum import Literal

class DiscoveryState(BaseModel):
    # Session tracking
    session_id: str
    current_stage: Literal[
        "welcome", "aspirations", "skills_have", "skills_gap",
        "personality", "constraints", "ambition", "market_research",
        "path_exploration", "path_selection", "cascade_review", "complete"
    ] = "welcome"
    turn_count: int = 0
    max_turns_per_stage: int = 15

    # Conversation
    messages: list[dict]  # [{role, content, timestamp}]
    conversation_summary: Optional[str] = None  # progressive summarization

    # Profile building (mirrors user_profile fields)
    profile_updates: dict = Field(default_factory=dict)
    skill_updates: list[dict] = Field(default_factory=list)

    # Web search
    web_searches_done: int = 0
    search_results_cache: list[dict] = Field(default_factory=list)
    market_snapshots: list[dict] = Field(default_factory=list)

    # Career paths
    proposed_paths: list[dict] = Field(default_factory=list)
    selected_path_id: Optional[str] = None

    # Control
    needs_human_input: bool = True
    should_search_web: bool = False
    should_summarize: bool = False
    error: Optional[str] = None
    paused: bool = False
```

### Graph

```
START
  │
  ▼
┌─────────────────┐
│  Load Context   │ ← Loads user_profile, skill_inventory, discovery_sessions
│  (from DB)      │   On resume: loads summary + last 10 turns + full profile
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Stage    │ ← Determines which stage to enter based on state
│  Router         │   Routes to the appropriate questioning node
└────────┬────────┘
         │
    ┌────┴────┬────────────┬───────────┐
    ▼         ▼            ▼           ▼
┌────────┐┌────────┐ ┌─────────┐ ┌─────────┐
│Welcome ││Skills  │ │Market   │ │Path     │
│  Node  ││  Node  │ │Research │ │Explorer │
│        ││        │ │  Node   │ │  Node   │
└───┬────┘└───┬────┘ └────┬────┘ └────┬────┘
    │         │            │           │
    └────┬────┘            │           │
         ▼                 │           │
┌─────────────────┐        │           │
│  LLM Generate   │◄───────┘───────────┘
│  Response       │
│  (Gemini Flash) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌────────┐ ┌────────────┐
│ Parse  │ │ Error:     │
│ Tool   │ │ Retry or   │
│ Calls  │ │ Fallback   │
└───┬────┘ └────────────┘
    │
    ▼
┌─────────────────┐
│  Execute Tools  │ ← Tavily search, profile update, skill add, etc.
│  (validated)    │   Each tool call is validated before execution
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update State   │ ← Incremental profile updates added to state
│  + Validate     │   Pydantic validates all state mutations
└────────┬────────┘
         │
    ┌────┴────────────┐
    │                 │
    ▼                 ▼
┌─────────────┐  ┌──────────────┐
│ Check:      │  │ Check:       │
│ Summarize?  │  │ Stage done?  │
│ (every 10   │  │ (enough info │
│  turns)     │  │  gathered)   │
└──────┬──────┘  └──────┬───────┘
       │                │
       ▼                ▼
┌─────────────┐  ┌──────────────┐
│ Summarize   │  │ Advance to   │
│ & compact   │  │ next stage   │
│ context     │  │ or COMPLETE  │
└──────┬──────┘  └──────┬───────┘
       │                │
       └───────┬────────┘
               │
               ▼
┌──────────────────────┐
│  Write Profile/Skill │ ← Auto-approved during discovery (user is present)
│  Updates to DB       │   Logged to memory_changelog
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Save Conversation   │ ← Saves to discovery_sessions
│  State (checkpoint)  │   Enables pause/resume at any point
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Return Response     │ ← Sends agent's response to frontend
│  + Wait for Input    │   Graph pauses here until next user message
└──────────────────────┘
```

### Guardrails

| Guardrail | Rule |
|-----------|------|
| Max turns per stage | 15 turns. After 15, agent must either advance to next stage or ask "should we continue or move on?" |
| Max web searches per session | 10. Prevents runaway Tavily costs |
| Profile writes during discovery | Auto-approved (user is actively in conversation) |
| Skill assessments | Always shown to user: "I assessed your Python at 6/10 because..." User can override |
| Stage advancement | Agent cannot skip stages. Must visit at minimum: aspirations, skills, constraints, market research |
| Context window | Progressive summarization every 10 turns. Never send >80% of model's context window |
| Path selection | User must explicitly select a path. Agent cannot auto-select |

---

## Agent 1: Planner Graph

### State Schema

```python
class PlannerState(BaseModel):
    # Inputs
    user_profile: dict
    skill_inventory: list[dict]
    selected_career_path: dict
    constraints: dict
    current_cascade: Optional[list[dict]] = None
    progress_summary: Optional[dict] = None
    market_context: Optional[dict] = None
    replan_reason: str

    # Processing
    proposed_cascade: Optional[list[dict]] = None
    horizon_recommendations: list[dict] = Field(default_factory=list)
    skill_sequence: list[str] = Field(default_factory=list)
    resource_recommendations: list[dict] = Field(default_factory=list)
    conflict_warnings: list[str] = Field(default_factory=list)

    # Control
    needs_human_approval: bool = True
    approved: Optional[bool] = None
    error: Optional[str] = None
```

### Graph

```
START
  │
  ▼
┌─────────────────┐
│  Load Context   │ ← Full profile, skills, current cascade, market data
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │ ← Check: do we have enough data to plan?
│  Prerequisites  │   (profile complete? path selected? skills populated?)
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
  valid    missing
    │         │
    ▼         ▼
┌────────┐ ┌────────────┐
│  LLM   │ │ Return     │
│ Generate│ │ Error:     │
│ Cascade│ │ "Need X"   │
└───┬────┘ └────────────┘
    │
    ▼
┌─────────────────┐
│  Validate       │ ← Pydantic: every goal has required fields,
│  Cascade        │   skills exist in inventory, dates are valid,
│  Structure      │   parent-child relationships are consistent
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
  valid    invalid
    │         │
    ▼         ▼
┌────────┐ ┌─────────────┐
│ Detect │ │ Retry with  │
│ Confli-│ │ feedback    │
│ cts    │ │ (1x only)   │
└───┬────┘ └─────────────┘
    │
    ▼
┌─────────────────┐
│  ★ HUMAN GATE ★ │ ← User reviews full proposed cascade
│  "Review plan"  │   Can accept, modify, or reject
└──┬───────────┬──┘
   │           │
 accept      reject
   │           │
   ▼           ▼
┌────────┐  ┌────────┐
│ Write  │  │ Log    │
│ to DB  │  │ reject │
│ (goals,│  │ reason │
│ skills)│  └────────┘
└───┬────┘
    │
    ▼
┌─────────────────┐
│  Run Conflict   │ ← Trigger Conflict Resolver on new cascade
│  Resolver       │
└────────┬────────┘
         │
         ▼
       END
```

### Guardrails

| Guardrail | Rule |
|-----------|------|
| Cascade structure | Every goal must have: title, horizon, target_date, at least one skill link |
| Skill validation | Every `required_skills` and `develops_skills` ID must exist in `skill_inventory` |
| Date validation | No child goal's target_date can exceed its parent's target_date |
| Weight validation | Sibling weights must sum to > 0. No negative weights |
| Human approval | Full cascade review required. No auto-approval for planning |
| Retry limit | 1 retry on validation failure. If retry fails, return error to user |
| Branch replan | `POST /planner/replan/{goal_id}` replans only the subtree under that goal, not the full cascade |

---

## Agent 2: Daily Coach Graph

### State Schema

```python
class DailyCoachState(BaseModel):
    # Context
    today: str  # logical date (respects day_boundary_hour)
    user_profile_summary: dict  # key fields only
    active_goals: list[dict]  # with pace_deltas
    active_life_events: list[dict]
    resource_progress: list[dict]
    skill_context: list[dict]
    energy_trend: Optional[str] = None
    coach_intensity: str = "coach"  # from settings

    # Morning brief
    mode: Literal["morning_brief", "post_checkin"] = "morning_brief"
    generated_tasks: list[dict] = Field(default_factory=list)

    # Post check-in (populated when mode = post_checkin)
    completed_task_ids: list[str] = Field(default_factory=list)
    skipped_task_ids: list[str] = Field(default_factory=list)
    skip_reasons: dict = Field(default_factory=dict)  # {task_id: reason}
    skip_patterns: dict = Field(default_factory=dict)  # {goal_id: {count, last_reason}}

    # Output
    tasks: list[dict] = Field(default_factory=list)
    diagnosis: Optional[str] = None
    gap_analysis: Optional[dict] = None
    improvement_recommendations: list[dict] = Field(default_factory=list)
    skill_observations: list[dict] = Field(default_factory=list)
    life_event_adjustments: list[dict] = Field(default_factory=list)
    flagged_goals: list[dict] = Field(default_factory=list)

    error: Optional[str] = None
```

### Graph (Morning Brief mode)

```
START
  │
  ▼
┌─────────────────┐
│  Load Context   │ ← Goals, pace, life events, resources, skills, settings
│  + Compute      │   Compute skip_patterns from daily_tasks table
│  Skip Patterns  │   Get logical date from day_boundary_hour
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Inject Coach   │ ← Append intensity modifier to system prompt
│  Intensity      │   ("gentle" / "probing" / "coach" from settings)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  LLM Generate   │ ← Groq llama-3.3-70b
│  Tasks + Brief  │   Returns structured JSON
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
  valid    error
    │         │
    ▼         ▼
┌────────┐ ┌────────────┐
│Validate│ │ Fallback:  │
│ Output │ │ return last │
│(Pydant)│ │ cached     │
└───┬────┘ │ brief      │
    │      └────────────┘
    ▼
┌─────────────────┐
│  Write Tasks    │ ← Create daily_tasks rows with stable IDs
│  to DB          │   Write daily_brief row
│  (auto-approved)│   (No human gate — tasks are suggestions, not mutations)
└────────┬────────┘
         │
         ▼
       END → Response sent to frontend
```

### Graph (Post Check-in mode)

```
START
  │
  ▼
┌─────────────────┐
│  Load Context   │ ← Same as morning + completed/skipped task IDs
│  + Match Tasks  │   Match by daily_task.id (not string matching!)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  LLM Analyze    │ ← Gap analysis, pattern detection, skill signals
│  (coach mode)   │   System prompt varies by coach_intensity
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
  valid    error
    │         │
    ▼         ▼
┌────────┐ ┌────────┐
│Validate│ │Simple  │
│ Output │ │ack:    │
└───┬────┘ │"Logged"│
    │      └────────┘
    ▼
┌─────────────────┐
│  Write Check-in │ ← Update daily_tasks status (completed/skipped)
│  to DB          │   Write daily_checkins row
│  (auto-approved)│   (Check-in data is user-reported, no approval needed)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Skill signals? │ ← If agent observed skill improvements
└──┬───────────┬──┘
   │           │
  yes         no
   │           │
   ▼           ▼
┌────────┐   END
│★ HUMAN │
│  GATE  │ ← "Coach thinks your PyTorch is now 6/10
│        │    (was 5). Update?"
└───┬──┬─┘
  yes  no
   │    │
   ▼    ▼
 Write  Skip
```

### Guardrails

| Guardrail | Rule |
|-----------|------|
| Task count | 2-4 tasks per day (3 default, reduced during life events) |
| Task identity | Every task gets a UUID in `daily_tasks`. Check-in references by ID |
| Skill reassessment | Always requires human approval. Coach can suggest, not auto-update |
| Coach intensity | Injected as system prompt modifier, never changes core rules |
| Life event check | Always run before task generation. If `full_pause`, generate 0 tasks |
| Day boundary | All date logic uses `get_logical_date()` with `day_boundary_hour` from settings |
| Fallback | If LLM fails, return last cached brief with notice |

---

## Agent 3: Reflection Graph

### Graph

```
START
  │
  ▼
┌─────────────────┐
│  Load Week Data │ ← daily_checkins, daily_tasks, pace_snapshots,
│                 │   skill_observations, coach_feedback, resources
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Aggregate      │ ← Compute: tasks completed/skipped, skip patterns,
│  Weekly Stats   │   avg energy, goals touched/untouched, streaks
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Wait for User  │ ← User fills in 5 free-text review questions
│  Review Answers │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  LLM Reflect    │ ← Gemini Flash — full week context + user answers
│  (generate diff)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
  valid    error
    │         │
    ▼         ▼
┌────────┐ ┌────────┐
│Validate│ │Return  │
│ Output │ │simple  │
└───┬────┘ │summary │
    │      └────────┘
    ▼
┌─────────────────┐
│  Present        │ ← Show suggestions to user with accept/modify/dismiss
│  Suggestions    │   per suggestion
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ★ HUMAN GATE ★ │ ← Per-suggestion approval:
│  Per suggestion │   "Extend PyTorch goal by 2 weeks?" [Accept] [Modify] [Dismiss]
└──┬───────────┬──┘   "Reassess Python async to 6?" [Accept] [Dismiss]
   │           │
 accepted   dismissed
   │           │
   ▼           ▼
┌────────┐  ┌────────┐
│ Write  │  │ Log    │
│ changes│  │ dismiss│
│ to DB  │  └────────┘
└────────┘
```

### Guardrails

| Guardrail | Rule |
|-----------|------|
| Per-suggestion approval | Each goal adjustment and skill reassessment is individually approved/dismissed |
| No auto-replans | Reflection can SUGGEST deadline changes, not execute them |
| Coach quality flag | If >50% weekly feedback is "unhelpful", reflection must address it |
| Data scope | Reflection only sees the current week's data + last week's summary for comparison |

---

## Agent 4: Conflict Resolver Graph

### Graph

```
START
  │
  ▼
┌─────────────────┐
│  Load Active    │ ← All active goals, skill_inventory, life_events,
│  Goals + Skills │   settings.hours_per_week
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compute Time   │ ← Pure Python: sum estimated hours across horizons
│  Requirements   │   Compare against available hours (adjusted for life events)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Skill    │ ← Pure Python: validate skill prerequisites
│  Dependencies   │   Goal A requires skill X, but skill X isn't scheduled before A
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Deadline │ ← Pure Python: at current pace, can each goal finish on time?
│  Feasibility    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  LLM: Generate  │ ← Only called if conflicts found. Generates human-readable
│  Resolutions    │   descriptions and suggested fixes
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write Conflicts│ ← Write to goal_conflicts table
│  to DB          │   (informational — no mutations to goals)
└────────┬────────┘
         │
         ▼
       END → Conflicts shown as alerts in UI
```

### Guardrails

| Guardrail | Rule |
|-----------|------|
| Read-only | Conflict Resolver NEVER modifies goals. It only writes to `goal_conflicts` |
| Resolution is suggestion | User must act on conflicts through UI (accept/dismiss) |
| Computation first | Time and dependency checks are pure Python, not LLM. LLM only generates descriptions |
| Dedup | Don't re-flag a conflict that's already `open` in `goal_conflicts` |

---

## Agent 5: Market Intel Graph

Simple — runs monthly, uses Tavily, writes to `market_snapshots` and can flag new skill gaps.

```
START → Load profile + skills → Tavily search (role + location) →
Parse results → Validate → Write market_snapshots →
Check for new skill gaps → ★ HUMAN GATE (per new gap) → END
```

### Guardrails

| Guardrail | Rule |
|-----------|------|
| Frequency | Monthly max (APScheduler). On-demand allowed |
| New skill gaps | Must be approved by user before being added to `skill_inventory` |
| Tavily budget | Max 5 searches per run |

---

## Agent 6: Nightly Feed Graph

Simpler still — scoring is cheap Groq calls, no DB mutations to governed tables.

```
START → Fetch RSS (Tier 1) → Weekly: Tavily discovery (Tier 2) →
Score each item against goals + skills (Groq) →
Filter (>0.3 relevance) → Boost skill-gap matches →
Generate brief → Write to feed file / push to Telegram → END
```

### Guardrails

| Guardrail | Rule |
|-----------|------|
| No DB mutations | Feed agent reads goals/skills but never writes to them |
| Tavily budget | Tier 2 runs weekly, not nightly. Max 3 searches per run |
| Item limit | Max 7 items in the brief. Quality over quantity |

---

## Scheduling Specification

All times use the user's timezone from `settings.timezone`.

| Job | Cron Expression | Condition |
|-----|----------------|-----------|
| Morning brief | `{daily_brief_time}` daily | Always |
| EOD check-in reminder | `{eod_review_time}` daily | Only if no `daily_checkins` row exists for today's logical date |
| Weekly review prompt | `{weekly_review_day}` at `{eod_review_time}` | Always |
| Monthly replan suggestion | 1st of each month at `{daily_brief_time}` | Always (suggestion only, not auto-replan) |
| Weekly conflict scan | Monday at `{daily_brief_time}` | Always |
| Nightly feed | 23:00 daily | Always |
| Monthly market scan | 15th of each month at 10:00 | Always |
| Tier 2 Tavily discovery | Sunday at 22:00 | Only if nightly feed is enabled |

All `{variables}` are read from the `settings` table at job execution time. Changing settings takes effect on the next scheduled run.

---

## Error Handling Specification

| Error Type | Behavior |
|-----------|----------|
| LLM timeout (>30s) | Retry 1x with 60s timeout. If fail: fallback |
| LLM malformed JSON | Retry 1x with "you returned invalid JSON, fix it" appended. If fail: fallback |
| LLM rate limit (429) | Wait 60s, retry 1x. If fail: fallback |
| Tavily error | Skip web search for this turn. Continue without it. Log warning |
| DB write error | Abort entire graph. Return error to user. No partial writes (use transaction) |
| State validation error | Abort node. Return error. State is not mutated |

**Fallback behaviors:**
- Morning brief: return last cached `daily_briefs` row with notice "Using cached brief — coach unavailable"
- Post check-in: acknowledge the log, skip analysis, return "Logged successfully. Analysis unavailable right now."
- Planner: return error, no cascade changes
- Discovery: save conversation state, return "Something went wrong. Your progress is saved. Try again."
- Reflection: return raw stats without LLM analysis

---

## Testing Strategy

| Test Type | What | Tool |
|-----------|------|------|
| Unit tests | Cascade engine, pace calculator, day boundary, streak calc | pytest |
| Graph tests | Each agent graph with mocked LLM responses | pytest + LangGraph test utilities |
| Integration tests | Full flow: create goal → log progress → get brief → check-in | pytest + httpx (FastAPI TestClient) |
| LLM response mocking | Fixture files with sample LLM responses (valid + malformed) | JSON fixtures in `tests/fixtures/` |
| Guardrail tests | Verify: invalid state rejected, approval gates triggered, error edges work | pytest |
| Schema validation | Every Pydantic model tested with valid + invalid inputs | pytest |

**No production LLM calls in tests.** All tests use mocked responses. Integration tests that DO call LLMs go in a separate `tests/integration/` folder and are run manually.
