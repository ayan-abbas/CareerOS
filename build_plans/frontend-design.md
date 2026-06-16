# Career OS — Frontend & UI Design

Every screen, every interaction, every layout decision. This document is the single source of truth for how Career OS looks and feels across all surfaces: web (desktop + mobile), terminal TUI, Telegram bot, and accountability partner views.

---

## Design Philosophy

1. **3-minute daily interaction.** The entire daily loop — read brief, do work, log progress, answer coach — must be completable in under 3 minutes on any device.
2. **Mobile-first, desktop-enhanced.** Design every screen for a phone first. Desktop gets more space, not different flows.
3. **Information density without clutter.** Show what matters NOW. Hide everything else behind one tap/click. No dashboards with 15 widgets.
4. **Self-intuitive.** A new user should understand every screen without reading docs. Labels, not icons alone. Obvious actions, not hidden menus.
5. **Coach-like tone.** The UI speaks in the Daily Coach's voice — direct, specific, honest. No corporate "Your productivity is great!" banners.
6. **Progressive disclosure.** Surface-level views are simple. Drill down for depth. The goal tree shows progress bars; click a node to see pace deltas, skill links, resources.

---

## Tech Stack

| Layer | Choice | Why |
|-------|--------|-----|
| Framework | React 18 + TypeScript | Strong ecosystem, you control everything |
| Build | Vite | Fast dev server, modern bundling |
| Styling | Tailwind CSS | Utility-first, responsive by default, no CSS files to maintain |
| Components | shadcn/ui | Copy-paste components built on Radix UI. Accessible, customizable, no vendor lock-in |
| Charts | Recharts | Simple, React-native charting for pace trends and skill graphs |
| Spatial views | React Flow (Phase 2) | For the galaxy/skill-graph visualization |
| PWA | vite-plugin-pwa | Service worker, manifest, offline caching, installable on phone |
| State | Zustand | Lightweight, no boilerplate. One store per domain (goals, skills, daily, etc.) |
| API calls | TanStack Query (React Query) | Caching, background refetch, optimistic updates, loading/error states |
| Routing | React Router v6 | Standard, well-documented |
| Forms | React Hook Form + Zod | Lightweight validation, type-safe |
| Markdown | react-markdown | For rendering coach responses, weekly reviews |
| Terminal TUI | Textual (Python) | Rich, full-featured terminal UI framework |

---

## Responsive Breakpoints

| Breakpoint | Device | Layout |
|-----------|--------|--------|
| < 640px | Mobile (phone) | Single column, bottom nav, cards stack vertically |
| 640–1024px | Tablet | Two-column where useful, side nav collapses |
| > 1024px | Desktop | Sidebar nav always visible, multi-panel layouts |

---

## Color System & Visual Language

### Pace indicators (used everywhere)
| Status | Color | Meaning |
|--------|-------|---------|
| Ahead | `green-500` | pace_delta > 0.05 |
| On track | `blue-500` | pace_delta between -0.05 and 0.05 |
| Slightly behind | `yellow-500` | pace_delta between -0.15 and -0.05 |
| Behind | `orange-500` | pace_delta between -0.25 and -0.15 |
| Significantly behind | `red-500` | pace_delta < -0.25 |

### Skill status colors
| Status | Color | Badge |
|--------|-------|-------|
| Have | `green-500` | Solid badge |
| Learning | `blue-500` | Pulsing badge |
| Target | `purple-500` | Outlined badge |
| Gap | `red-500` | Dashed outlined badge |
| Deprecated | `gray-400` | Strikethrough |

### Theme
- **Default:** Dark mode (easy on eyes for daily morning/evening use)
- **Light mode:** Available via toggle
- **Accent color:** Configurable (default: blue-500)

---

## Navigation Structure

### Mobile (bottom tab bar — 5 tabs max)
```
┌──────────────────────────────────────┐
│                                      │
│           [Active Screen]            │
│                                      │
├──────┬──────┬──────┬──────┬──────────┤
│ 🏠   │ 📊   │ ➕   │ 📚   │  ⚙️     │
│Today │Goals │Log   │Learn │ More     │
└──────┴──────┴──────┴──────┴──────────┘
```

- **Today** → Daily dashboard (default landing)
- **Goals** → Goal tree view
- **Log** → Quick progress log (floating action button style, always accessible)
- **Learn** → Skills + Resources combined view
- **More** → Life events, weekly review, partners, settings, about

