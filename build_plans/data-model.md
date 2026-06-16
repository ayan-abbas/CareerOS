# Career OS — Data Model

---

## Design Principles

1. **Append-only by default.** All writes are additive. Progress events, conversation logs, skill assessments, profile updates — always append, never overwrite. History is sacred. Deletion is a rare, explicit, governed action — never part of the normal workflow.
2. **The goal tree is the source of truth.** Notion and Obsidian are derived views, not inputs.
3. **Cascade computes upward.** Leaf node updates bubble to the root. Never manually set parent progress.
4. **Pace is always relative.** Progress percentage alone is meaningless. What matters is progress vs expected progress at this point in time.
5. **Skills are first-class citizens.** Skills you have AND skills you lack are both tracked explicitly. Every goal links to skills it develops or requires.
6. **Memory is versioned.** When the system updates your profile or skill assessments, the old value is preserved in a history log. You can always see what changed, when, and why.
7. **Schema evolves safely.** The system can propose new memory tables or columns when requirements change, but only through a governed migration process with user approval.
8. **Horizons are fluid.** Time horizons (2yr, 1yr, etc.) are defaults, not fixed. The AI can recommend stretching, compressing, or adding custom horizons based on your actual pace and life context.

---

## Table: `goals`

The tree structure. Every goal has a parent (except the 2-year root - or whatever the root is decided).

```sql
CREATE TABLE goals (
    id              TEXT PRIMARY KEY,          -- UUID
    parent_id       TEXT REFERENCES goals(id), -- NULL for root (2yr goal or whatever is there)
    horizon         TEXT NOT NULL,             -- '2yr' | '1yr' | '6mo' | '3mo' | '1mo' | 'week' | 'day' | custom
    title           TEXT NOT NULL,
    description     TEXT,
    target_date     DATE NOT NULL,
    start_date      DATE NOT NULL,
    original_target_date DATE,                 -- preserves the first-set deadline for drift analysis
    status          TEXT DEFAULT 'active',     -- 'active' | 'completed' | 'paused' | 'dropped'
    weight          REAL DEFAULT 1.0,          -- relative weight among siblings for cascade
    progress        REAL DEFAULT 0.0,          -- 0.0 to 1.0, computed by cascade engine
    expected_progress REAL,                    -- computed: how far along should we be by today
    pace_delta      REAL,                      -- computed: progress - expected_progress (negative = behind)
    earliest_completion DATE,                  -- computed: soonest finish at current pace
    category        TEXT,                      -- 'research' | 'engineering' | 'backend' | 'soft-skills' | etc.
    horizon_duration_days INTEGER,             -- actual duration; allows AI to recommend stretching/compressing
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### Horizon definitions

| Horizon | Typical duration | Role |
|---------|-----------------|------|
| `2yr` | ~24 months | North star. The root of the tree. Can be stretched/compressed by AI recommendation. |
| `1yr` | ~12 months | Annual checkpoint. Duration adjustable based on pace analysis. |
| `6mo` | ~6 months | Mid-year milestone. |
| `3mo` | ~3 months | Quarterly OKR-style target. |
| `1mo` | ~4 weeks | Monthly sprint goal. |
| `week` | ~7 days | Weekly deliverable. Parent of daily tasks. |
| `day` | 1 day | Today's 3 things. Leaves of the tree. |
| `custom` | Variable | AI or user can create custom-duration horizons that don't fit the defaults. |

### On adjustable horizons

Horizons are templates, not contracts. The AI can recommend:
- **Compressing:** "You're ahead of schedule on ML foundations. I recommend shrinking the 6mo target to 4mo."
- **Stretching:** "Given your work travel next month, I recommend extending this 3mo goal to 4mo."
- **Splitting:** "This 6mo block is too large. I recommend breaking it into two 3mo phases with a checkpoint."
- **Adding custom:** "You need a 2-week intensive sprint for exam prep. Adding a custom horizon."

All horizon changes are logged in `timeline_adjustments` and require user confirmation.

### On `weight`

Siblings don't all contribute equally to their parent. If your 1-month goal has three weekly goals — "write paper draft" (weight 3.0), "complete PyTorch module" (weight 1.0), "read 2 papers" (weight 1.0) — the cascade engine uses weighted average, not simple average.

```python
# Cascade computation (simplified)
def compute_progress(goal_id):
    children = get_children(goal_id)
    if not children:
        return get_leaf_progress(goal_id)
    total_weight = sum(c.weight for c in children)
    return sum(compute_progress(c.id) * c.weight for c in children) / total_weight