### Desktop (sidebar — always visible)
```
┌────────────┬─────────────────────────────┐
│ Career OS  │                             │
│            │                             │
│ ○ Today    │     [Active Screen]         │
│ ○ Goals    │                             │
│ ○ Skills   │                             │
│ ○ Resources│                             │
│ ○ Check-in │                             │
│            │                             │
│ ────────── │                             │
│ ○ Life     │                             │
│ ○ Review   │                             │
│ ○ Partners │                             │
│ ○ Settings │                             │
│ ○ About    │                             │
└────────────┴─────────────────────────────┘
```

---

## Screen-by-Screen Design

---

### 1. ONBOARDING / DISCOVERY

**When:** First launch (empty DB) or user enters re-discovery mode.

**Layout:** Full-screen chat interface with a progress indicator at the top.

```
┌──────────────────────────────────────────────┐
│  Career OS Setup                             │
│  ████████░░░░░░░░░░  Step 2/7: Skills Audit  │
├──────────────────────────────────────────────┤
│                                              │
│  🤖 Discovery Agent                         │
│  ┌────────────────────────────────────────┐  │
│  │ You said you know Python well.         │  │
│  │ Let me probe a bit deeper:             │  │
│  │                                        │  │
│  │ Can you write async code?              │  │
│  │ Have you built a package others use?   │  │
│  │ Have you contributed to open source?   │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │ 🔍 Searching: "AI Researcher roles    │  │
│  │    in Hyderabad"...                    │  │
│  │    Found 47 results                    │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  👤 You                                      │
│  ┌────────────────────────────────────────┐  │
│  │ Yes I can write async, but I struggle  │  │
│  │ with complex patterns like...          │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  ┌──────────────────────────────────┐  [Send]│
│  │ Type your response...            │        │
│  └──────────────────────────────────┘        │
│                                              │
│  [Pause & Resume Later]                      │
└──────────────────────────────────────────────┘
```

**Key elements:**
- Progress bar: "Step 2/7 — Skills Audit" (clickable to see all steps)
- Agent messages styled distinctly from user messages
- Web search results appear inline as collapsible cards
- "Pause & Resume Later" button always visible
- On mobile: full-screen, keyboard pushes content up naturally
- Profile/skill updates happen silently (small toast: "Updated: Python skill assessed")

---

### 2. DAILY DASHBOARD ("Today")

**When:** Default landing screen after onboarding.

This is the screen you see every morning. It answers: "What should I do today and how am I doing?"

```
┌──────────────────────────────────────────────┐
│  Good morning, Ayan           Fri, Jun 13    │
├──────────────────────────────────────────────┤
│                                              │
│  📊 Pace Summary              ● On Track    │
│  ┌────────────────────────────────────────┐  │
│  │ 6mo goal: ML Foundations    ████░░ 62% │  │
│  │ Monthly: PyTorch proficiency ███░░░ 48% │  │
│  │ Weekly: Attention mechanism  ██░░░░ 30% │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  📋 Today's Tasks                            │
│  ┌────────────────────────────────────────┐  │
│  │ 1. Implement scaled dot-product        │  │
│  │    attention in transformer.py         │  │
│  │    → Week → Month → 6mo ML            │  │
│  │    ⏱ 60 min · 🎯 PyTorch              │  │
│  │    📖 Continue from fast.ai Lecture 5  │  │
│  ├────────────────────────────────────────┤  │
│  │ 2. Read "Attention Is All You Need"    │  │
│  │    sections 3.1-3.3, take notes        │  │
│  │    → Week → Month → 6mo ML            │  │
│  │    ⏱ 45 min · 🎯 Paper Reading        │  │
│  ├────────────────────────────────────────┤  │
│  │ 3. Review PR for KnowledgeHub RAG      │  │
│  │    retrieval pipeline                  │  │
│  │    → Week → Month → Backend            │  │
│  │    ⏱ 30 min · 🎯 Code Review          │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  ⚠️ Flagged                                  │
│  ┌────────────────────────────────────────┐  │
│  │ Linear Algebra refresh is 2 weeks      │  │
│  │ behind. Consider: dedicate Saturday    │  │
│  │ morning to a focused catch-up session. │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  🌊 Active Life Event                        │
│  ┌────────────────────────────────────────┐  │
│  │ Hectic work sprint (since Jun 10)      │  │
│  │ Capacity: 40% · Tasks adjusted ✓      │  │
│  └────────────────────────────────────────┘  │
│                                              │
│        [ Log Progress ]                      │
│                                              │
└──────────────────────────────────────────────┘
```

**Key elements:**
- Greeting with date
- Pace summary: top 3 most relevant goals with visual progress bars + pace color
- Today's 3 tasks: each shows goal chain, time estimate, skill targeted, resource reference
- Flagged goals: only shown if something is significantly behind
- Active life events: only shown if one is active
- Big "Log Progress" CTA button at the bottom

**Desktop enhancement:** Two-column layout. Tasks on the left, pace summary + flags on the right.

---

### 3. DAILY CHECK-IN / PROGRESS LOG

**When:** User taps "Log Progress" or at end of day.

**Two modes:**
1. **Quick log:** Slide progress on each task, submit (30 seconds)
2. **Coach mode:** After logging, the coach asks about what you DIDN'T do

```
┌──────────────────────────────────────────────┐
│  Daily Check-in                 Jun 13       │
├──────────────────────────────────────────────┤
│                                              │
│  What did you work on today?                 │
│                                              │
│  ☑ Task 1: Implement attention      ✓ Done  │
│     Progress: ████████████░░░  75%           │
│     Time spent: [60] min                     │
│     Notes: [Got through QKV, stuck on mask]  │
│                                              │
│  ☐ Task 2: Read paper              ✗ Skip   │
│     Reason: [Work emergency came up    ▼]    │
│     Options: work_emergency | no_time |      │
│              not_motivated | blocked |        │
│              forgot | reprioritized          │
│                                              │
│  ☑ Task 3: Review PR               ✓ Done   │
│     Progress: ████████████████  100%         │
│     Time spent: [25] min                     │
│                                              │
│  Energy level today:  ○○●○○  (3/5)          │
│                                              │
│        [ Submit & Get Feedback ]             │
│                                              │
├──────────────────────────────────────────────┤
│  🤖 Coach Feedback                           │
│  ┌────────────────────────────────────────┐  │
│  │ You skipped the paper reading for the  │  │
│  │ 3rd time this week. Pattern detected.  │  │
│  │                                        │  │
│  │ All 3 times were work emergencies.     │  │
│  │                                        │  │
│  │ Recommendation: Block 6-7am for paper  │  │
│  │ reading BEFORE work starts. Your peak  │  │
│  │ hours are morning — use that window    │  │
│  │ before emergencies can hit.            │  │
│  │                                        │  │
│  │ Skill signal: Your attention impl      │  │
│  │ shows PyTorch is developing faster     │  │
│  │ than assessed (self: 5 → evidence      │  │
│  │ suggests 6+). Nice work.              │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  Was this feedback helpful?  [👍] [👎]       │
└──────────────────────────────────────────────┘
```

**Key elements:**
- Each task: checkbox (done/skip) + progress slider + time spent + notes
- Skip reason: dropdown with common reasons (tracked for pattern detection)
- Energy level: simple 1-5 selector
- After submit: coach feedback appears inline
- Feedback reaction: thumbs up/down (used to improve coach prompts over time)

---

### 4. GOAL TREE VIEW

**When:** User navigates to Goals tab.

**Two view modes:** Tree (default) and Flat list.

```
┌──────────────────────────────────────────────┐
│  Goal Tree          [Tree ▼] [+ Add Goal]    │
├──────────────────────────────────────────────┤
│                                              │
│  ▼ 🎯 AI Researcher (2yr)          ███░ 35% │
│  │  ● On Track · Jun 2028 · 748 days left   │
│  │                                           │
│  │  ▼ 📘 ML Theory Foundation (1yr)  ██░ 28% │
│  │  │  ● Slightly Behind · -0.08            │
│  │  │                                        │
│  │  │  ▼ 🧮 ML Fundamentals (6mo)   ███ 62% │
│  │  │  │  ● On Track                        │
│  │  │  │  Skills: PyTorch, LinAlg, Prob      │
│  │  │  │                                     │
│  │  │  │  ► PyTorch Proficiency (3mo)  48%   │
│  │  │  │  ► Paper Reading Habit (3mo)  35%   │
│  │  │  │                                     │
│  │  │  ► Research Skills (6mo)       ██ 18%  │
│  │  │     ● Behind · -0.12                   │
│  │  │                                        │
│  │  ▼ 🔧 Backend Fundamentals (1yr) ██░ 22% │
│  │     ● On Track                            │
│  │     ► Systems Design (6mo)         25%    │
│  │     ► Database Internals (6mo)     18%    │
│                                              │
│  ─── Collapsed nodes: tap ► to expand ───    │
│                                              │
└──────────────────────────────────────────────┘
```