```

---

## Table: `progress_events`

The time series. Append-only. Never delete rows.

```sql
CREATE TABLE progress_events (
    id              TEXT PRIMARY KEY,           -- UUID
    goal_id         TEXT NOT NULL REFERENCES goals(id),
    timestamp       DATETIME DEFAULT CURRENT_TIMESTAMP,
    reported_progress REAL NOT NULL,            -- 0.0 to 1.0 (cumulative, not delta)
    pace_signal     TEXT NOT NULL,              -- 'flying' | 'on_track' | 'slow' | 'blocked'
    energy_level    INTEGER,                    -- 1–5, optional, feeds into agent context
    notes           TEXT,                       -- free text, optional
    source          TEXT DEFAULT 'manual',      -- 'manual' | 'activitywatch' | 'telegram' | 'cli'
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### Why cumulative, not delta

`reported_progress` is always the *total* progress (e.g. "I'm 65% through this goal now"), not the increment ("I did 10% today"). This avoids compounding errors and makes it easy to correct over-reports. If you said 70% yesterday but realize it was more like 60%, you just log 60% and the cascade recomputes correctly.

---

## Table: `pace_snapshots`

Computed by the cascade engine after every progress event. Stores the system's view of pace at a point in time. Used by the feedback agent for trend analysis.

```sql
CREATE TABLE pace_snapshots (
    id              TEXT PRIMARY KEY,
    goal_id         TEXT NOT NULL REFERENCES goals(id),
    snapshot_time   DATETIME DEFAULT CURRENT_TIMESTAMP,
    progress        REAL NOT NULL,
    expected_progress REAL NOT NULL,
    pace_delta      REAL NOT NULL,              -- negative = behind, positive = ahead
    days_to_target  INTEGER NOT NULL,           -- days remaining until target_date
    projected_completion_date DATE,             -- at current pace, when will this finish?
    on_track        BOOLEAN                     -- simple flag: pace_delta > -0.05
);
```

---

## Table: `daily_tasks`

Individual tasks generated by the Daily Coach for a specific day. Each task has a stable ID that links the morning brief to the evening check-in, solving the "which task did you complete?" mapping problem.

```sql
CREATE TABLE daily_tasks (
    id              TEXT PRIMARY KEY,           -- UUID, stable task identity
    date            DATE NOT NULL,
    goal_id         TEXT NOT NULL REFERENCES goals(id),
    task_description TEXT NOT NULL,             -- specific, actionable task text
    goal_chain      TEXT,                       -- "Daily → Week → Month → 6mo..." for display
    estimated_minutes INTEGER,
    skill_targeted  TEXT REFERENCES skill_inventory(id),
    resource_reference TEXT,                    -- "Continue from Chapter 5, Section 3 of fast.ai"
    position        INTEGER NOT NULL,           -- 1, 2, 3 — ordering within the day

    -- Completion tracking (filled in during check-in)
    status          TEXT DEFAULT 'pending',     -- 'pending' | 'completed' | 'skipped'
    progress_pct    REAL,                       -- 0.0 to 1.0, how much of the task was done
    time_spent_minutes INTEGER,
    skip_reason     TEXT,                       -- 'work_emergency' | 'no_time' | 'not_motivated' | 'blocked' | 'forgot' | 'reprioritized'
    notes           TEXT,                       -- free text from user
    completed_at    DATETIME,

    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### Why separate tasks from briefs

The `daily_briefs` table stores the overall brief (diagnosis, recommendation). The `daily_tasks` table stores each individual task with its own ID. This means:
- Evening check-in references tasks by ID, not string matching
- Skip patterns can be computed with a simple query: `SELECT skip_reason, COUNT(*) FROM daily_tasks WHERE goal_id = ? AND status = 'skipped' GROUP BY skip_reason`
- Coach feedback can reference "Task #abc123" precisely

---

## Table: `daily_briefs`

Stores generated daily briefs so you can look back at what the agent told you.

```sql
CREATE TABLE daily_briefs (
    id              TEXT PRIMARY KEY,
    date            DATE NOT NULL,
    generated_at    DATETIME DEFAULT CURRENT_TIMESTAMP,
    tasks           TEXT NOT NULL,              -- JSON array of daily_task IDs (references daily_tasks.id)
    diagnosis       TEXT,                       -- one-sentence agent assessment
    recommendation  TEXT,                       -- specific recovery action if drifting
    goals_flagged   TEXT,                       -- JSON array of goal_ids that are behind
    model_used      TEXT                        -- which LLM generated this
);
```

---

## Table: `replan_history`

Every time the planner agent proposes or executes a replan, it's logged here.

```sql
CREATE TABLE replan_history (
    id              TEXT PRIMARY KEY,
    triggered_at    DATETIME DEFAULT CURRENT_TIMESTAMP,
    trigger_reason  TEXT,                       -- 'initial' | 'manual' | 'monthly_review' | 'major_change'
    proposed_cascade TEXT NOT NULL,             -- full JSON of proposed changes
    accepted        BOOLEAN,                    -- did the user accept?
    accepted_at     DATETIME,
    notes           TEXT                        -- user notes on what changed and why
);
```

---

## Computed Fields — Pace Delta Logic

The cascade engine computes `expected_progress` for each goal using linear interpolation between start and target date:

```python
from datetime import date

def expected_progress(goal) -> float:
    today = date.today()
    total_days = (goal.target_date - goal.start_date).days
    elapsed_days = (today - goal.start_date).days
    if total_days <= 0:
        return 1.0
    return min(elapsed_days / total_days, 1.0)

def pace_delta(goal) -> float:
    return goal.progress - expected_progress(goal)

# Interpretation:
# pace_delta > 0.05  → ahead of schedule
# -0.05 to 0.05      → on track
# -0.15 to -0.05     → slightly behind, monitor
# < -0.15            → significantly behind, agent flags this
```

---

## Example Goal Tree (Ayan's context)

```
[2yr] Become an AI Researcher with solid backend fundamentals
  │
  ├── [1yr] Complete ML theory foundation + publish first research artifact
  │     │
  │     ├── [6mo] Deep ML fundamentals (math, PyTorch, paper reading habit)
  │     │     │
  │     │     ├── [3mo] PyTorch proficiency + linear algebra/probability refresh
  │     │     │     ├── [1mo] Complete fast.ai Part 1 + 3 reimplemented papers
  │     │     │     │     ├── [week] Fast.ai lessons 1–4 + notes
  │     │     │     │     └── [week] Reimplement attention mechanism from scratch
  │     │     │     └── [1mo] ...
  │     │     └── [3mo] ...
  │     └── [6mo] ...
  │
  └── [1yr] Backend fundamentals (systems, databases, distributed basics)
        └── ...
```

---

## SQLite File Location

```

---

---

# DISCOVERY & PROFILE LAYER

These tables store everything the Discovery Engine learns about you. All writes are append-only — when the system updates your profile, the old value is preserved in `memory_changelog`.

---

## Table: `user_profile`

Stores the "soft stuff" — aspirations, values, personality, constraints. Updated incrementally as the Discovery Engine asks questions. **Single-row table** for the personal tool, but uses UUID primary key for future extensibility.

```sql
CREATE TABLE user_profile (
    id              TEXT PRIMARY KEY,           -- UUID
    -- Vision & Aspirations
    north_star_raw  TEXT,                       -- original vague statement ("I want to do AI")
    north_star_refined TEXT,                    -- agent-refined version after discovery
    ideal_workday   TEXT,                       -- "what does your ideal day look like?"
    success_definition TEXT,                    -- what does success mean to this person
    role_models     TEXT,                       -- JSON array of people/careers admired and why
    values          TEXT,                       -- JSON array: ["intellectual freedom", "financial security", ...]
    motivations     TEXT,                       -- JSON: what drives them, intrinsic vs extrinsic

    -- Personality & Work Style
    learning_style  TEXT,                       -- "builder" | "reader" | "course-taker" | "mentor-seeker" | mixed
    work_pattern    TEXT,                       -- "deep focus" | "task switcher" | "pomodoro"
    peak_hours      TEXT,                       -- "morning" | "afternoon" | "evening" | "night"
    stress_response TEXT,                       -- how they handle setbacks
    collaboration_preference TEXT,              -- "solo" | "pair" | "team"

    -- Ambition & Risk
    ambition_level  INTEGER,                   -- 1-10 self-assessed
    risk_tolerance  TEXT,                       -- "conservative" | "moderate" | "aggressive"
    worst_acceptable_outcome TEXT,              -- "what's the minimum you'd accept in 2 years?"
    willing_to_relocate BOOLEAN,
    willing_to_leave_job BOOLEAN,
    financial_runway TEXT,                      -- how long can they sustain reduced income

    -- Constraints
    hours_per_week_realistic INTEGER,          -- actual, not aspirational
    hours_per_week_aspirational INTEGER,       -- what they want to give
    hard_deadlines  TEXT,                       -- JSON array of {deadline, description}
    geographic_constraints TEXT,                -- location, visa, market
    personal_obligations TEXT,                  -- family, health, commitments
    current_job_situation TEXT,                 -- stable, looking to leave, contract end date, etc.

    -- Meta
    discovery_completed BOOLEAN DEFAULT FALSE,
    discovery_stage TEXT DEFAULT 'not_started', -- tracks where in the discovery flow
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

# SKILL LAYER

Skills are first-class entities. The system tracks skills you **have** AND skills you **don't have** (gaps). Both are equally important — gaps drive what the plan should focus on, and existing skills determine what paths are realistic.

---

## Table: `skill_inventory`

Every skill, whether you have it or not.

```sql
CREATE TABLE skill_inventory (
    id              TEXT PRIMARY KEY,           -- UUID
    name            TEXT NOT NULL,              -- "Python", "PyTorch", "Linear Algebra"
    category        TEXT,                       -- "programming" | "ml" | "math" | "systems" | "soft-skills" | "domain"
    subcategory     TEXT,                       -- "async programming", "attention mechanisms", etc.

    -- Assessment (dual-track: self vs agent)
    self_level      INTEGER,                   -- 1-10 self-assessment, NULL if not yet assessed
    assessed_level  INTEGER,                   -- 1-10 agent assessment after deep questioning
    assessment_notes TEXT,                      -- agent's reasoning for the assessment
    proficiency_description TEXT,               -- "Can build FastAPI apps but struggles with async"

    -- Skill status
    status          TEXT DEFAULT 'gap',         -- 'have' | 'gap' | 'learning' | 'target' | 'deprecated'
                                                -- 'have': user possesses this skill
                                                -- 'gap': identified as needed but user lacks it
                                                -- 'learning': actively being developed
                                                -- 'target': needed for a future goal, not yet started
                                                -- 'deprecated': was relevant, no longer needed for current path

    -- Market context
    market_demand   TEXT,                       -- "high" | "medium" | "low" (from web search)
    market_notes    TEXT,                       -- context from web search about this skill's relevance
    market_last_checked DATE,                  -- when market data was last refreshed

    -- Dependency graph
    prerequisites   TEXT,                       -- JSON array of skill_ids that gate this skill

    -- Tracking
    last_assessed   DATETIME,
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### Skill status lifecycle

```
  [gap] ─── identified as needed ──► [target] ─── started learning ──► [learning] ─── assessed as competent ──► [have]
                                                                             │
                                                                             ▼
                                                                   (path changes)
                                                                             │
                                                                             ▼
                                                                      [deprecated]
```

### Why track gaps explicitly

Most skill trackers only record what you know. But the **gap** is the most actionable data:
- "You need distributed systems knowledge for your ML Engineer path, but you have none" → this gates your 1yr goal
- "Every AI Researcher job posting requires strong statistics, you self-assessed 3/10" → priority focus area
- "You're building PyTorch skills (status: learning) but the market also wants JAX (status: gap)" → surface this to the user

---

## Table: `skill_assessments`

Append-only log of every skill assessment event. Never overwrite — the system can see how skills develop over time.

```sql
CREATE TABLE skill_assessments (
    id              TEXT PRIMARY KEY,           -- UUID
    skill_id        TEXT NOT NULL REFERENCES skill_inventory(id),
    assessment_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    assessor        TEXT NOT NULL,              -- 'self' | 'agent' | 'daily_coach' | 'discovery_engine'
    level_before    INTEGER,                   -- previous level (null if first assessment)
    level_after     INTEGER NOT NULL,          -- new level (1-10)
    evidence        TEXT,                       -- what triggered this assessment (conversation excerpt, daily check-in, etc.)
    notes           TEXT,                       -- reasoning
    source_session  TEXT                        -- links to discovery_session or daily_brief that produced this
);
```

---

## Table: `goal_skills`

Links skills to goals. A goal can require or develop multiple skills.

```sql
CREATE TABLE goal_skills (
    goal_id         TEXT REFERENCES goals(id),
    skill_id        TEXT REFERENCES skill_inventory(id),
    relationship    TEXT NOT NULL,              -- 'requires' | 'develops' | 'prerequisite'
    importance      TEXT DEFAULT 'required',    -- 'required' | 'helpful' | 'optional'
    PRIMARY KEY (goal_id, skill_id)
);
```

---

# DISCOVERY & CONVERSATION LAYER

---

## Table: `discovery_sessions`

Tracks multi-session discovery conversations. Full conversation logs are stored for context preservation.

```sql
CREATE TABLE discovery_sessions (
    id              TEXT PRIMARY KEY,           -- UUID
    session_number  INTEGER,
    stage           TEXT NOT NULL,              -- 'aspirations' | 'skills' | 'constraints' | 'market_research' |
                                                -- 'path_exploration' | 'path_selection' | 'cascade_review' | 'rediscovery'
    started_at      DATETIME DEFAULT CURRENT_TIMESTAMP,
    completed_at    DATETIME,
    conversation_log TEXT NOT NULL,             -- full JSON array of {role, content, timestamp} messages
    insights_extracted TEXT,                    -- JSON: key insights the agent extracted
    profile_updates TEXT,                       -- JSON: what fields in user_profile were updated
    skill_updates   TEXT,                       -- JSON: skills added/reassessed during this session
    web_searches_performed TEXT,                -- JSON: array of {query, results_summary, urls_consulted}
    status          TEXT DEFAULT 'in_progress'  -- 'in_progress' | 'completed' | 'abandoned'
);
```

---

## Table: `career_paths`

Stores explored career paths for comparison. Multiple paths can exist simultaneously.

```sql
CREATE TABLE career_paths (
    id              TEXT PRIMARY KEY,           -- UUID
    title           TEXT NOT NULL,              -- "AI Researcher (Academic Track)"
    description     TEXT,
    status          TEXT DEFAULT 'exploring',   -- 'exploring' | 'selected' | 'rejected' | 'parked'
    estimated_timeline TEXT,                    -- "18-24 months"
    risk_level      TEXT,                       -- "low" | "medium" | "high"
    market_demand   TEXT,                       -- summary from web search
    salary_range    TEXT,                       -- "₹X - ₹Y LPA" or "$X - $Y"
    skill_overlap   REAL,                       -- 0-1, how much of current skills apply
    skill_gaps      TEXT,                       -- JSON array of skill_ids user lacks for this path
    evidence        TEXT,                       -- JSON: market data, job postings, stories
    pros            TEXT,                       -- JSON array
    cons            TEXT,                       -- JSON array
    comparison_notes TEXT,                      -- how it compares to other explored paths
    selected_at     DATETIME,                  -- when user committed to this path
    rejected_reason TEXT,                       -- why not this path (preserved, not deleted)
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

# LIFE CONTEXT LAYER

---

## Table: `life_events`

Handles disruptions, life changes, and context shifts. When a life event is active, the pace calculator adjusts expectations instead of penalizing pace.

```sql
CREATE TABLE life_events (
    id              TEXT PRIMARY KEY,           -- UUID
    event_type      TEXT NOT NULL,              -- 'vacation' | 'illness' | 'job_change' | 'hectic_work' |
                                                -- 'travel' | 'burnout' | 'family' | 'exam_prep' | 'other'
    description     TEXT,
    start_date      DATE NOT NULL,
    end_date        DATE,                       -- NULL if ongoing
    impact_level    TEXT NOT NULL,              -- 'full_pause' | 'reduced_capacity' | 'shifted_focus' | 'minor'
    affected_goals  TEXT,                       -- JSON array of goal_ids, or 'all'
    capacity_during REAL DEFAULT 0.5,           -- 0.0 to 1.0, what fraction of normal capacity

    -- Side effects (some events accelerate certain skills)
    accelerated_skills TEXT,                    -- JSON array: skills that get BOOSTED (e.g. hectic work → dev speed)
    decelerated_skills TEXT,                    -- JSON array: skills that get SLOWED (e.g. travel → study)

    auto_adjust     BOOLEAN DEFAULT TRUE,       -- should pace calculator adjust expectations?
    plan_adjustments_made TEXT,                 -- JSON: what the system changed in response (logged, not deleted)
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### Life event intelligence

The system doesn't just pause — it reasons about side effects:

| Event | Obvious Effect | Non-obvious Effect |
|-------|---------------|-------------------|
| Hectic work sprint | Study time reduced | Dev speed and debugging skills accelerate |
| Travel | All goals slowed | Exposure to new perspectives, reading time on flights |
| Job change | Major disruption | New skills from new role, network expansion |
| Exam prep | Other goals paused | Deep focus on one area, rapid skill acquisition |

The Daily Coach uses this context: "You're traveling this week. I've adjusted your tasks — focus on the paper reading you can do on the plane, skip the coding exercises."

---

## Table: `timeline_adjustments`

Every time a horizon duration or target date changes, it's logged here. Append-only.

```sql
CREATE TABLE timeline_adjustments (
    id              TEXT PRIMARY KEY,           -- UUID
    goal_id         TEXT NOT NULL REFERENCES goals(id),
    adjusted_at     DATETIME DEFAULT CURRENT_TIMESTAMP,
    field_changed   TEXT NOT NULL,              -- 'target_date' | 'horizon' | 'horizon_duration_days'
    old_value       TEXT NOT NULL,
    new_value       TEXT NOT NULL,
    reason          TEXT NOT NULL,              -- why the change was made
    recommended_by  TEXT NOT NULL,              -- 'ai' | 'user' | 'life_event:{event_id}' | 'conflict_resolver'
    approved_by     TEXT DEFAULT 'pending',     -- 'user' | 'auto' (for life-event-triggered adjustments) | 'pending'
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

# DAILY COACHING LAYER

---

## Table: `daily_checkins`

Extended daily interaction. Captures what the user DID and what they DID NOT do, plus the coaching conversation.

```sql
CREATE TABLE daily_checkins (
    id              TEXT PRIMARY KEY,           -- UUID
    date            DATE NOT NULL,
    checkin_type    TEXT NOT NULL,              -- 'morning_brief' | 'progress_log' | 'end_of_day_review'

    -- What you did
    tasks_completed TEXT,                       -- JSON array of {goal_id, task_description, time_spent_minutes}
    progress_logged TEXT,                       -- JSON array of {goal_id, progress_value, pace_signal}

    -- What you did NOT do (the gap analysis)
    tasks_skipped   TEXT,                       -- JSON array of {goal_id, planned_task, reason_skipped}
    goals_untouched TEXT,                       -- JSON array of goal_ids that had no activity today

    -- Coaching conversation
    coach_questions TEXT,                       -- JSON: probing questions the coach asked about skipped tasks
    user_responses  TEXT,                       -- JSON: user's answers to probing questions
    coach_analysis  TEXT,                       -- agent's analysis of the day (what went well, what didn't, why)
    improvement_recommendations TEXT,           -- JSON array of specific improvement actions
    skill_observations TEXT,                    -- JSON: any skill level signals observed from today's work

    -- Context
    energy_level    INTEGER,                   -- 1-5
    active_life_events TEXT,                   -- JSON array of life_event_ids currently active
    model_used      TEXT,

    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### Daily Coach Interaction Flow

```
Morning:
  System → "Here are your 3 tasks for today based on your goals and current pace."
  System → (considers life events, energy trends, skill dependencies)

End of Day:
  User → logs what they did
  System → "You completed tasks 1 and 3. You didn't work on task 2 (PyTorch exercise). Why?"
  User → "Got pulled into a work emergency"
  System → "That's the 3rd time this week work emergencies displaced study time. Pattern detected.
            Recommendation: Block 6-7am for study BEFORE work starts. Your peak hours are morning.
            Also: this work emergency likely improved your debugging speed (skill: debugging → +0.5 observed).
            I've noted 'hectic_work' as an active life event — adjusting this week's pace expectations."
```

---

# LEARNING RESOURCES LAYER

---

## Table: `resources`

Learning materials linked to goals and skills, with progress tracking within each resource.

```sql
CREATE TABLE resources (
    id              TEXT PRIMARY KEY,           -- UUID
    title           TEXT NOT NULL,
    url             TEXT,
    resource_type   TEXT,                       -- 'course' | 'book' | 'paper' | 'tutorial' | 'video' | 'blog' | 'project' | 'podcast'
    platform        TEXT,                       -- 'Coursera' | 'fast.ai' | 'YouTube' | 'ArXiv' | etc.

    -- Linking (single primary — for convenience)
    goal_id         TEXT REFERENCES goals(id),  -- primary goal this supports (optional, use resource_goals for multiple)
    skill_id        TEXT REFERENCES skill_inventory(id), -- primary skill this develops (optional, use resource_skills for multiple)

    -- Progress tracking within the resource
    status          TEXT DEFAULT 'not_started', -- 'not_started' | 'in_progress' | 'completed' | 'dropped'
    total_units     INTEGER,                   -- total chapters, lectures, sections
    completed_units INTEGER DEFAULT 0,         -- how many finished
    unit_type       TEXT,                       -- 'chapter' | 'lecture' | 'section' | 'module' | 'page'
    progress_pct    REAL DEFAULT 0.0,           -- computed: completed_units / total_units
    current_position TEXT,                      -- "Chapter 5, Section 3" — free text bookmark

    -- Notes & takeaways
    notes           TEXT,                       -- user's notes about this resource
    key_takeaways   TEXT,                       -- JSON array of key things learned

    -- Source
    recommended_by  TEXT,                       -- 'discovery_engine' | 'market_intel' | 'daily_coach' | 'user' | 'web_search'
    recommendation_reason TEXT,                 -- why this resource was recommended
    rating          INTEGER,                   -- 1-5, user rating after completing

    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## Table: `resource_progress_log`

Append-only log of resource progress events. Tracks reading/learning sessions.

```sql
CREATE TABLE resource_progress_log (
    id              TEXT PRIMARY KEY,           -- UUID
    resource_id     TEXT NOT NULL REFERENCES resources(id),
    date            DATE NOT NULL,
    units_completed INTEGER NOT NULL,          -- how many units done in this session
    time_spent_minutes INTEGER,                -- optional
    notes           TEXT,                       -- what was covered
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## Table: `resource_skills`

Many-to-many: a resource can develop multiple skills (e.g., fast.ai develops PyTorch + ML fundamentals + data handling).

```sql
CREATE TABLE resource_skills (
    resource_id     TEXT REFERENCES resources(id),
    skill_id        TEXT REFERENCES skill_inventory(id),
    PRIMARY KEY (resource_id, skill_id)
);
```

---

## Table: `resource_goals`

Many-to-many: a resource can support multiple goals.

```sql
CREATE TABLE resource_goals (
    resource_id     TEXT REFERENCES resources(id),
    goal_id         TEXT REFERENCES goals(id),
    PRIMARY KEY (resource_id, goal_id)
);
```

---

# SETTINGS & PREFERENCES

---

## Table: `settings`

User preferences and app configuration. Single-row table. Separated from `user_profile` because these are operational preferences, not career discovery data.

```sql
CREATE TABLE settings (
    id              TEXT PRIMARY KEY DEFAULT 'default',

    -- Schedule (all times stored in user's local timezone, timezone tracked separately)
    timezone        TEXT DEFAULT 'UTC',         -- IANA timezone string, e.g. 'Asia/Kolkata'
    daily_brief_time TEXT DEFAULT '07:00',      -- HH:MM, when to generate morning brief
    eod_review_time TEXT DEFAULT '21:00',       -- HH:MM, when to prompt for check-in
    weekly_review_day TEXT DEFAULT 'sunday',    -- day of week for weekly review prompt
    day_boundary_hour INTEGER DEFAULT 4,        -- hour (0-23) that defines "start of new day"
                                                -- Default 4am: a 2am check-in counts as "today" (yesterday's day)
                                                -- Handles night shifts and dynamic schedules

    -- Coach
    coach_intensity TEXT DEFAULT 'coach',       -- 'gentle' | 'probing' | 'coach'

    -- Appearance
    theme           TEXT DEFAULT 'dark',        -- 'dark' | 'light'
    accent_color    TEXT DEFAULT 'blue-500',

    -- Notifications
    enable_telegram_notifications BOOLEAN DEFAULT FALSE,
    enable_eod_reminder BOOLEAN DEFAULT TRUE,

    updated_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### `day_boundary_hour` — handling night shifts and dynamic schedules

The system uses `day_boundary_hour` to determine what "today" means. With the default of `4` (4:00 AM):
- A check-in at **2:00 AM June 14** counts as part of **June 13's day** (because 2am < 4am boundary)
- A check-in at **5:00 AM June 14** counts as part of **June 14's day** (because 5am > 4am boundary)
- The morning brief for June 14 won't generate until after 4:00 AM

This means users with night shifts, dynamic schedules, or late-night study sessions don't accidentally trigger a "new day" at midnight. The day only flips at the boundary hour.

```python
from datetime import datetime, timedelta

def get_logical_date(timestamp: datetime, day_boundary_hour: int = 4) -> date:
    """Determine which logical 'day' a timestamp belongs to."""
    if timestamp.hour < day_boundary_hour:
        return (timestamp - timedelta(days=1)).date()
    return timestamp.date()
```

### Coach intensity modes

| Mode | System prompt modifier | Behavior |
|------|----------------------|----------|
| `gentle` | "Be encouraging and supportive. Acknowledge effort before discussing gaps. Frame suggestions as options, not directives." | Softer tone, still surfaces patterns but doesn't press hard on skipped tasks |
| `probing` | "Be balanced — acknowledge wins, then probe gaps. Ask one follow-up on skipped tasks. Give recommendations as suggestions." | Middle ground. Asks why once, gives recommendation, moves on |
| `coach` | "Be direct, analytical, probing. Don't sugarcoat. When tasks are skipped, press for real reasons. Name patterns bluntly. Give specific, actionable directives." | Full coach mode — honest, pattern-naming, specific recommendations |

The coach intensity is injected into the Daily Coach's system prompt as an additional paragraph. The base prompt stays the same; the intensity modifier adjusts tone and assertiveness.

---

## Table: `coach_feedback`

Tracks user reactions to coach responses. Used to iteratively improve prompts and detect when the coach is unhelpful.

```sql
CREATE TABLE coach_feedback (
    id              TEXT PRIMARY KEY,           -- UUID
    checkin_id      TEXT REFERENCES daily_checkins(id),
    feedback        TEXT NOT NULL,              -- 'helpful' | 'unhelpful'
    notes           TEXT,                       -- optional: why was it unhelpful?
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### How feedback is used

- Aggregated weekly: if >50% of feedback is 'unhelpful', the system flags a prompt quality issue in the weekly review
- Individual unhelpful entries with notes are surfaced to the Reflection Agent for consideration
- Over time, patterns emerge: "Coach is unhelpful on Mondays" → suggests the Monday brief needs different context

---

## Streak Computation

Streaks are **computed, not stored** — derived from `daily_checkins` data. No streak table needed.

```python
def compute_streak(checkins: list[dict], day_boundary_hour: int = 4) -> int:
    """Count consecutive days with at least one check-in, working backwards from today."""
    # Group checkins by logical date (using day_boundary_hour)
    logged_dates = {get_logical_date(c['created_at'], day_boundary_hour) for c in checkins}

    streak = 0
    current = get_logical_date(datetime.now(), day_boundary_hour)
    while current in logged_dates:
        streak += 1
        current -= timedelta(days=1)
    return streak
```

**What counts:** Any `daily_checkins` row for that logical date = streak maintained.  
**What breaks it:** A logical date with zero check-ins.  
**Display:** Partner dashboard shows "X-day streak". Daily dashboard shows streak count with a fire emoji after 7+ days.

---

# MARKET INTELLIGENCE LAYER

---

## Table: `market_snapshots`

Stores market research data. Never overwritten — snapshots accumulate so the system can track market shifts over time.

```sql
CREATE TABLE market_snapshots (
    id              TEXT PRIMARY KEY,           -- UUID
    snapshot_date   DATE NOT NULL,
    target_role     TEXT NOT NULL,              -- "AI Researcher", "ML Engineer"
    geographic_scope TEXT,                      -- "Hyderabad", "India", "Remote"
    data_type       TEXT,                       -- 'job_postings' | 'salary' | 'trends' | 'skills_demand' | 'company_intel' | 'career_stories'
    raw_data        TEXT,                       -- JSON of search results
    synthesized_summary TEXT,                   -- agent-generated summary
    key_findings    TEXT,                       -- JSON array of findings
    source_urls     TEXT,                       -- JSON array of URLs consulted
    skills_surfaced TEXT,                       -- JSON: skills mentioned in this research (feeds into skill_inventory)
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

# ACCOUNTABILITY LAYER

---

## Table: `accountability_partners`

Each partner gets a custom view of your progress, controlled by granular permissions.

```sql
CREATE TABLE accountability_partners (
    id              TEXT PRIMARY KEY,           -- UUID
    name            TEXT NOT NULL,
    email           TEXT,                       -- optional, for notifications
    relationship    TEXT,                       -- "mentor" | "friend" | "colleague" | "coach"
    access_token    TEXT NOT NULL,              -- unique token for their shareable link
    active          BOOLEAN DEFAULT TRUE,

    -- Granular permissions (what they can see)
    can_see_goal_tree BOOLEAN DEFAULT TRUE,
    can_see_progress  BOOLEAN DEFAULT TRUE,     -- progress percentages
    can_see_pace      BOOLEAN DEFAULT TRUE,     -- pace deltas, on-track status
    can_see_daily_tasks BOOLEAN DEFAULT FALSE,   -- what you're working on each day
    can_see_streaks   BOOLEAN DEFAULT FALSE,     -- activity streaks
    can_see_skills    BOOLEAN DEFAULT FALSE,     -- skill levels
    can_see_resources BOOLEAN DEFAULT FALSE,     -- what you're learning
    max_horizon_depth TEXT DEFAULT '3mo',        -- deepest horizon they can see: '2yr' | '1yr' | '6mo' | '3mo' | etc.

    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### How it works

1. You add a partner and set their permissions
2. The system generates a unique shareable link (e.g., `yourapp.com/share/{access_token}`)
3. The partner sees a read-only dashboard with only the data you've permitted
4. No login required for partners — the token IS the access
5. You can revoke access anytime by deactivating the partner

---

# MEMORY GOVERNANCE LAYER

This is the system that allows the agent to propose and apply schema changes safely.

---

## Table: `memory_changelog`

Append-only log of every mutation to profile, skills, or any "memory" data. This is the **audit trail** — you can always reconstruct what the system knew at any point in time.

```sql
CREATE TABLE memory_changelog (
    id              TEXT PRIMARY KEY,           -- UUID
    timestamp       DATETIME DEFAULT CURRENT_TIMESTAMP,
    table_name      TEXT NOT NULL,              -- which table was changed
    record_id       TEXT NOT NULL,              -- which row (UUID of the changed record)
    field_name      TEXT NOT NULL,              -- which column
    old_value       TEXT,                       -- previous value (NULL for inserts)
    new_value       TEXT,                       -- new value
    change_type     TEXT NOT NULL,              -- 'insert' | 'update' | 'soft_delete'
    changed_by      TEXT NOT NULL,              -- 'user' | 'discovery_engine' | 'daily_coach' | 'reflection_agent' | 'planner'
    reason          TEXT,                       -- why the change was made
    session_id      TEXT,                       -- links to the conversation/session that triggered this
    approved        BOOLEAN DEFAULT TRUE        -- was this change user-approved? (for governed changes)
);
```

### Governance rules

1. **User edits** → logged immediately, always approved
2. **Agent profile updates** → logged, marked approved (agent has permission during discovery sessions)
3. **Agent skill reassessments** → logged with evidence (the conversation or observation that triggered it)
4. **Deletion requests** → logged as `soft_delete`, original data preserved in `old_value`, requires explicit user confirmation
5. **Schema changes** → see `schema_migrations` table below

### Implementation: Application-level middleware (NOT SQLite triggers)

**Decision:** Use application-level middleware (Python decorator or FastAPI dependency), not SQLite triggers.

**Why not SQLite triggers:**
- SQLite triggers can't capture `changed_by` (which agent or user made the change)
- SQLite triggers can't capture `reason` or `session_id` (application-level context)
- SQLite triggers can't differentiate between a user edit and an agent edit
- SQLite triggers make testing harder (can't easily mock or disable)

**Implementation pattern:**
```python
# FastAPI dependency that auto-logs changes
async def log_change(
    table_name: str,
    record_id: str,
    field_name: str,
    old_value: str,
    new_value: str,
    changed_by: str,
    reason: str = None,
    session_id: str = None
):
    """Insert a row into memory_changelog. Called by every service that writes to governed tables."""
    # Governed tables: user_profile, skill_inventory, goals, settings
    # NOT governed: progress_events, daily_tasks (too high frequency, append-only by nature)
    ...
```

**Governed tables** (changes are logged to `memory_changelog`):
- `user_profile` — every field change
- `skill_inventory` — level changes, status changes
- `goals` — status, target_date, weight, progress changes
- `settings` — any preference change

**Ungoverned tables** (append-only by nature, no changelog needed):
- `progress_events`, `daily_tasks`, `daily_checkins`, `daily_briefs`
- `resource_progress_log`, `skill_assessments`, `pace_snapshots`
- `discovery_sessions`, `market_snapshots`

---

## Table: `schema_migrations`

When the agent determines it needs a new table or column to track something it doesn't have storage for, it proposes a migration. The system applies it only after user approval.

```sql
CREATE TABLE schema_migrations (
    id              TEXT PRIMARY KEY,           -- UUID
    proposed_at     DATETIME DEFAULT CURRENT_TIMESTAMP,
    proposed_by     TEXT NOT NULL,              -- which agent proposed this
    migration_type  TEXT NOT NULL,              -- 'add_table' | 'add_column' | 'add_index'
    description     TEXT NOT NULL,              -- human-readable explanation
    sql_up          TEXT NOT NULL,              -- the SQL to apply
    sql_down        TEXT NOT NULL,              -- the SQL to revert
    status          TEXT DEFAULT 'proposed',    -- 'proposed' | 'approved' | 'applied' | 'rejected' | 'reverted'
    approved_at     DATETIME,
    applied_at      DATETIME,
    rejected_reason TEXT
);
```

### How schema evolution works

```
Agent identifies a gap:
  "The user keeps mentioning their commute time affects study.
   I don't have a field for this. Proposing a new column."
      │
      ▼
Agent creates a migration proposal:
  { migration_type: 'add_column',
    description: 'Add commute_hours to user_profile for daily capacity calculation',
    sql_up: 'ALTER TABLE user_profile ADD COLUMN commute_hours REAL',
    sql_down: 'ALTER TABLE user_profile DROP COLUMN commute_hours' }
      │
      ▼
User sees notification: "The system wants to track your commute time.
  This will help adjust daily task recommendations. Approve?"
      │
      ├── Approve → migration applied, new column available
      └── Reject → migration logged as rejected with reason
```

**Guardrails:**
- Agents can ONLY propose `add_table`, `add_column`, `add_index` — never `DROP` or `ALTER` existing columns
- Every migration must have a `sql_down` (reversible)
- No migration is applied without user approval (or auto-approval for low-risk additions)
- Migration proposals are rate-limited (max 2 per week) to prevent schema bloat

---

# CONFLICT DETECTION LAYER

---

## Table: `goal_conflicts`

When the system detects conflicts between goals, it logs them here with suggested resolutions.

```sql
CREATE TABLE goal_conflicts (
    id              TEXT PRIMARY KEY,           -- UUID
    detected_at     DATETIME DEFAULT CURRENT_TIMESTAMP,
    conflict_type   TEXT NOT NULL,              -- 'time_overcommit' | 'skill_dependency' | 'priority_clash' | 'deadline_impossible'
    goal_ids        TEXT NOT NULL,              -- JSON array of conflicting goal_ids
    description     TEXT NOT NULL,              -- human-readable description of the conflict
    severity        TEXT NOT NULL,              -- 'blocking' | 'warning' | 'info'
    suggested_resolution TEXT,                  -- agent's proposed fix
    resolution_type TEXT,                       -- 'defer_goal' | 'reduce_scope' | 'extend_deadline' | 'increase_hours' | 'resequence'
    status          TEXT DEFAULT 'open',        -- 'open' | 'resolved' | 'dismissed'
    resolved_at     DATETIME,
    resolution_action TEXT,                     -- what was actually done
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);
```
project_root/
  data/
    career_os.db        ← SQLite file
    career_os.db-shm    ← WAL mode shared memory (auto-generated)
    career_os.db-wal    ← WAL mode write-ahead log (auto-generated)
```

Enable WAL mode on first connection for better concurrent read performance:
```python
conn.execute("PRAGMA journal_mode=WAL")
conn.execute("PRAGMA foreign_keys=ON")
```