**Clicking a goal node opens a detail panel:**

```
┌──────────────────────────────────────────────┐
│  ← Back to Tree                              │
│                                              │
│  PyTorch Proficiency                         │
│  3-month goal · Mar 15 – Jun 15, 2026       │
│                                              │
│  Progress  ████████░░░░░░░  48%              │
│  Expected  ████████████░░░  78%              │
│  Pace      ● Behind (-0.30)                  │
│  Original deadline: Jun 15 (unchanged)       │
│                                              │
│  ── Skills ──                                │
│  🟢 Python (7/10)     🔵 PyTorch (5/10)     │
│  🔴 CUDA basics (gap)                        │
│                                              │
│  ── Resources ──                             │
│  📖 fast.ai Part 1    ████░░ 4/7 lectures    │
│  📖 PyTorch docs       ██░░░ started         │
│                                              │
│  ── Pace Trend (last 4 weeks) ──             │
│  [mini sparkline chart showing pace_delta]   │
│                                              │
│  ── Children ──                              │
│  ► Week 1: fast.ai L1-4         ✓ Complete   │
│  ► Week 2: Attention mechanism   In progress │
│  ► Week 3: ...                   Not started │
│                                              │
│  [Edit Goal] [Pause] [Replan This Branch]    │
│                                              │
└──────────────────────────────────────────────┘
```

---

### 5. SKILL INVENTORY

**When:** User navigates to Skills.

**Two tabs:** "Skills I Have" and "Skills I Need" (gaps).

```
┌──────────────────────────────────────────────┐
│  Skills          [I Have] [I Need] [+ Add]   │
├──────────────────────────────────────────────┤
│                                              │
│  ── Programming ──                           │
│  ┌────────────────────────────────────────┐  │
│  │ Python              Self: 7  Agent: 6  │  │
│  │ ████████████████████████████░░░        │  │
│  │ "Strong in FastAPI, weak in async"     │  │
│  │ Market: 🟢 High demand                │  │
│  │ Linked: 4 goals · 2 resources         │  │
│  └────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────┐  │
│  │ PyTorch             Self: 5  Agent: 4  │  │
│  │ ██████████████████░░░░░░░░░░░░        │  │
│  │ 🔵 Learning · fast.ai L5 of 7         │  │
│  │ Market: 🟢 High demand                │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  ── Math ──                                  │
│  ┌────────────────────────────────────────┐  │
│  │ Linear Algebra      Self: 4  Agent: 3  │  │
│  │ ████████████░░░░░░░░░░░░░░░░░░        │  │
│  │ 🟡 Target · Prerequisite for ML       │  │
│  │ Market: 🟡 Medium demand              │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  [I Need] tab shows:                         │
│  ┌────────────────────────────────────────┐  │
│  │ 🔴 CUDA Programming        Gap        │  │
│  │ Required for: Advanced PyTorch (6mo)   │  │
│  │ Market: 🟡 Medium · "Niche but valued" │  │
│  │ Prereqs: C++, GPU Architecture         │  │
│  │ [Find Resources]                       │  │
│  └────────────────────────────────────────┘  │
│                                              │
└──────────────────────────────────────────────┘
```

**Clicking a skill opens detail:** assessment history (all changes from `skill_assessments`), linked goals, linked resources, market data, prerequisite graph.

---

### 6. RESOURCE TRACKER

**When:** User navigates to Learn / Resources.

```
┌──────────────────────────────────────────────┐
│  Resources        [All] [Active] [+ Add]     │
├──────────────────────────────────────────────┤
│                                              │
│  📚 In Progress                              │
│  ┌────────────────────────────────────────┐  │
│  │ fast.ai Practical Deep Learning        │  │
│  │ Course · 7 lectures                    │  │
│  │ ████████████████████░░░░░░  5/7        │  │
│  │ Current: Lecture 5 — Collaborative     │  │
│  │ Filtering                              │  │
│  │ 🎯 PyTorch · 📊 ML Foundations        │  │
│  │ [Log Progress] [Open Link ↗]          │  │
│  └────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────┐  │
│  │ Attention Is All You Need (paper)      │  │
│  │ Paper · 15 pages                       │  │
│  │ ██████████░░░░░░░░░░░░░░░░  3/9 sect  │  │
│  │ Current: Section 3.1                   │  │
│  │ 🎯 Paper Reading · 📊 Research Skills │  │
│  │ [Log Progress] [Open Link ↗]          │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  📖 Recommended (not started)                │
│  ┌────────────────────────────────────────┐  │
│  │ 3Blue1Brown: Essence of Linear Algebra │  │
│  │ Video series · 16 episodes             │  │
│  │ Recommended by: Discovery Engine       │  │
│  │ "Your learning style is visual/builder │  │
│  │  — this is the best visual intro"      │  │
│  │ [Start] [Dismiss]                      │  │
│  └────────────────────────────────────────┘  │
│                                              │
└──────────────────────────────────────────────┘
```

---

### 7. LIFE EVENTS MANAGER

```
┌──────────────────────────────────────────────┐
│  Life Events                    [+ Add]      │
├──────────────────────────────────────────────┤
│                                              │
│  🔴 Active                                   │
│  ┌────────────────────────────────────────┐  │
│  │ Hectic Work Sprint                     │  │
│  │ Jun 10 – ongoing                       │  │
│  │ Impact: Reduced capacity (40%)         │  │
│  │ ↑ Accelerated: debugging, system design│  │
│  │ ↓ Decelerated: ML theory, paper reading│  │
│  │ Tasks adjusted: ✓ 3→2 daily tasks      │  │
│  │ [Mark Ended] [Edit]                    │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  📅 Upcoming                                 │
│  ┌────────────────────────────────────────┐  │
│  │ Team offsite travel                    │  │
│  │ Jun 20-23 · Full pause                 │  │
│  │ Plan auto-adjusts on Jun 20            │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  📜 Past events (collapsed by default)       │
│  ► Vacation (May 1-5) · minor impact         │
│                                              │
└──────────────────────────────────────────────┘
```

---

### 8. WEEKLY REVIEW

```
┌──────────────────────────────────────────────┐
│  Weekly Review          Week of Jun 9-13     │
├──────────────────────────────────────────────┤
│                                              │
│  ── This Week's Stats ──                     │
│  Tasks completed: 11/15 (73%)                │
│  Goals touched: 5/8                          │
│  Avg energy: 3.2/5                           │
│  Top skip reason: work emergencies (4x)      │
│                                              │
│  ── Your Answers ──                          │
│  1. What did you complete?                   │
│  [free text area                         ]   │
│                                              │
│  2. What got blocked and why?                │
│  [free text area                         ]   │
│                                              │
│  3. What surprised you?                      │
│  [free text area                         ]   │
│                                              │
│  4. Energy level overall?                    │
│  ○○○●○  (3/5)                                │
│                                              │
│  5. Want to change anything?                 │
│  [free text area                         ]   │
│                                              │
│        [ Submit Review ]                     │
│                                              │
├──────────────────────────────────────────────┤
│  🤖 Reflection Agent                         │
│  ┌────────────────────────────────────────┐  │
│  │ Week summary: Solid coding output but  │  │
│  │ research reading consistently displaced│  │
│  │ by work demands. 4th week of this      │  │
│  │ pattern.                               │  │
│  │                                        │  │
│  │ Suggested changes:                     │  │
│  │ • Extend "Paper Reading" monthly goal  │  │
│  │   by 1 week (deadline feasibility)     │  │
│  │ • Consider: are work emergencies       │  │
│  │   genuinely blocking, or is paper      │  │
│  │   reading being deprioritized?         │  │
│  │                                        │  │
│  │ Next week focus: Paper catch-up sprint │  │
│  └────────────────────────────────────────┘  │
│  [Accept Suggestions] [Modify] [Dismiss]     │
│                                              │
└──────────────────────────────────────────────┘
```

---

### 9. ACCOUNTABILITY PARTNER DASHBOARD (read-only)

**When:** A partner clicks their shareable link.

The partner sees a clean, minimal, read-only view — NO login, NO sign-up.

```
┌──────────────────────────────────────────────┐
│  🎯 Ayan's Career Progress                   │
│  Last updated: Jun 13, 2026                  │
├──────────────────────────────────────────────┤
│                                              │
│  Overall: ● On Track                         │
│                                              │
│  ▼ AI Researcher (2yr)              ███░ 35% │
│  │  ▼ ML Theory (1yr)               ██░ 28%  │
│  │  │  ► ML Fundamentals (6mo)      ███ 62%  │
│  │  │  ► Research Skills (6mo)      ██ 18%   │
│  │  ▼ Backend (1yr)                 ██░ 22%  │
│  │     ► Systems (6mo)              █░ 25%   │
│                                              │
│  ── Activity ──                              │
│  🟢 7-day streak                             │
│  📊 15 tasks completed this week             │
│  📚 2 resources in progress                  │
│                                              │
│  ── This Week ──                             │
│  ✓ Implemented attention mechanism           │
│  ✓ Reviewed 3 PRs at work                    │
│  ✗ Paper reading fell behind                 │
│                                              │
│  Powered by Career OS                        │
└──────────────────────────────────────────────┘
```

**What's shown depends on partner permissions.** This example has: goal tree + progress + daily tasks. If `can_see_skills: false`, the skills section is hidden entirely.

---

### 10. PARTNER MANAGEMENT

```
┌──────────────────────────────────────────────┐
│  Accountability Partners          [+ Add]    │
├──────────────────────────────────────────────┤
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │ Ahmed (Mentor)                 Active  │  │
│  │ Can see: Goals ✓ Progress ✓ Pace ✓    │  │
│  │          Tasks ✗ Skills ✗ Resources ✗ │  │
│  │ Max depth: 3-month goals               │  │
│  │ Link: careeros.app/s/abc123...         │  │
│  │ [Copy Link] [Edit Permissions] [Remove]│  │
│  └────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────┐  │
│  │ Sarah (Friend)                Active   │  │
│  │ Can see: Goals ✓ Progress ✓ Pace ✓    │  │
│  │          Tasks ✓ Skills ✗ Resources ✗ │  │
│  │ Max depth: 1-year goals                │  │
│  │ [Copy Link] [Edit Permissions] [Remove]│  │
│  └────────────────────────────────────────┘  │
│                                              │
└──────────────────────────────────────────────┘
```

---

### 11. SETTINGS

```
┌──────────────────────────────────────────────┐
│  Settings                                    │
├──────────────────────────────────────────────┤
│                                              │
│  ── Schedule ──                              │
│  Morning brief time:    [07:00 ▼]            │
│  End-of-day review:     [21:00 ▼]            │
│  Weekly review day:     [Sunday ▼]           │
│                                              │
│  ── Appearance ──                            │
│  Theme:                 [Dark ▼]             │
│  Accent color:          [Blue ●]             │
│                                              │
│  ── Coach Preferences ──                     │
│  Coach intensity:       [Coach mode ▼]       │
│    Options: Gentle | Probing | Coach mode    │
│                                              │
│  ── Data ──                                  │
│  Export all data (JSON)  [Export]             │
│  Memory changelog        [View Log]          │
│  Schema migrations       [View / Approve]    │
│                                              │
│  ── Integrations (Phase 2) ──                │
│  Telegram:     Not connected  [Connect]      │
│  Obsidian:     Not configured [Setup]        │
│  Notion:       Not connected  [Connect]      │
│                                              │
│  ── Danger Zone ──                           │
│  Reset discovery       [Re-discover →]       │
│                                              │
└──────────────────────────────────────────────┘
```

---

### 12. ABOUT / HOW TO USE

Accessible from the More menu (mobile) or sidebar (desktop). This is the self-documentation screen.

```
┌──────────────────────────────────────────────┐
│  About Career OS                             │
├──────────────────────────────────────────────┤
│                                              │
│  Career OS is your personal career operating │
│  system. It helps you go from vague career   │
│  intentions to a concrete, tracked plan.     │
│                                              │
│  ── How It Works ──                          │
│                                              │
│  1. DISCOVER                                 │
│     The AI asks deep questions to understand │
│     your skills, aspirations, and constraints│
│     It searches the job market and helps you │
│     explore 2-3 career paths before you      │
│     commit to one.                           │
│                                              │
│  2. PLAN                                     │
│     Your chosen path becomes a cascading     │
│     goal tree: 2yr → 1yr → 6mo → 3mo →     │
│     monthly → weekly → daily tasks.          │
│     Each goal links to skills it develops.   │
│                                              │
│  3. EXECUTE                                  │
│     Every morning: 3 tasks for today.        │
│     Every evening: log what you did.         │
│     The coach asks what you DIDN'T do and    │
│     helps you understand why.                │
│                                              │
│  4. ADAPT                                    │
│     Life happens. Log events (travel, work   │
│     sprints, illness) and the system adjusts │
│     expectations instead of penalizing you.  │
│     Timelines stretch. Tasks shift.          │
│                                              │
│  5. REFLECT                                  │
│     Weekly reviews surface patterns. Monthly │
│     replans adjust the big picture. The plan │
│     evolves with you.                        │
│                                              │
│  ── Key Concepts ──                          │
│                                              │
│  Pace Delta: How far ahead or behind you are │
│  vs where you should be by today. Green =    │
│  ahead, red = behind.                        │
│                                              │
│  Skill Status:                               │
│  🟢 Have — you can do this                   │
│  🔵 Learning — actively developing           │
│  🟣 Target — needed, not started             │
│  🔴 Gap — needed, you lack it                │
│                                              │
│  Life Events: Tell the system when life       │
│  changes. It adjusts plans instead of        │
│  showing you as "behind."                    │
│                                              │
│  ── Version ──                               │
│  Career OS v0.1.0                            │
│  github.com/ayan/career-os                   │
│                                              │
└──────────────────────────────────────────────┘
```

---

### 13. CONFLICT ALERTS (Inline, not a separate page)

Conflicts appear as alert banners on relevant screens:

```
┌──────────────────────────────────────────────┐
│ ⚠️ Time Conflict Detected                    │
│ Your weekly goals need 25hrs but you have    │
│ 15hrs available.                             │
│                                              │
│ Suggested: Defer "Read distributed systems   │
│ book" by 2 weeks.                            │
│                                              │
│ [Accept] [See Alternatives] [Dismiss]        │
└──────────────────────────────────────────────┘
```

---

---

# TERMINAL TUI (Textual)

A full terminal UI for power users who prefer the command line. Built with Python's **Textual** framework — rich, interactive, mouse-supported, runs in any terminal.

---

## Why Textual (not Click/Typer CLI)

- Textual gives you a real dashboard in the terminal, not just text output
- Mouse support, scrolling, focus, tabs — feels like an app
- Runs over SSH (use Career OS on your VPS from any machine)
- Same data, same API — it's just another frontend

## TUI Screens

### Main Dashboard
```
╔══════════════════════════════════════════════════════════╗
║  Career OS                              Fri Jun 13 2026 ║
╠══════════════════════════════════════════════════════════╣
║                                                         ║
║  ┌─ Pace ──────────────────────┐  ┌─ Flagged ────────┐ ║
║  │ ML Foundations    ████░ 62% │  │ ⚠ LinAlg: -0.30  │ ║
║  │ PyTorch           ███░░ 48% │  │                   │ ║
║  │ Backend           ██░░░ 22% │  │                   │ ║
║  └─────────────────────────────┘  └───────────────────┘ ║
║                                                         ║
║  ┌─ Today's Tasks ─────────────────────────────────────┐║
║  │ [1] Implement attention mechanism    60m  PyTorch   │║
║  │ [2] Read paper sections 3.1-3.3      45m  Research  │║
║  │ [3] Review KnowledgeHub PR           30m  Backend   │║
║  └─────────────────────────────────────────────────────┘║
║                                                         ║
║  [L]og progress  [G]oals  [S]kills  [R]eview  [Q]uit   ║
╚══════════════════════════════════════════════════════════╝
```

### Quick Log (Interactive)
```
╔══════════════════════════════════════════════════════════╗
║  Log Progress                                           ║
╠══════════════════════════════════════════════════════════╣
║                                                         ║
║  Task 1: Implement attention mechanism                  ║
║  Status: [✓ Done] [ ] Skipped                          ║
║  Progress: ██████████████░░ 75% [←→ to adjust]         ║
║  Time: 60 min                                           ║
║  Notes: > Got through QKV, stuck on masking _           ║
║                                                         ║
║  Task 2: Read paper sections 3.1-3.3                   ║
║  Status: [ ] Done [✓ Skipped]                          ║
║  Reason: [work_emergency ▼]                            ║
║                                                         ║
║  Energy: ○○●○○ 3/5                                     ║
║                                                         ║
║  [Enter] Submit    [Esc] Cancel                         ║
╚══════════════════════════════════════════════════════════╝
```

### Goal Tree (Expandable)
```
╔══════════════════════════════════════════════════════════╗
║  Goal Tree                                   [Q]uit     ║
╠══════════════════════════════════════════════════════════╣
║                                                         ║
║  ▼ 🎯 AI Researcher (2yr)              ███░░░░░ 35%    ║
║  │  ▼ ML Theory (1yr)                  ██░░░░░░ 28%    ║
║  │  │  ▼ ML Fundamentals (6mo)         █████░░░ 62%    ║
║  │  │  │  ► PyTorch (3mo)              ████░░░░ 48%    ║
║  │  │  │  ► Paper Reading (3mo)        ███░░░░░ 35%    ║
║  │  │  ► Research Skills (6mo)         ██░░░░░░ 18%    ║
║  │  ▼ Backend (1yr)                    ██░░░░░░ 22%    ║
║  │     ► Systems (6mo)                 ██░░░░░░ 25%    ║
║  │     ► Databases (6mo)               █░░░░░░░ 18%    ║
║                                                         ║
║  [↑↓] Navigate  [Enter] Details  [←→] Collapse/Expand  ║
╚══════════════════════════════════════════════════════════╝
```

### CLI Quick Commands (for scripting / ultra-fast logging)

In addition to the TUI, simple CLI commands remain available:

```bash
# Quick log
career log --goal "pytorch-3mo" --progress 0.75 --signal on_track --notes "attention done"

# View today's brief
career today

# Add life event
career event --type travel --start 2026-06-20 --end 2026-06-23 --impact full_pause

# Log resource progress
career resource --id "fastai" --completed 5 --of 7

# View skill gaps
career skills --gaps

# Export data
career export --format json --output career-backup.json
```

---

---

# TELEGRAM BOT UI (Phase 2)

The Telegram bot is the interaction surface for when you're on the go and don't want to open the app.

### Morning Brief (pushed notification)
```
🌅 Good morning, Ayan!

📊 Pace: On Track overall
  ML Foundations: 62% (on track)
  PyTorch: 48% (slightly behind)

📋 Today's Tasks:
1. Implement attention mechanism (60m) → PyTorch
2. Read paper 3.1-3.3 (45m) → Research
3. Review PR (30m) → Backend

⚠️ LinAlg is 2 weeks behind

Reply /log when done
```

### Quick Log
```
You: /log
Bot: What did you complete today?
     1. Attention mechanism
     2. Paper reading
     3. PR review
     Reply with numbers (e.g. "1 3") or "all"

You: 1 3
Bot: Got it. Tasks 1 & 3 done.
     You skipped: Paper reading
     Why? Reply: work | time | motivation | blocked | other

You: work
Bot: 📝 Logged. Pattern: 3rd skip this week (all work-related).
     Consider: Block 6-7am for reading before work starts.

     Energy today? (1-5)

You: 3
Bot: ✓ Logged. See you tomorrow! 🎯
```

### Life Event
```
You: /event travel 4 days
Bot: 📅 Travel event logged (Jun 14-17)
     Impact: Full pause on all goals
     ✓ Pace expectations adjusted
     ✓ Tomorrow's brief will skip task assignments
```

---

---

# UI BUILD APPROACH

## Phase 0 UI (during onboarding build)
- Discovery conversation screen only
- Progress indicator (Step X/7)
- Basic responsive layout (mobile + desktop)
- ~4 hours

## Phase 1 UI (after backend agents are working)
- All 12 screens listed above
- PWA setup (installable, offline-capable)
- Terminal TUI (Textual)
- About / How to Use page
- ~12-16 hours total

## Phase 2 UI
- Galaxy/spatial goal explorer (React Flow)
- Skill dependency graph visualization
- Pace trend charts (Recharts)
- Feed display (nightly brief)
- Telegram bot interactions
- ~10-14 hours

---

## UI Principles Checklist (use during build)

- [ ] Can a new user understand this screen without instructions?
- [ ] Does the mobile version work with one thumb?
- [ ] Is the most important information visible without scrolling?
- [ ] Does the color coding (pace indicators) render correctly in both themes?
- [ ] Can the entire daily loop complete in under 3 minutes?
- [ ] Does every action have immediate visual feedback?
- [ ] Are destructive actions (delete, reset) behind a confirmation?
- [ ] Is the About page accessible from every screen?
