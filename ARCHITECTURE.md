# Forge — Architecture Document

### _From Vibe Coder to System Architect: A Complete CS Mastery Platform_

---

## 1. Project Overview

**Forge** is a self-paced, text-first computer science mastery platform built for working software engineers who want to close every gap in their knowledge — from frontend basics to distributed systems, DSA, AI/ML, DevOps, and beyond. It is not a video course. It is not a bootcamp. It is a structured, navigable knowledge system that reads like a textbook but thinks like a tutor.

Every concept is broken into digestible pages. Every page has a TTS reader. Every session is tracked. Progress is visible. Consistency is rewarded. Weakness is surfaced, not buried.

**Target user:** Dheeraj. SDE-2 with 4 years experience who can write code but wants to _own_ every concept behind it.

**Goal:** 200–250 hours of deep engagement across 20 tracks, 180+ modules, 1,500+ pages, and 200 DSA problems. By the end, you should be hireable at any product company, FAANG equivalent, or AI startup on the planet — and be able to hold a credible technical conversation on anything from JVM garbage collection to distributed consensus to transformer architecture.

---

## 2. Project Name Rationale

**Forge** — because a forge is where raw material is shaped into something precise and powerful under sustained heat and pressure. You're not passively watching. You're being forged.

---

## 3. Tech Stack

| Layer      | Technology                                                      | Reason                                                                         |
| ---------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Frontend   | Next.js 14 (App Router) + Tailwind CSS                          | SSR for fast page loads, file-based routing maps perfectly to course structure |
| Backend    | Spring Boot 3.x                                                 | Your core stack. REST APIs for content, progress, auth, intelligence layer     |
| Database   | PostgreSQL                                                      | Relational structure fits course hierarchy and all learning signal storage     |
| Cache      | Redis                                                           | Session caching, leaderboard/streak reads, rate limiting                       |
| Auth       | Spring Security + JWT (Access + Refresh tokens)                 | Stateless, scalable                                                            |
| TTS        | Web Speech API (browser-native) + Google Cloud TTS fallback     | Free for most users; Cloud TTS for quality/offline edge                        |
| Search     | PostgreSQL Full-Text Search (Phase 1) → Elasticsearch (Phase 2) | Start simple, scale later                                                      |
| Storage    | GCP Cloud Storage                                               | Profile images, exported notes (future)                                        |
| Hosting    | GCP Cloud Run (backend) + Vercel (frontend)                     | Serverless, scales to zero                                                     |
| CI/CD      | GitHub Actions                                                  | Build → Test → Deploy pipeline                                                 |
| Monitoring | GCP Cloud Logging + Spring Actuator                             | Observability from day one                                                     |

---

## 4. System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                          CLIENT                             │
│   Next.js 14  (Vercel)                                      │
│   - Course Reader UI          - Depth Mode Switcher         │
│   - Progress Dashboard        - Execution Layer UI          │
│   - DSA Problem Viewer        - Weak Area Panel             │
│   - Heatmap / Streak Tracker  - Recall Check UI             │
│   - TTS Engine (Web Speech)   - Thinking Validation UI      │
│   - Failure Scenario Viewer   - Structured Output Editor    │
│   - Constraint Mode Timer     - Concept Graph Panel         │
└────────────────────────┬────────────────────────────────────┘
                         │ HTTPS / REST
┌────────────────────────▼────────────────────────────────────┐
│                      API GATEWAY                            │
│   Spring Boot 3.x  (GCP Cloud Run)                          │
│   - Auth Controller (JWT)                                   │
│   - Course Controller                                       │
│   - Progress Controller                                     │
│   - DSA Controller                                          │
│   - Analytics Controller                                    │
│   - Intelligence Controller                                 │
│   - Execution Controller                                    │
│   - Validation Controller     ← Thinking Validation Layer   │
│   - Graph Controller          ← Concept Graph Layer         │
│   - Failure Controller        ← Failure Simulation Layer    │
│   - Output Controller         ← Structured Output Layer     │
└──────────┬─────────────────────────────┬────────────────────┘
           │                             │
┌──────────▼──────────┐     ┌────────────▼─────────────┐
│    PostgreSQL       │     │        Redis             │
│  (GCP Cloud SQL)    │     │  (GCP Memorystore)       │
│  - Users            │     │  - JWT blocklist         │
│  - Course content   │     │  - Streak cache          │
│  - Progress logs    │     │  - Weak topic cache      │
│  - DSA problems     │     │  - Rate limiting         │
│  - Learning signals │     │  - Recall queue (sorted) │
│  - Recall queue     │     │  - Constraint timers     │
│  - Concept mastery  │     └──────────────────────────┘
│  - Execution tasks  │
│  - Concept graph    │
│  - Failure scenarios│
│  - Output artifacts │
│  - Thinking signals │
└─────────────────────┘
```

The architecture is still a single layered backend. What changes is what the backend _knows_ and _does_ — it moves from a passive data store to an active learning engine.

---

## 5. Database Schema

### 5.1 Users & Auth

```sql
CREATE TABLE users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email         VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  display_name  VARCHAR(100),
  avatar_url    VARCHAR(500),
  created_at    TIMESTAMPTZ DEFAULT NOW(),
  last_login    TIMESTAMPTZ,
  is_active     BOOLEAN DEFAULT TRUE
);

CREATE TABLE refresh_tokens (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID REFERENCES users(id) ON DELETE CASCADE,
  token_hash  VARCHAR(255) NOT NULL,
  expires_at  TIMESTAMPTZ NOT NULL,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

### 5.2 Course Content Hierarchy

```
Track → Module → Topic → Page
```

```sql
CREATE TABLE tracks (
  id          SERIAL PRIMARY KEY,
  slug        VARCHAR(100) UNIQUE NOT NULL,  -- e.g. 'backend', 'dsa'
  title       VARCHAR(200) NOT NULL,
  description TEXT,
  icon        VARCHAR(50),
  order_index INT NOT NULL,
  is_active   BOOLEAN DEFAULT TRUE
);

CREATE TABLE modules (
  id          SERIAL PRIMARY KEY,
  track_id    INT REFERENCES tracks(id),
  slug        VARCHAR(100) NOT NULL,
  title       VARCHAR(200) NOT NULL,
  description TEXT,
  order_index INT NOT NULL,
  est_minutes INT,
  UNIQUE(track_id, slug)
);

CREATE TABLE topics (
  id          SERIAL PRIMARY KEY,
  module_id   INT REFERENCES modules(id),
  slug        VARCHAR(100) NOT NULL,
  title       VARCHAR(200) NOT NULL,
  order_index INT NOT NULL,
  UNIQUE(module_id, slug)
);

CREATE TABLE pages (
  id            SERIAL PRIMARY KEY,
  topic_id      INT REFERENCES topics(id),
  slug          VARCHAR(100) NOT NULL,
  title         VARCHAR(200) NOT NULL,
  content_simple  TEXT NOT NULL,            -- Plain explanation (default)
  content_deep    TEXT,                     -- Internals, tradeoffs, nuance
  content_system  TEXT,                     -- Production context, failure modes
  has_code        BOOLEAN DEFAULT FALSE,
  order_index     INT NOT NULL,
  word_count      INT,
  tts_text        TEXT,                     -- Pre-processed TTS version
  UNIQUE(topic_id, slug)
);
```

> `content_simple`, `content_deep`, and `content_system` are the three depth layers. A page always has a simple version. Deep and system versions are optional and populated progressively.

### 5.3 Progress Tracking

```sql
CREATE TABLE user_page_progress (
  id              SERIAL PRIMARY KEY,
  user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
  page_id         INT REFERENCES pages(id),
  completed_at    TIMESTAMPTZ DEFAULT NOW(),
  read_count      INT DEFAULT 1,
  depth_reached   VARCHAR(10) DEFAULT 'simple',  -- 'simple' | 'deep' | 'system'
  recall_score    SMALLINT,                       -- 0–4, set after recall check
  last_recalled   TIMESTAMPTZ,
  UNIQUE(user_id, page_id)
);

CREATE TABLE daily_activity (
  id              SERIAL PRIMARY KEY,
  user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
  date            DATE NOT NULL,
  pages_read      INT DEFAULT 0,
  minutes         INT DEFAULT 0,
  deep_reads      INT DEFAULT 0,                 -- Pages where depth_reached >= 'deep'
  recall_checks   INT DEFAULT 0,                 -- Recall checks completed today
  UNIQUE(user_id, date)
);
```

### 5.4 Learning Intelligence — Concept Mastery

This table is the core of the intelligence layer. It stores a per-topic mastery signal derived from reading behavior, recall performance, and time-since-engagement. It does not require ML — it is a computed signal updated on every meaningful event.

```sql
CREATE TABLE user_topic_mastery (
  id               SERIAL PRIMARY KEY,
  user_id          UUID REFERENCES users(id) ON DELETE CASCADE,
  topic_id         INT REFERENCES topics(id),
  pages_completed  INT DEFAULT 0,
  pages_total      INT NOT NULL,
  avg_recall_score NUMERIC(3,2) DEFAULT NULL,    -- null until first recall
  depth_reached    VARCHAR(10) DEFAULT 'none',   -- 'none' | 'simple' | 'deep' | 'system'
  mastery_level    VARCHAR(20) DEFAULT 'unseen', -- 'unseen' | 'in_progress' | 'completed' | 'mastered' | 'weak'
  last_engaged     TIMESTAMPTZ,
  updated_at       TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, topic_id)
);
```

**Mastery level transitions:**

- `unseen` → `in_progress` when the first page in the topic is read
- `in_progress` → `completed` when all pages are read
- `completed` → `mastered` when all pages are read at `deep` or higher depth AND avg recall score ≥ 3.0
- Any state → `weak` when recall score falls below 2.0 or topic hasn't been engaged in 21+ days after being completed

The `weak` signal is the most important output this table produces. It is what drives adaptive re-routing.

### 5.5 Recall System

Recall checks are short, frictionless verification moments at the end of a topic. They are not quizzes. They are self-assessments that require the user to surface knowledge from memory before confirming.

```sql
CREATE TABLE recall_prompts (
  id           SERIAL PRIMARY KEY,
  topic_id     INT REFERENCES topics(id),
  prompt_text  TEXT NOT NULL,              -- e.g. "Explain the difference between linearizability and sequential consistency without looking."
  prompt_type  VARCHAR(20) NOT NULL,       -- 'explain' | 'compare' | 'trace' | 'debug'
  UNIQUE(topic_id, prompt_text)
);

CREATE TABLE user_recall_log (
  id           SERIAL PRIMARY KEY,
  user_id      UUID REFERENCES users(id) ON DELETE CASCADE,
  topic_id     INT REFERENCES topics(id),
  prompt_id    INT REFERENCES recall_prompts(id),
  score        SMALLINT NOT NULL CHECK (score BETWEEN 0 AND 4),
  -- 0 = blank, 1 = vague, 2 = partial, 3 = correct, 4 = fluent
  attempted_at TIMESTAMPTZ DEFAULT NOW()
);
```

The recall flow is: finish all pages in a topic → system surfaces 1–2 prompts → user reflects and self-scores → mastery signal is updated. This prevents false completion — marking pages read without internalizing the content.

### 5.6 DSA Problems

```sql
CREATE TABLE dsa_categories (
  id    SERIAL PRIMARY KEY,
  name  VARCHAR(100) NOT NULL,
  slug  VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE dsa_algorithms (
  id               SERIAL PRIMARY KEY,
  category_id      INT REFERENCES dsa_categories(id),
  slug             VARCHAR(100) UNIQUE NOT NULL,
  title            VARCHAR(200) NOT NULL,
  concept          TEXT NOT NULL,
  time_complexity  VARCHAR(100),
  space_complexity VARCHAR(100),
  use_cases        TEXT,
  order_index      INT
);

CREATE TABLE dsa_problems (
  id                   SERIAL PRIMARY KEY,
  algorithm_id         INT REFERENCES dsa_algorithms(id),
  slug                 VARCHAR(100) UNIQUE NOT NULL,
  title                VARCHAR(200) NOT NULL,
  difficulty           VARCHAR(10) CHECK (difficulty IN ('Easy', 'Medium', 'Hard')),
  problem_statement    TEXT NOT NULL,
  constraints          TEXT,
  examples             JSONB,
  hint                 TEXT,
  solution_explanation TEXT NOT NULL,
  solution_java        TEXT,
  solution_python      TEXT,
  tags                 TEXT[],
  pattern_tags         TEXT[],   -- e.g. ['two-pointers', 'sliding-window']
  leetcode_link        VARCHAR(500)
);

CREATE TABLE user_dsa_progress (
  id              SERIAL PRIMARY KEY,
  user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
  problem_id      INT REFERENCES dsa_problems(id),
  status          VARCHAR(20) CHECK (status IN ('unseen', 'attempted', 'solved', 'revisit')),
  solve_duration  INT,       -- seconds taken (approximate, from frontend timer)
  solved_at       TIMESTAMPTZ,
  notes           TEXT,
  UNIQUE(user_id, problem_id)
);
```

### 5.7 DSA Pattern Weakness

The DSA intelligence layer tracks weakness at the pattern level, not the problem level. Knowing you got 3 problems wrong means nothing. Knowing you consistently fail on _sliding window with variable conditions_ means everything.

```sql
CREATE TABLE user_dsa_pattern_signal (
  id              SERIAL PRIMARY KEY,
  user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
  pattern_tag     VARCHAR(100) NOT NULL,        -- e.g. 'sliding-window'
  attempted       INT DEFAULT 0,
  solved          INT DEFAULT 0,
  avg_duration    INT,                          -- average solve time in seconds
  weakness_score  NUMERIC(4,2) DEFAULT 0.0,    -- computed: higher = weaker
  updated_at      TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, pattern_tag)
);
```

Weakness score is computed as: `(1 - solve_rate) * recency_weight`. Problems attempted but never solved, or solved very slowly, contribute more. This score drives the DSA recommendation engine.

### 5.8 Bookmarks & Notes

```sql
CREATE TABLE bookmarks (
  id         SERIAL PRIMARY KEY,
  user_id    UUID REFERENCES users(id) ON DELETE CASCADE,
  page_id    INT REFERENCES pages(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, page_id)
);

CREATE TABLE user_notes (
  id         SERIAL PRIMARY KEY,
  user_id    UUID REFERENCES users(id) ON DELETE CASCADE,
  page_id    INT REFERENCES pages(id),
  content    TEXT NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 5.9 Execution Tasks (Enhanced)

```sql
CREATE TABLE execution_tasks (
  id                SERIAL PRIMARY KEY,
  topic_id          INT REFERENCES topics(id),
  title             VARCHAR(200) NOT NULL,
  description       TEXT NOT NULL,             -- What to build / apply
  task_type         VARCHAR(30) NOT NULL,      -- 'implement' | 'debug' | 'trace' | 'design' | 'diagnose'
  expected_outcome  TEXT NOT NULL,             -- What "done" looks like
  reasoning_criteria TEXT,                     -- What good thinking includes (checklist of signals)
  common_mistakes   TEXT,                      -- Typical wrong approaches — shown AFTER submission
  minimum_response_length INT DEFAULT 100,     -- Minimum chars to discourage shallow completion
  is_required       BOOLEAN DEFAULT FALSE,     -- If true, topic is not 'mastered' without it
  time_suggestion   INT                        -- Suggested minutes (used in constraint mode)
);

CREATE TABLE user_execution_log (
  id               SERIAL PRIMARY KEY,
  user_id          UUID REFERENCES users(id) ON DELETE CASCADE,
  task_id          INT REFERENCES execution_tasks(id),
  status           VARCHAR(20) CHECK (status IN ('pending', 'attempted', 'skipped', 'done')),
  self_assessment  TEXT,                     -- Brief note from the user on what they built
  time_spent       INT,                      -- Actual time in seconds (frontend timer)
  engagement_depth VARCHAR(20) DEFAULT 'unknown', -- 'shallow' | 'moderate' | 'deep' | 'unknown'
  skipped_reason   TEXT,                     -- If skipped, why? Makes avoidance visible
  completed_at     TIMESTAMPTZ,
  UNIQUE(user_id, task_id)
);
```

> `engagement_depth` is computed from `time_spent` vs `time_suggestion` and `self_assessment` length. If time spent < 30% of suggestion or response is under minimum length, depth is `shallow`. This is surfaced on the dashboard — not as punishment, but as visibility. The user sees where they went deep vs where they skimmed.

### 5.10 Thinking Validation

The Thinking Validation Layer captures structured reasoning from the user and compares it against expected reasoning patterns authored for each topic. It does not auto-grade. It shows the user where their thinking diverges from expected reasoning.

```sql
CREATE TABLE reasoning_expectations (
  id              SERIAL PRIMARY KEY,
  topic_id        INT REFERENCES topics(id),
  prompt_text     TEXT NOT NULL,              -- e.g. "Why does eventual consistency exist? What problem does it solve?"
  expected_points TEXT[] NOT NULL,            -- Key reasoning elements the answer should touch
                                              -- e.g. ['network partitions', 'availability tradeoff', 'CAP theorem']
  reasoning_type  VARCHAR(30) NOT NULL,       -- 'causal' | 'tradeoff' | 'structural' | 'comparative'
  anti_patterns   TEXT[],                     -- Common wrong reasoning to flag
                                              -- e.g. ['eventual consistency is faster', 'it means data is always correct eventually']
  difficulty      VARCHAR(10) DEFAULT 'medium',  -- 'easy' | 'medium' | 'hard'
  UNIQUE(topic_id, prompt_text)
);

CREATE TABLE user_reasoning_log (
  id                SERIAL PRIMARY KEY,
  user_id           UUID REFERENCES users(id) ON DELETE CASCADE,
  expectation_id    INT REFERENCES reasoning_expectations(id),
  user_response     TEXT NOT NULL,            -- The user's written reasoning
  points_hit        TEXT[],                   -- Which expected points were addressed (self-checked or keyword-matched)
  points_missed     TEXT[],                   -- Which expected points were not addressed
  anti_patterns_triggered TEXT[],             -- Which anti-patterns were detected in the response
  confidence_before SMALLINT CHECK (confidence_before BETWEEN 1 AND 5),  -- How confident before seeing feedback
  confidence_after  SMALLINT CHECK (confidence_after BETWEEN 1 AND 5),   -- How confident after reflection
  submitted_at      TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, expectation_id, submitted_at)
);
```

> **How validation works (without ML):**
> 1. User writes their reasoning in a free-form text area.
> 2. System performs lightweight keyword/phrase matching against `expected_points` — not exact match, but presence of key concepts.
> 3. System checks for `anti_patterns` — common misconceptions that indicate flawed mental models.
> 4. After submission, the user sees: ✅ points they covered, ❌ points they missed, ⚠️ anti-patterns detected.
> 5. The user then self-rates their confidence (before and after seeing feedback). The gap between these scores is itself a signal — a user who was confident but missed key points has a calibration problem.
>
> This is guided reflection, not auto-grading. The system surfaces gaps. The user owns the correction.

### 5.11 Concept Graph

The Concept Graph Layer breaks the tree hierarchy by defining typed relationships between topics across different tracks. These are authored alongside content — not computed.

```sql
CREATE TABLE concept_edges (
  id              SERIAL PRIMARY KEY,
  source_topic_id INT REFERENCES topics(id),
  target_topic_id INT REFERENCES topics(id),
  relationship    VARCHAR(50) NOT NULL,       -- 'prerequisite' | 'reinforces' | 'contrasts' | 'applies_in' | 'deepens'
  description     TEXT,                       -- e.g. "Understanding TCP congestion control deepens your understanding of load balancer behavior"
  strength        SMALLINT DEFAULT 3 CHECK (strength BETWEEN 1 AND 5),  -- How strong the connection is
  UNIQUE(source_topic_id, target_topic_id, relationship),
  CHECK(source_topic_id != target_topic_id)
);
```

> **Relationship types explained:**
>
> | Type | Meaning | Example |
> |------|---------|--------|
> | `prerequisite` | Must understand A before B makes sense | TCP → HTTP/2 multiplexing |
> | `reinforces` | Learning B strengthens understanding of A | Redis caching ↔ DB indexing |
> | `contrasts` | A and B are often confused — understanding both clarifies each | Optimistic vs pessimistic locking ↔ MVCC |
> | `applies_in` | Concept from A is directly used in B's domain | Consistent hashing → Database sharding |
> | `deepens` | B provides deeper internals of a concept introduced in A | GC basics → JVM GC Deep Dive |
>
> These edges are bidirectional in the UI (if A reinforces B, B reinforces A) but stored as directed edges in the DB. The frontend queries both directions.

### 5.12 Failure Scenarios

The Failure Simulation Layer presents broken systems, flawed designs, and degraded behaviors. The user must identify what's wrong and reason through the fix. This integrates with the system depth layer and execution tasks.

```sql
CREATE TABLE failure_scenarios (
  id                SERIAL PRIMARY KEY,
  topic_id          INT REFERENCES topics(id),
  title             VARCHAR(200) NOT NULL,        -- e.g. "The cache that lies"
  scenario_text     TEXT NOT NULL,                -- The broken system description
  symptoms          TEXT[] NOT NULL,              -- Observable symptoms: ['stale reads', 'increasing latency', 'cache hit rate dropping']
  root_cause        TEXT NOT NULL,                -- The actual root cause (revealed after user attempts)
  reasoning_path    TEXT NOT NULL,                -- Expected debugging reasoning chain
  red_herrings      TEXT[],                       -- Plausible but wrong explanations
  difficulty        VARCHAR(10) DEFAULT 'medium', -- 'easy' | 'medium' | 'hard'
  scenario_type     VARCHAR(30) NOT NULL,         -- 'performance' | 'consistency' | 'availability' | 'security' | 'design_flaw'
  related_concepts  TEXT[],                       -- Tags for cross-referencing with concept graph
  UNIQUE(topic_id, title)
);

CREATE TABLE user_failure_log (
  id                 SERIAL PRIMARY KEY,
  user_id            UUID REFERENCES users(id) ON DELETE CASCADE,
  scenario_id        INT REFERENCES failure_scenarios(id),
  user_diagnosis     TEXT NOT NULL,              -- What the user thinks is wrong
  user_reasoning     TEXT NOT NULL,              -- How they arrived at their diagnosis
  identified_root    BOOLEAN DEFAULT FALSE,      -- Did they identify the actual root cause?
  fell_for_herring   TEXT[],                     -- Which red herrings they fell for
  time_spent         INT,                        -- Seconds spent reasoning
  attempted_at       TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, scenario_id, attempted_at)
);
```

> **Failure scenario flow:**
> 1. User reads the scenario description and symptoms.
> 2. User writes their diagnosis (what's wrong) and reasoning (how they figured it out).
> 3. System reveals: the actual root cause, the expected reasoning path, and which red herrings were present.
> 4. User sees where their reasoning aligned or diverged.
> 5. If the user fell for a red herring, the system links to the concept that would have prevented the mistake (via concept graph edges).
>
> This builds diagnostic intuition — the skill that separates senior engineers from mid-level ones.

### 5.13 Structured Output Artifacts

The Structured Output Layer captures the user's ability to articulate and communicate engineering decisions — not just think them.

```sql
CREATE TABLE output_prompts (
  id              SERIAL PRIMARY KEY,
  topic_id        INT REFERENCES topics(id),
  prompt_text     TEXT NOT NULL,              -- e.g. "Write a 200-word explanation of why connection pooling matters, as if explaining to a junior developer."
  output_type     VARCHAR(30) NOT NULL,       -- 'explanation' | 'design_doc' | 'tradeoff_analysis' | 'decision_justification' | 'incident_report'
  audience        VARCHAR(50),                -- Who the output is written for: 'junior dev', 'interviewer', 'team lead', 'incident channel'
  evaluation_rubric TEXT[],                   -- What makes a good response: ['mentions connection reuse', 'explains overhead of TCP handshake', 'quantifies impact']
  word_target     INT DEFAULT 200,            -- Suggested word count
  UNIQUE(topic_id, prompt_text)
);

CREATE TABLE user_output_log (
  id              SERIAL PRIMARY KEY,
  user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
  prompt_id       INT REFERENCES output_prompts(id),
  user_output     TEXT NOT NULL,              -- The user's written output
  word_count      INT,                        -- Actual word count
  rubric_self_check TEXT[],                   -- Which rubric points the user believes they covered
  submitted_at    TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, prompt_id, submitted_at)
);
```

> The output layer is distinct from recall (which tests memory) and execution (which tests application). Output tests **communication** — can you explain this concept clearly to a specific audience? Can you write a design doc section that another engineer would find useful?
>
> After submission, the user sees the evaluation rubric and self-checks which points they covered. Over time, the system surfaces patterns: "You consistently miss quantitative impact in your explanations" or "Your tradeoff analyses rarely mention failure modes."

---

## 6. Learning Intelligence Layer

This is the layer that elevates Forge from a reading platform to a learning system. It does not require ML. It requires disciplined signal collection and intentional computation.

### 6.1 What the System Tracks as Signals

Every meaningful user action is a signal. The system collects:

- **Page completion** — did the user mark the page done? How many times have they read it?
- **Depth reached** — did they stay at `simple`, or did they descend into `deep` or `system`?
- **Recall score** — after finishing a topic, how well could they explain it without looking?
- **Time-since-engagement** — how long ago was this topic last touched?
- **DSA solve rate per pattern** — are they consistently failing a specific pattern?
- **DSA solve duration** — are they solving quickly or struggling for a long time?
- **Reasoning accuracy** — did the user's thinking hit the expected reasoning points, or did they trigger anti-patterns? (Thinking Validation Layer)
- **Confidence calibration** — gap between pre-feedback confidence and post-feedback confidence. A consistently large gap signals poor self-assessment ability.
- **Execution engagement depth** — time spent vs suggested time, response length vs minimum. Shallow completion is tracked and surfaced.
- **Failure diagnosis accuracy** — did the user identify root causes, or did they fall for red herrings? (Failure Simulation Layer)
- **Output quality signals** — rubric self-check patterns over time. Which aspects of communication does the user consistently miss?

### 6.2 Mastery vs. Completion

Completion means you finished the pages. Mastery means you can reconstruct the knowledge.

A topic reaches `mastered` only when:

1. All pages are read
2. At least `deep` depth was reached on the topic
3. A recall check was completed with avg score ≥ 3.0
4. The topic was engaged within the last 21 days

This distinction is surfaced clearly in the UI. A progress bar shows completion. A different indicator (e.g., a depth ring or mastery badge) shows mastery. The user always knows the difference.

### 6.3 Weak Area Detection

The system identifies weakness through two mechanisms:

**Decay:** A topic that was `mastered` but hasn't been touched in 21 days transitions back to `weak`. Knowledge decays. The system enforces this.

**Recall failure:** A recall score ≤ 1.5 on a topic immediately marks it `weak`, regardless of completion. Finishing pages without being able to explain them is not learning.

Weak topics are surfaced in a dedicated panel on the dashboard — not buried in progress stats. The panel shows the topic name, how long since it was engaged, and the last recall score. It is always visible.

### 6.4 Adaptive Learning Flow

The system does not enforce a rigid learning path, but it does make recommendations. After each session, the backend computes a `next_recommended` response that surfaces:

- The next sequential topic in the current track (default path)
- One weak topic that needs reinforcement (if any exist)
- One DSA pattern that needs more practice (if weakness score > threshold)
- **Connected topics from the concept graph** — when a user struggles with topic A, the system checks concept graph edges and suggests revisiting prerequisite or reinforcing topics across tracks

The user is free to ignore recommendations. But the system never pretends they don't exist. The sidebar or dashboard always surfaces the priority queue, not just the linear path.

Difficulty adjustment in DSA is handled by biasing the problem queue toward `Hard` problems in patterns where the user has high solve rates, and toward `Easy`/`Medium` in weak patterns. This is a simple sort operation — no ML required.

### 6.5 False Completion Prevention

A user cannot achieve `mastered` status by simply clicking through pages. The following gates are enforced:

- **Recall gate:** Topic cannot be `mastered` without a recall check. The recall prompt appears automatically when all pages in a topic are marked complete.
- **Depth gate:** Mastery requires at least `deep` depth on the topic. If the user only ever reads the `simple` version, the mastery indicator does not fill.
- **Decay gate:** Mastery degrades over time. The system rechecks mastery staleness daily via a background job and downgrades accordingly.
- **Thinking gate:** If reasoning expectations exist for a topic and the user triggered anti-patterns or missed >50% of expected points, the topic cannot reach `mastered`. The system flags: "Your reasoning about this topic has gaps."
- **Engagement gate:** Execution tasks with `minimum_response_length` or `time_suggestion` that were completed with shallow engagement are flagged — the task shows as `done (shallow)` rather than `done`, and this does not satisfy the mastery gate.

These gates are not punishments. They are accuracy mechanisms. The goal is for the user's mastery signal to reflect reality.

### 6.6 Thinking Validation Integration

The Thinking Validation Layer is the system's mechanism for verifying *how* the user thinks, not just *what* they remember. It integrates into the learning flow at three points:

**After recall checks:** When the user self-scores a recall check, the system may present a reasoning expectation prompt. This forces the user to demonstrate understanding beyond surface recall. The prompt asks "why" or "how" — not "what."

**During execution tasks:** After the user submits their self-assessment for an execution task, the system surfaces the `reasoning_criteria` and `common_mistakes` for that task. The user sees what good thinking looked like and where typical wrong approaches go astray. This is post-hoc comparison, not grading.

**In failure scenarios:** The failure simulation flow is itself a thinking validation exercise. The user's diagnosis and reasoning are compared against the expected reasoning path, and anti-patterns (red herrings) are identified.

The key output of this layer is the **confidence calibration signal** — the gap between `confidence_before` and `confidence_after` on reasoning log entries. Over time, the system surfaces: "You tend to be overconfident on distributed systems topics" or "Your self-assessment on caching topics is well-calibrated." This teaches the user to trust their own judgment accurately.

### 6.7 Concept Graph Integration

The Concept Graph Layer overlays a web of relationships on top of the tree hierarchy. It surfaces at three points:

**Topic overview page — "Related Concepts" panel:** When viewing any topic, the system queries `concept_edges` (both directions) and shows 2–4 related topics from other tracks. Each edge shows its relationship type and a short description. Example: viewing "Redis Caching" shows edges to "DB Indexing" (reinforces), "Cache Coherence in System Design" (applies_in), and "Thundering Herd" (deepens).

**Weak area recommendations:** When a topic is marked `weak`, the system traverses `prerequisite` edges backward and checks if any prerequisite topics are also weak or unseen. If so, it recommends: "You might be struggling with X because you haven't solidified Y yet." This is the system's way of diagnosing *why* a user is weak, not just *that* they are weak.

**Cross-track discovery:** On the tracks landing page, a lightweight graph visualization (or a simple list) shows the most-connected concepts across all tracks. This helps the user see that the curriculum is not 20 isolated silos — it is an interconnected knowledge system.

The graph is authored manually via YAML sidecar files (`graph.yaml` per topic) and seeded alongside content. It does not require a graph database — the `concept_edges` table is a simple relational join.

---

## 7. Depth Modes

Every page has up to three layers of content. The user controls which layer they consume.

| Depth Level | What it contains                                         | Who needs it                         |
| ----------- | -------------------------------------------------------- | ------------------------------------ |
| `simple`    | Clean explanation. Intuition first. Analogy-driven.      | First pass. Build the mental model.  |
| `deep`      | Internals, tradeoffs, edge cases. How it actually works. | Second pass. Solidify understanding. |
| `system`    | Production context. Failure modes. Real-world decisions. | Third pass. Engineering intuition.   |

Depth is switched via a three-segment toggle at the top of the reader. The toggle remembers your last position per page. If you've read `deep`, the indicator shows it.

The `system` layer is specifically designed to answer the question: "But what goes wrong in real life?" It covers failure modes, debugging scenarios, operational tradeoffs, and the decisions engineers actually face. This is where theoretical knowledge becomes engineering intuition.

Not every page needs all three layers at launch. `simple` is required. `deep` and `system` are added progressively.

---

## 8. Execution Layer (Enhanced)

Reading is passive. The execution layer is where knowledge becomes skill. It now includes structured friction to prevent shallow completion.

### 8.1 Purpose

Every significant topic has one associated execution task. The task is not a project — it is a focused, bounded application of the concept just learned. Tasks are designed to take 15–45 minutes.

The execution layer exists because reading about garbage collection and having to explain how to tune G1GC flags for a latency-sensitive service are different things entirely. The latter requires thinking, not recalling.

### 8.2 Task Types

| Type        | Description                                                                |
| ----------- | -------------------------------------------------------------------------- |
| `implement` | Write or sketch code that applies the concept                              |
| `debug`     | Given a broken scenario, identify and explain the root cause               |
| `trace`     | Trace through a system behavior step-by-step (e.g., a GC cycle, a request) |
| `design`    | Given constraints, sketch an approach and justify tradeoffs                |
| `diagnose`  | Given symptoms and a system description, identify the failure and reason through it |

### 8.3 How Execution Tasks Fit Into Mastery

Execution tasks are optional by default. Topics marked `is_required = true` on their task will not reach `mastered` status until the task is marked `done` by the user — and `done` means done with sufficient depth, not just clicked through.

The task is presented at the bottom of the topic overview page — after all pages have been read, before the recall check. The order is: read → execute → recall → mastered.

### 8.4 Structured Expectations (What Good Thinking Looks Like)

Each execution task now carries two additional authored fields:

- **`reasoning_criteria`** — a checklist of what good thinking should include for this task. This is NOT shown before the user attempts the task. It is revealed AFTER submission, so the user can compare their approach against the expected reasoning.
- **`common_mistakes`** — typical wrong approaches that people take. Also revealed after submission.

This creates a feedback loop without auto-grading: the user attempts the task, submits their assessment, then sees what they should have considered. The gap between what they produced and what was expected is the learning.

### 8.5 Friction Mechanics

The execution layer now introduces deliberate friction to prevent shallow engagement:

**Minimum response length:** Tasks have a `minimum_response_length` (default 100 chars). If the user's self-assessment is shorter, the system does not reject it — but it flags the task as `done (shallow)` and surfaces this on the dashboard. The user sees: "3 tasks completed this week. 1 marked as shallow."

**Time tracking:** A frontend timer starts when the user opens an execution task and stops when they submit. The actual time is compared against `time_suggestion`. If the user completes a 30-minute suggested task in 3 minutes, the engagement depth is flagged as `shallow`.

**Skip visibility:** Users can now explicitly skip a task with a `skipped` status. When they skip, they must provide a `skipped_reason`. This makes avoidance visible — the dashboard shows: "4 tasks skipped this month" with the reasons listed. No judgment. Just visibility.

**Post-submission comparison:** After submitting, the user sees:
1. Their self-assessment
2. The `reasoning_criteria` — what good thinking includes
3. The `common_mistakes` — where people typically go wrong
4. Their engagement depth classification (shallow / moderate / deep)

This makes gaps impossible to ignore. You can still be honest with yourself about what you know — but the system won't let you lie to yourself about how much effort you put in.

### 8.6 Self-Assessment (Upgraded)

There is still no auto-grader. The user completes the task in their own environment and returns to Forge. But the process is now:

1. **Attempt** the task (timer running)
2. **Write** a substantive self-assessment (minimum length enforced for depth tracking)
3. **Submit** — the system records time spent and response length
4. **Compare** — the system reveals reasoning criteria and common mistakes
5. **Reflect** — the user sees where their thinking aligned or diverged

The honor system is still acceptable. But now, the system provides structured comparison material that makes self-deception harder. You can click through — but you'll see exactly how shallow your engagement was.

---

## 9. DSA Intelligence Layer

The DSA section is not a problem list. It is a training system.

### 9.1 Pattern-Level Tracking

Every DSA problem is tagged with one or more `pattern_tags` (e.g., `sliding-window`, `dp-knapsack`, `bfs`, `two-pointers`). Progress is tracked at both the problem level and the pattern level.

The `user_dsa_pattern_signal` table maintains a weakness score per pattern. This score is updated whenever the user interacts with any problem tagged with that pattern. A high weakness score means the user consistently struggles with that pattern.

### 9.2 Problem Queue Intelligence

When the user navigates to "Practice DSA," the default queue is not a flat list sorted by difficulty. It is a prioritized queue that:

1. Surfaces problems in currently-weak patterns first
2. Mixes difficulty within weak patterns (Easy → Medium to rebuild confidence, then Hard)
3. Periodically resurfaces previously solved problems in weak patterns to confirm retention
4. Advances into new patterns only when current weak patterns drop below the weakness threshold

This is not ML. It is a sorted query with computed weights. But to the user, the system feels like it knows where they're struggling.

### 9.3 Solve Time as a Signal

Solve duration is recorded (approximately, via a frontend timer). A problem marked `solved` in 4 minutes vs 55 minutes means very different things. The weakness score computation accounts for duration — a pattern where the user consistently takes 3× the expected time is still flagged as weak even if they eventually solve the problems.

### 9.4 Re-exposure

Solved problems do not disappear. They re-enter the queue on a schedule — 7 days for Easy, 14 days for Medium, 21 days for Hard — unless the user has achieved a clean solve (fast time + no revisit status). This is not spaced repetition in the formal sense. It is simply the system not letting you forget that you once struggled.

---

## 10. Consistency System (Upgraded)

### Rules

- A **daily streak** increments if the user completes at least **1 meaningful action** on a calendar day (IST timezone).
- Meaningful actions are: marking a page complete, completing a recall check, finishing an execution task, or solving a DSA problem. Simply opening the app does not count.
- Streak resets to 0 if a full day passes with no meaningful action.
- A **streak freeze** is available — 1 per 7 active streak days, max 2 banked. It can only be applied retroactively (missed yesterday, freeze applied today).

### Depth-Weighted Activity

The heatmap's color intensity is not just pages read. It is a weighted activity score:

| Action                   | Weight |
| ------------------------ | ------ |
| Page read (simple depth) | 1      |
| Page read (deep depth)   | 2      |
| Page read (system depth) | 3      |
| Recall check completed   | 3      |
| Execution task completed | 4      |
| DSA problem solved       | 2      |

This means a session where you read 10 `simple` pages is less valuable than a session where you read 3 pages at `system` depth and do a recall check. The heatmap reflects this. A "light green" day of shallow reads looks different from a "deep green" day of genuine engagement.

This prevents gaming: the user cannot maintain a "full" heatmap by clicking through pages quickly. Intensity requires depth.

### Summary Stats

The dashboard summary row shows: Current streak | Longest streak | Total mastered topics | Weak areas count. Mastered topics — not pages read — is the primary metric. Pages is a vanity number. Mastered topics is the real score.

---

## 11. Interview & Real-World Readiness

### 11.1 Interview Simulation Mode (Track 12 Extension)

The Interview & Career track is not just reading material. It includes a simulation layer. For system design topics, the page does not just explain concepts — it poses a design challenge ("Design a rate limiter for a public API. You have 30 minutes.") and walks through the reasoning framework explicitly.

The architecture supports this through `task_type = 'design'` in the execution layer. The expected outcome field describes what a strong response covers. The user attempts it, then reads the walkthrough. The gap between what they produced and what the walkthrough covers is the real feedback.

### 11.2 Articulation Over Answers

The recall prompts in the Interview track are specifically designed to test articulation, not recall:

- "Explain consistent hashing to a new engineer who's never seen distributed systems."
- "Your interviewer asks why Kafka doesn't lose messages. What do you say?"
- "You're designing a URL shortener. Walk me through your first five minutes of thinking."

These prompts force the user to construct an explanation, not retrieve a fact. This is what interviews actually test.

### 11.3 Trade-off Thinking

The `system` depth layer is the primary vehicle for this. In the `system` layer, every concept is presented with its failure mode and its trade-off surface. There are no silver bullets at `system` depth — only decisions with consequences.

The execution layer's `debug` and `design` task types reinforce this further. Debugging tasks present broken systems and ask the user to reason through what went wrong and why, before explaining the fix.

---

## 12. Failure Simulation Layer

Real engineering is not about knowing how systems work — it is about knowing how they break. The Failure Simulation Layer presents broken, degraded, or poorly designed systems and asks the user to reason through them.

### 12.1 Purpose

Every senior engineer has a mental library of failure patterns: cache inconsistency, split-brain, thundering herd, GC pause storms, connection pool exhaustion. These patterns are learned through experience — usually painful experience. The failure simulation layer compresses that experience into structured scenarios.

### 12.2 Scenario Structure

Each failure scenario presents:

1. **A system description** — what the system looks like, what it does
2. **Symptoms** — what's going wrong (observable behaviors, not root causes)
3. **Red herrings** — plausible but wrong explanations that test whether the user reasons carefully or jumps to conclusions

The user must:
1. Write their **diagnosis** (what they think is wrong)
2. Write their **reasoning** (how they arrived at that diagnosis)

After submission, the system reveals:
- The actual **root cause**
- The **expected reasoning path** — the chain of logic a senior engineer would follow
- Which **red herrings** the user fell for (if any)

### 12.3 Scenario Types

| Type | What it tests | Example |
|------|--------------|---------|
| `performance` | Can the user identify bottlenecks? | "This API slows down every afternoon at 3pm. Why?" |
| `consistency` | Can the user spot data integrity issues? | "Users are seeing stale profile data after updates. What's happening?" |
| `availability` | Can the user reason about uptime failures? | "The service went down during a deploy. What went wrong in the rollout?" |
| `security` | Can the user identify security flaws in a design? | "This auth flow has a vulnerability. Find it." |
| `design_flaw` | Can the user identify architectural mistakes? | "This microservice is causing cascading failures. Where is the design error?" |

### 12.4 Integration Points

- **System depth layer:** Failure scenarios are the natural extension of the `system` depth content. After reading about how something works in production, the user encounters a scenario where it breaks.
- **Execution layer:** The `diagnose` task type bridges execution tasks and failure scenarios. Some execution tasks ARE failure scenarios.
- **Concept graph:** When a user falls for a red herring, the system links to the concept that would have prevented the mistake. "You fell for the 'it's a network issue' red herring — this is actually a cache invalidation problem. See: Caching Strategies → Cache Invalidation."
- **Interview preparation:** System design interviews often include "What could go wrong?" questions. Failure scenario practice directly trains this skill.

---

## 13. Constraint Modes (Optional)

The system is designed to be comfortable by default. Constraint modes add optional pressure that simulates real-world conditions.

### 13.1 Time Pressure

Users can enable a **timed mode** for specific activities:

| Activity | Default Time | Purpose |
|----------|-------------|---------|
| DSA problem solving | 25 min (Easy), 35 min (Medium), 45 min (Hard) | Interview simulation |
| System design execution task | 30 minutes | Design interview practice |
| Recall check | 3 minutes per prompt | Forces quick retrieval, not slow re-construction |
| Failure scenario diagnosis | 10 minutes | Simulates on-call pressure |

The timer is visible but not punitive. If time expires:
- The task is not automatically submitted
- The timer turns red and keeps counting (overtime is tracked)
- The user sees how much overtime they took
- DSA problems solved in overtime are flagged: "Solved — but over time limit"

### 13.2 Incomplete Information Mode

For system design execution tasks, an optional mode hides part of the requirements. The user must:
1. Identify what information is missing
2. State what assumptions they're making
3. Proceed with their design

This simulates real interviews and real engineering — you never have all the information. The ability to identify gaps and make reasonable assumptions is a skill.

### 13.3 Implementation

Constraint modes are stored as user preferences, not system-wide settings:

```typescript
interface ConstraintPreferences {
  timedDSA: boolean;           // Enable timer for DSA problems
  timedRecall: boolean;        // Enable timer for recall checks
  timedFailure: boolean;       // Enable timer for failure scenarios
  incompleteInfoDesign: boolean; // Enable incomplete info for design tasks
  customTimeLimits: {          // Override default time limits
    [activityType: string]: number;  // minutes
  };
}
```

The timer state is managed in Redis (to survive page refreshes) with a TTL matching the time limit. The frontend polls or subscribes for timer state.

### 13.4 Constraint Mode is Always Optional

This cannot be overstated. Constraint modes are for users who want to simulate pressure. They are never forced. They are never the default. A user who never enables them loses nothing in terms of mastery tracking. They exist for interview preparation and self-challenge.

---

## 14. Structured Output Layer

Strong engineers don't just think correctly — they communicate clearly. The Structured Output Layer trains the skill of articulating technical decisions to specific audiences.

### 14.1 Purpose

The gap between "I understand this" and "I can explain this clearly to someone else" is enormous. Many engineers can solve problems but struggle to:
- Write a design doc that others find useful
- Explain a tradeoff to a non-technical stakeholder
- Write an incident report that prevents recurrence
- Justify a technical decision in a review

The output layer targets this gap.

### 14.2 Output Types

| Type | What it trains | Example |
|------|---------------|---------|
| `explanation` | Clear, audience-appropriate teaching | "Explain connection pooling to a junior dev in 200 words" |
| `design_doc` | Structured technical writing | "Write the 'Alternatives Considered' section for choosing PostgreSQL over MongoDB" |
| `tradeoff_analysis` | Balanced decision reasoning | "Compare Redis vs Memcached for session storage. Cover performance, complexity, and failure modes." |
| `decision_justification` | Defending technical choices | "Your team wants to use GraphQL. Write the case for or against it for your API." |
| `incident_report` | Post-mortem clarity | "Write a root cause analysis for a 15-minute outage caused by a bad database migration" |

### 14.3 Audience-Aware Prompts

Each output prompt specifies an **audience**:
- `junior dev` — requires simplicity, analogies, no jargon
- `interviewer` — requires conciseness, confidence, covering the right scope
- `team lead` — requires actionable recommendations, not just analysis
- `incident channel` — requires urgency, clarity, timeline

The audience shapes how the user should write, not what they should write. This trains communication range.

### 14.4 Rubric-Based Self-Evaluation

After the user submits their output, the system reveals the `evaluation_rubric` — a list of what a good response includes. The user self-checks which rubric points they covered.

Over time, the system tracks patterns:
- "Your explanations rarely quantify impact (3 out of 8 missed this)"
- "Your tradeoff analyses consistently miss failure mode discussion"
- "Your design docs are strong on alternatives but weak on non-goals"

This is not auto-grading. It is structured self-awareness. The rubric provides the standard. The user provides the honest assessment.

### 14.5 Integration Points

- **Recall prompts:** Some recall prompts evolve into output prompts. Instead of "Explain X," the prompt becomes "Write a 200-word explanation of X for a junior developer."
- **Execution tasks:** Design-type execution tasks can include an output component — the deliverable is a written artifact, not just a self-assessment.
- **Interview preparation:** The Interview track's execution tasks are predominantly output tasks. They simulate the written and verbal communication that interviews demand.

---

## 15. API Design

### Base URL: `/api/v1`

### Auth Endpoints

```
POST   /auth/register
POST   /auth/login
POST   /auth/refresh
POST   /auth/logout
GET    /auth/me
```

### Course Endpoints

```
GET    /tracks                             → All tracks with module counts
GET    /tracks/:slug                       → Track details + modules
GET    /tracks/:slug/modules/:moduleSlug   → Module with topics
GET    /topics/:topicId/pages              → All pages in a topic
GET    /pages/:pageId?depth=simple|deep|system → Single page at specified depth
GET    /search?q=:query                    → Full-text search across pages
```

### Progress Endpoints

```
POST   /progress/pages/:pageId/complete    → Mark page complete (body: { depth })
GET    /progress/overview                  → Track-level completion + mastery %
GET    /progress/streak                    → Current streak + longest streak
GET    /progress/heatmap?year=2025         → 365-day weighted activity data
GET    /progress/bookmarks                 → User's bookmarked pages
POST   /progress/bookmarks/:pageId         → Toggle bookmark
GET    /progress/notes/:pageId             → Get note for page
PUT    /progress/notes/:pageId             → Save/update note
```

### Intelligence Endpoints

```
GET    /intelligence/weak-topics           → Topics with mastery_level = 'weak'
GET    /intelligence/next-recommended      → Prioritized next steps (topic + DSA)
GET    /intelligence/mastery-overview      → Full mastery signal across all topics
POST   /intelligence/recall/:topicId       → Submit recall score (body: { promptId, score })
GET    /intelligence/recall/:topicId       → Fetch recall prompts for topic
```

### DSA Endpoints

```
GET    /dsa/categories                     → All DSA categories
GET    /dsa/categories/:slug/algorithms    → Algorithms in category
GET    /dsa/algorithms/:slug               → Algorithm detail (TTS-ready concept)
GET    /dsa/problems?difficulty=&category= → Paginated problems list
GET    /dsa/problems/queue                 → Intelligent problem queue (weakness-weighted)
GET    /dsa/problems/:slug                 → Problem detail with solution
POST   /dsa/problems/:id/status            → Update solve status (body: { status, duration })
GET    /dsa/progress                       → User's DSA completion stats
GET    /dsa/patterns                       → Pattern-level weakness breakdown
```

### Execution Endpoints

```
GET    /execution/tasks/:topicId           → Execution task for a topic
POST   /execution/tasks/:taskId/complete   → Mark task done (body: { self_assessment, time_spent })
POST   /execution/tasks/:taskId/skip       → Skip task (body: { skipped_reason })
GET    /execution/tasks/:taskId/feedback    → Get reasoning_criteria + common_mistakes (post-submission only)
GET    /execution/overview                 → All tasks: pending / attempted / skipped / done (with engagement_depth)
```

### Thinking Validation Endpoints

```
GET    /validation/expectations/:topicId   → Reasoning expectations for a topic
POST   /validation/submit                  → Submit reasoning (body: { expectationId, response, confidenceBefore })
POST   /validation/reflect                 → Submit post-feedback confidence (body: { logId, confidenceAfter })
GET    /validation/calibration              → Confidence calibration stats over time
```

### Concept Graph Endpoints

```
GET    /graph/edges/:topicId               → Related topics for a given topic (both directions, 2-4 results)
GET    /graph/prerequisites/:topicId       → Prerequisite chain for a topic
GET    /graph/overview                     → High-level graph: most-connected concepts across all tracks
GET    /graph/weak-chain/:topicId          → Prerequisite topics that are also weak (for diagnostic recommendations)
```

### Failure Simulation Endpoints

```
GET    /failures/scenarios/:topicId        → Failure scenarios for a topic
GET    /failures/scenarios/:id             → Single scenario detail (symptoms + red herrings, NOT root cause)
POST   /failures/scenarios/:id/diagnose    → Submit diagnosis (body: { diagnosis, reasoning, timeSpent })
GET    /failures/scenarios/:id/reveal       → Reveal root cause + reasoning path (post-submission only)
GET    /failures/overview                   → All attempted scenarios with accuracy stats
```

### Structured Output Endpoints

```
GET    /output/prompts/:topicId            → Output prompts for a topic
POST   /output/submit                      → Submit output (body: { promptId, output })
GET    /output/rubric/:promptId             → Get evaluation rubric (post-submission only)
POST   /output/self-check                   → Submit rubric self-check (body: { logId, rubricPointsCovered })
GET    /output/patterns                     → Output quality patterns over time (which rubric points consistently missed)
```

### Constraint Mode Endpoints

```
GET    /constraints/preferences             → User's constraint mode preferences
PUT    /constraints/preferences             → Update preferences (body: { timedDSA, timedRecall, ... })
POST   /constraints/timer/start             → Start a constraint timer (body: { activityType, activityId })
GET    /constraints/timer/:activityId       → Get current timer state
POST   /constraints/timer/:activityId/stop  → Stop timer (records overtime if any)
```

### Analytics Endpoints

```
GET    /analytics/dashboard                → Full stats for user dashboard
POST   /analytics/session/ping             → Heartbeat (every 60s while reading)
```

---

## 16. Frontend Architecture

### 16.1 Routing Structure (Next.js App Router)

```
app/
├── (auth)/
│   ├── login/page.tsx
│   └── register/page.tsx
├── (app)/
│   ├── layout.tsx                  ← Main layout: sidebar + top nav + TTS bar
│   ├── dashboard/page.tsx          ← Heatmap, mastery overview, weak areas panel,
│   │                                  streak card, next-recommended, engagement stats
│   ├── learn/
│   │   ├── page.tsx                ← All tracks landing + concept graph overview
│   │   ├── [track]/
│   │   │   ├── page.tsx            ← Track overview with module list
│   │   │   └── [module]/
│   │   │       ├── page.tsx        ← Module overview with topic list
│   │   │       └── [topic]/
│   │   │           ├── page.tsx    ← Topic hub: pages + execution + recall +
│   │   │           │                  validation + failure + output + related concepts
│   │   │           └── [page]/page.tsx  ← THE READER
│   ├── dsa/
│   │   ├── page.tsx                ← DSA home: categories + weakness panel
│   │   ├── queue/page.tsx          ← Intelligent problem queue view
│   │   ├── algorithms/[slug]/page.tsx
│   │   └── problems/[slug]/page.tsx
│   ├── failures/page.tsx           ← Failure scenario browser (by topic or type)
│   ├── weak-areas/page.tsx         ← Dedicated weak area review mode
│   ├── bookmarks/page.tsx
│   ├── settings/page.tsx           ← Constraint mode preferences
│   └── search/page.tsx
```

### 16.2 The Reader Page (Core Experience)

- **Left sidebar:** Course navigation tree (collapsible). Shows completion state (✓) and mastery state per page. Mastery is shown with a distinct visual treatment (not just a checkmark).
- **Center content:** Markdown-rendered page content. Depth toggle at the top (Simple / Deep / System). Active depth is highlighted.
- **Right panel:** Notes editor for the current page. Below notes: "Related Concepts" from concept graph (2–4 linked topics from other tracks).
- **Top bar:** Breadcrumb. Estimated read time. Bookmark button. Current depth indicator. Constraint timer (if enabled).
- **Bottom bar:** Previous / Next page navigation. TTS controls. Completion button.

The depth toggle is a first-class UI element. The user always knows which layer they are in and can see whether `deep` and `system` versions exist for the current page.

### 16.3 Topic Overview Page (Enhanced)

Each topic has a dedicated overview page between the module view and the reader. This is the hub of all learning activities for a topic. It shows:

- All pages in the topic and their completion/depth state
- **Related Concepts panel** — 2–4 linked topics from concept graph, with relationship type badges
- The execution task for the topic (if one exists), with status and engagement depth indicator
- **Failure scenarios** for the topic (if any exist), with attempt status
- **Reasoning validation** section — shown after recall check, asks user to demonstrate understanding
- **Output prompt** for the topic (if one exists) — write and articulate
- The recall check section — only shown after all pages are complete
- The mastery status badge: `unseen` / `in_progress` / `completed` / `mastered` / `weak`
- **Mastery gates checklist** — shows which gates are satisfied and which are not (depth, recall, thinking, engagement)

The topic overview enforces the flow: **read → execute → validate → recall → output → mastered** without being prescriptive. You can skip any step, but the checklist makes the absence visible. You always know what you haven't done.

### 16.4 Dashboard (Enhanced)

The dashboard is the system's honest mirror. It shows:

**Weak Areas Panel** (always visible, never buried):
- Topic name and track
- Last engaged date
- Last recall score (or "No recall check yet")
- Prerequisite diagnosis: "You might be struggling because [prerequisite topic] is also weak" (from concept graph)
- A direct link to the topic overview

**Engagement Quality Panel** (new):
- Tasks completed this week with engagement depth breakdown (deep / moderate / shallow)
- Tasks skipped this month with listed reasons
- Confidence calibration score: how well-calibrated is your self-assessment?
- Failure scenario accuracy rate

**Thinking Health Indicators** (new):
- Anti-patterns triggered this month ("You've triggered 'premature optimization' reasoning 3 times")
- Rubric points consistently missed in output submissions
- Red herrings fallen for in failure scenarios

This panel is the system's way of saying: "Here is where you think you know something but don't — and here is how deep your engagement actually is." It is persistent and prominent.

### 13.5 TTS Implementation

```typescript
export function useTTS(ttsText: string) {
  const [isPlaying, setIsPlaying] = useState(false);
  const [speed, setSpeed] = useState(1.0);
  const utteranceRef = useRef<SpeechSynthesisUtterance | null>(null);

  const speak = () => {
    const utter = new SpeechSynthesisUtterance(ttsText);
    utter.rate = speed;
    utter.onend = () => setIsPlaying(false);
    utteranceRef.current = utter;
    window.speechSynthesis.speak(utter);
    setIsPlaying(true);
  };

  const pause = () => {
    window.speechSynthesis.pause();
    setIsPlaying(false);
  };
  const resume = () => {
    window.speechSynthesis.resume();
    setIsPlaying(true);
  };
  const stop = () => {
    window.speechSynthesis.cancel();
    setIsPlaying(false);
  };

  return { speak, pause, resume, stop, isPlaying, speed, setSpeed };
}
```

TTS text is depth-aware: when the user switches depth, the `ttsText` served is for the current depth layer. The TTS bar controls remain consistent regardless of depth.

### 13.6 Heatmap Component

```typescript
// Weighted activity score per day drives color intensity
// 0       → bg-zinc-800 (empty)
// 1–4     → green-800
// 5–9     → green-600
// 10–19   → green-400
// 20+     → green-300 (max intensity — requires deep engagement)

interface HeatmapCell {
  date: string;
  activityScore: number; // weighted, not raw page count
  pagesRead: number; // shown in tooltip
  recallsDone: number;
  tasksDone: number;
}
```

Tooltip on hover: date, activity score, breakdown of what drove it. This teaches the user that depth = intensity. A session of shallow reads looks pale. A session of recall and execution looks rich.

---

## 14. Course Curriculum (Content Architecture)

This is the full content map for Forge. Every module below is broken into topics → pages. Each page targets ~400–600 words of dense concept content at `simple` depth. `deep` and `system` layers are additive. No fluff. No padding.

**20 Tracks | ~186 Modules | ~1,500 Pages | 200 DSA Problems**

---

### Track 1: Computer Science Foundations

_10 modules, ~75 pages_

| Module                      | Key Topics                                                                                                                                             |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| How Computers Work          | Von Neumann architecture, CPU instruction cycle (fetch-decode-execute), registers, ALU, memory hierarchy (L1/L2/L3/RAM), locality of reference         |
| Binary, Bits & Encoding     | Two's complement, IEEE 754 floating point (sign, exponent, mantissa — why 0.1 + 0.2 ≠ 0.3), character encoding (ASCII, UTF-8, UTF-16)                  |
| Operating System Concepts   | Process vs thread, PCB, context switching, scheduling (FCFS, SJF, Round Robin, CFS), memory management (virtual memory, paging, page tables, TLB)      |
| File Systems                | inode structure, directory trees, journaling (ext4 vs NTFS), file descriptors, open() syscall lifecycle, buffered vs direct I/O                        |
| Memory Management Deep Dive | Stack vs heap, malloc internals (free list, buddy system, slab allocator), memory leaks, dangling pointers, GC roots and why managed runtimes need GC  |
| Networking Fundamentals     | OSI model (with real-world mapping), IP addressing + CIDR, TCP (3-way handshake, reliability guarantees), UDP, DNS resolution end-to-end               |
| Concurrency Primitives      | Race conditions, mutex, semaphore, monitors, condition variables — problems that can't be solved without them                                          |
| Data Representation         | Big-endian vs little-endian, bit manipulation (AND/OR/XOR/shift tricks), bitset applications, NaN/Infinity edge cases in floating point                |
| Security Fundamentals       | Symmetric vs asymmetric encryption, hash functions (collision resistance, SHA-256), TLS at a concept level, common attack surfaces                     |
| Compilers & Interpreters    | Lexing → parsing → AST → codegen pipeline, interpreted vs compiled vs JIT, bytecode (JVM `.class` files), why Python is "slow" (GIL, interpreter loop) |

---

### Track 2: Data Structures & Algorithms

_12 modules, ~90 pages — separate from the 200 DSA practice problems_

| Module                    | Key Topics                                                                                                                                           |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Arrays & Strings          | Contiguous memory, cache line implications, String interning in Java, common manipulations, StringBuilder vs + operator                              |
| Linked Lists              | Singly vs doubly vs circular, pointer manipulation, sentinel nodes, Floyd's cycle detection                                                          |
| Stacks & Queues           | Monotonic stack (next greater element problems), deque, circular buffer implementation                                                               |
| Trees                     | Binary trees, BST invariant, AVL vs Red-Black (conceptual), heap (binary heap, heapify, heap sort), segment trees (range queries)                    |
| Graphs                    | Adjacency matrix vs list (space/time tradeoffs), BFS (level-order, shortest path in unweighted), DFS (topological sort, SCC via Kosaraju)            |
| Hashing                   | Hash function properties, collision resolution (chaining vs open addressing), load factor, why HashMap is O(1) amortized                             |
| Sorting                   | Merge sort (stable, O(n log n)), quicksort (pivot strategies, worst case, introsort), counting/radix sort (when to use linear sorts)                 |
| Dynamic Programming       | Overlapping subproblems + optimal substructure, memoization vs tabulation, common patterns (knapsack, LCS, LIS, coin change)                         |
| Greedy Algorithms         | When greedy works (exchange argument proof), activity selection, Huffman coding, Dijkstra's correctness                                              |
| Advanced Graph Algorithms | Dijkstra's (priority queue implementation), Bellman-Ford (negative edges), Floyd-Warshall, MST (Prim vs Kruskal), Union-Find (path compression)      |
| String Algorithms         | KMP (failure function), Rabin-Karp (rolling hash), Trie (prefix search, autocomplete), suffix arrays (concept)                                       |
| Complexity Theory         | P vs NP (intuition, not formal proof), NP-complete problems (TSP, 3-SAT), reduction concept, approximation algorithms, when "good enough" is correct |

---

### Track 3: Backend Engineering

_11 modules, ~80 pages_

| Module                        | Key Topics                                                                                                                                                   |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| HTTP & Web Server Internals   | Request lifecycle (socket → parse → route → handler → response), keep-alive, connection pooling, thread-per-request vs async models                          |
| REST API Design               | Resource modeling, HTTP verbs semantics, status codes (not just 200/404), pagination (cursor vs offset), versioning strategies, idempotency                  |
| Authentication & Sessions     | Cookie vs JWT (stateful vs stateless), OAuth 2.0 flows (auth code, client credentials, PKCE), OIDC, access + refresh token lifecycle                         |
| Database Access Patterns      | Connection pooling (HikariCP internals), N+1 query problem and prevention, lazy vs eager loading, query plan reading (EXPLAIN ANALYZE), index selection      |
| Caching Strategies            | Cache-aside vs write-through vs write-behind vs refresh-ahead, cache invalidation (the hard problem), TTL strategies, thundering herd, Redis data structures |
| Messaging & Async Processing  | Producer-consumer, at-least-once vs at-most-once vs exactly-once, Kafka architecture (partitions, offsets, consumer groups), dead letter queues              |
| Background Jobs & Scheduling  | Job queues (in-memory vs persistent), retry strategies (exponential backoff + jitter), cron vs event-driven jobs, idempotent job design                      |
| API Rate Limiting             | Token bucket vs leaky bucket vs sliding window, distributed rate limiting with Redis, header conventions (X-RateLimit-\*), per-user vs per-IP limits         |
| File Uploads & Object Storage | Multipart uploads, presigned URLs, streaming large files, content-type validation, GCP Cloud Storage integration patterns                                    |
| Service-to-Service Calls      | Synchronous (REST/gRPC) vs async (events), timeout + retry + circuit breaker pattern, bulkhead pattern, designing for partial failure                        |
| Error Handling Architecture   | Exception hierarchies, global error handlers, structured error responses (RFC 7807 Problem Details), correlation IDs, error budget thinking                  |

---

### Track 4: Databases Deep Dive

_9 modules, ~70 pages_

| Module                     | Key Topics                                                                                                                                                         |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Relational Model           | E.F. Codd's relational model, normalization (1NF–BCNF), when to denormalize, referential integrity, the purpose of constraints                                     |
| PostgreSQL Internals       | MVCC (how concurrent reads/writes work without locking), tuple versions, vacuum, TOAST for large values, tablespace, EXPLAIN ANALYZE reading                       |
| Indexing Deep Dive         | B-Tree (why it dominates), Hash indexes, GiST/GIN/BRIN (when they matter), composite indexes (column order matters), partial indexes, index-only scans             |
| Transactions & Isolation   | ACID properties, isolation levels (read uncommitted → serializable), anomalies each level prevents (dirty read, non-repeatable read, phantom), PostgreSQL defaults |
| Query Optimization         | Planner statistics (pg_stats), join strategies (hash join vs nested loop vs merge join), CTE optimization fence, lateral joins, window functions                   |
| NoSQL Data Models          | Document (MongoDB), wide-column (Cassandra), key-value (DynamoDB), graph (Neo4j) — data model tradeoffs, not just "NoSQL is faster"                                |
| Time-Series Databases      | Append-only writes, downsampling, retention policies, TimescaleDB architecture, InfluxDB data model, when to use time-series vs relational                         |
| Database Replication       | WAL-based logical vs physical replication, replication lag, read replicas, failover (automatic vs manual), replication slots, cascading replicas                   |
| Migrations & Schema Change | Zero-downtime migration patterns (expand/contract), Flyway vs Liquibase, backward-compatible changes, large table migrations, rename column safely                 |

---

### Track 5: System Design

_10 modules, ~80 pages_

| Module                       | Key Topics                                                                                                                                                        |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| System Design Process        | The 45-minute framework: requirements (functional vs non-functional), capacity estimation (back-of-envelope), high-level design, deep-dive, bottleneck discussion |
| Scalability Fundamentals     | Vertical vs horizontal scaling, stateless design, shared-nothing architecture, when to scale (don't prematurely)                                                  |
| Load Balancing               | Layer 4 vs Layer 7, algorithms (round robin, least connections, consistent hashing), health checks, sticky sessions and why they're dangerous                     |
| Caching at Scale             | Client-side, CDN, API gateway, application, database caching layers — which to use where, cache coherence problem                                                 |
| Database Scaling             | Read replicas, connection pooling at scale, sharding strategies, vitess (MySQL sharding), CockroachDB trade-offs                                                  |
| Messaging at Scale           | Kafka deep dive (retention, compaction, exactly-once semantics), RabbitMQ vs Kafka decision, event sourcing pattern                                               |
| Microservices & Service Mesh | Service decomposition, API gateway pattern, service discovery, sidecar proxy (Envoy), Istio traffic management, distributed tracing                               |
| Designing for Failure        | Chaos engineering principles, retry with jitter, circuit breaker, bulkhead, timeout hierarchy, graceful degradation                                               |
| Consistency & Consensus      | CAP theorem in practice, PACELC, strong vs eventual consistency at the product level, conflict resolution strategies                                              |
| Real System Deep Dives       | How Twitter's timeline works, how Uber's dispatch works, how Stripe processes payments — not hand-waving, actual architectural decisions                          |

---

### Track 6: Frontend Engineering

_8 modules, ~55 pages_

| Module                   | Key Topics                                                                                                                                          |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Browser Internals        | DOM construction, CSSOM, render tree, layout (reflow), paint, compositing, main thread vs compositor thread, why layout thrashing is expensive      |
| JavaScript Engine        | V8 architecture, event loop, call stack, task queue vs microtask queue, Promises and their execution order, setTimeout(0) semantics                 |
| React Architecture       | Reconciliation algorithm (Fiber), virtual DOM (why it's not magic), hooks rules and their memory model, rendering lifecycle, concurrent mode        |
| State Management         | Local vs lifted vs global state, when Redux is justified vs overkill, Zustand / Jotai tradeoffs, server state (React Query)                         |
| Web Performance          | Core Web Vitals (LCP, CLS, INP), code splitting, lazy loading, bundle analysis, critical CSS, resource hints (preload/prefetch), lighthouse reading |
| Next.js Architecture     | SSR vs SSG vs ISR vs CSR — when each is correct, App Router (server components vs client components), streaming, Suspense boundaries                |
| Web Security             | XSS (stored vs reflected vs DOM), CSRF (SameSite cookie, CSRF token), CSP headers, CORS semantics (not just "add the header"), clickjacking         |
| Accessibility & Web APIs | ARIA roles, keyboard navigation, focus management, Intersection Observer, ResizeObserver, WebSockets, Web Workers, SharedArrayBuffer                |

---

### Track 7: DevOps & Infrastructure

_9 modules, ~65 pages_

| Module                  | Key Topics                                                                                                                                                      |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Linux for Engineers     | Process management (ps, top, kill signals), filesystem (inodes, links, permissions, /proc), networking tools (netstat, ss, tcpdump, curl internals)             |
| Docker Deep Dive        | Image layers (UnionFS, overlay2), Dockerfile optimization (layer caching, multi-stage builds), networking modes, volumes, resource limits (cgroups, namespaces) |
| Kubernetes Architecture | Control plane (API server, scheduler, etcd, controller manager), kubelet, Pod lifecycle, ReplicaSet, Deployment rolling update, Service types                   |
| Kubernetes Patterns     | Resource requests/limits (QoS classes), HPA (CPU vs custom metrics), PodDisruptionBudget, ConfigMap vs Secret, init containers, sidecar pattern                 |
| CI/CD Pipelines         | Pipeline stages (lint → test → build → push → deploy), GitHub Actions (jobs, secrets, matrix builds), deployment strategies (blue-green, canary, rolling)       |
| Infrastructure as Code  | Terraform core concepts (provider, resource, state, plan/apply), HCL syntax, remote state (GCS backend), modules, drift detection                               |
| Cloud Architecture      | GCP services relevant to backend: Cloud Run, Cloud SQL, Memorystore, Cloud Storage, Secret Manager, Cloud Pub/Sub, IAM (least privilege)                        |
| Networking in Cloud     | VPC, subnets, firewall rules, Cloud NAT, load balancer types (L4 vs L7), private Google access, VPN vs Interconnect                                             |
| Cost & Reliability      | Cost allocation, right-sizing, preemptible/spot instances, SLOs for infrastructure, capacity planning, autoscaling limits                                       |

---

### Track 8: Security Engineering

_7 modules, ~50 pages_

| Module                   | Key Topics                                                                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Threat Modeling          | STRIDE framework, attack surface analysis, data flow diagrams for security, trust boundaries, threat prioritization                                    |
| Authentication Deep Dive | Password hashing (bcrypt, Argon2 — why SHA-256 is wrong), TOTP (HMAC-based OTP), WebAuthn/FIDO2, session fixation, token theft                         |
| Authorization Patterns   | RBAC vs ABAC vs PBAC, policy-as-code (OPA), JWT claims design, OAuth scopes, principle of least privilege in API design                                |
| Cryptography in Practice | Symmetric (AES-GCM), asymmetric (RSA vs ECC), key management (rotation, HSM concept), digital signatures, certificate chains, HTTPS internals          |
| Common Vulnerabilities   | OWASP Top 10 in depth (injection, broken access control, SSRF, insecure deserialization), CVE reading, CVSS scoring                                    |
| Secure API Design        | Input validation (allowlist vs denylist), rate limiting for security, idempotency keys and replay attacks, API key management, sensitive data exposure |
| Supply Chain Security    | Dependency confusion attacks, SBOM (software bill of materials), Sigstore/Cosign, container image signing, dependency pinning                          |

---

### Track 9: Cloud-Native & Microservices

_8 modules, ~60 pages_

| Module                     | Key Topics                                                                                                                                           |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 12-Factor App              | Each factor explained with a practical violation → fix, environment-specific config, statelessness, disposability, dev/prod parity                   |
| Service Decomposition      | Domain-driven decomposition, strangler fig pattern, shared database anti-pattern, bounded context mapping to service boundaries                      |
| API Gateway Deep Dive      | Authentication offloading, request routing, response aggregation (BFF), rate limiting at the gateway, API versioning                                 |
| Service Mesh               | Why service mesh (moving cross-cutting concerns out of code), Envoy proxy internals, mTLS between services, traffic shaping, observability injection |
| Event-Driven Architecture  | Choreography vs orchestration, event schema evolution (backward compat), exactly-once delivery, saga pattern for distributed transactions            |
| gRPC in Microservices      | Protobuf over JSON (why), all 4 RPC types (unary, server streaming, client streaming, bidi), deadlines, interceptors, reflection                     |
| Container Orchestration    | Kubernetes advanced: Stateful sets, persistent volumes, headless services (for stateful apps), CRDs, operators, admission controllers                |
| Cloud-Native Observability | The three pillars in a microservices context, OpenTelemetry instrumentation, trace propagation across services, exemplar linking (traces ↔ metrics)  |

---

### Track 10: AI/ML Engineering

_7 modules, ~50 pages_

| Module                      | Key Topics                                                                                                                                                     |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ML Fundamentals             | Supervised vs unsupervised vs reinforcement, bias-variance tradeoff, overfitting, cross-validation, feature engineering concepts                               |
| Neural Networks             | Perceptron → MLP, backpropagation (chain rule intuition, not math), activation functions (ReLU vs sigmoid), batch normalization, dropout                       |
| Large Language Models       | Scaling laws, pretraining vs fine-tuning vs RLHF vs DPO, quantization (INT8, INT4), context window mechanics, KV cache                                         |
| Prompt Engineering          | Zero-shot, few-shot, chain-of-thought, ReAct pattern, structured output, system prompts, prompt injection vulnerabilities                                      |
| LLM Engineering & RAG       | Embeddings (what they are, why they work), vector databases (pgvector, HNSW algorithm), RAG pipeline (chunking strategies, retrieval, reranking, generation)   |
| AI Agents & Agentic Systems | Agent loop (observe → think → act), tool use, multi-agent architectures, MCP protocol, LangGraph, agent memory patterns                                        |
| MLOps                       | ML pipeline architecture, feature stores, model registry, model serving (REST vs gRPC), A/B testing models, data drift vs concept drift, production monitoring |

---

### Track 11: Software Design & Architecture

_10 modules, ~75 pages_

| Module                        | Key Topics                                                                                                                                          |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| SOLID Principles              | Each principle explained with a concrete Java violation → refactored solution. Why they matter for maintainability                                  |
| Design Patterns: Creational   | Factory Method vs Abstract Factory, Builder (fluent API), Singleton (and why it's often a mistake), Prototype, Object Pool                          |
| Design Patterns: Structural   | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy — when each applies                                                                 |
| Design Patterns: Behavioral   | Strategy, Observer, Command, Iterator, Template Method, State, Chain of Responsibility, Mediator, Visitor                                           |
| Clean Architecture            | Dependency rule, layers (entities, use cases, interface adapters, frameworks), ports & adapters (Hexagonal), why it makes testing trivial           |
| Domain-Driven Design          | Ubiquitous language, entities vs value objects, aggregates (consistency boundary), domain services, repositories, bounded contexts, context mapping |
| Event-Driven Design Patterns  | Event storming, domain events vs integration events, event versioning, projections, event sourcing tradeoffs                                        |
| Anti-patterns & Code Smells   | God object, shotgun surgery, feature envy, primitive obsession, anemic domain model, distributed monolith — recognize and refactor each             |
| Architecture Decision Records | What an ADR is, the Nygard template, when to write one, how to version them, ADR examples for common decisions                                      |
| Engineering Documentation     | RFC process (how Google/Stripe do it), design docs (goals, non-goals, alternatives), runbooks, on-call playbooks                                    |

---

### Track 12: Interview & Career

_6 modules, ~40 pages_

| Module                           | Key Topics                                                                                                                                        |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Resume & GitHub Portfolio        | What actually gets you interviews at product companies, portfolio project checklist, how to describe impact (not tasks), LinkedIn signals         |
| Coding Interview Patterns        | The 14 problem patterns (two pointers, sliding window, tree BFS/DFS, dynamic programming, etc.), time management, how to communicate while coding |
| System Design Interview Playbook | 45-min framework (requirements → estimates → high-level → deep dive → bottlenecks), common mistakes, how to drive the conversation                |
| Behavioral Interviews            | STAR method, preparing 8–10 core stories that cover all competencies, engineering leadership signals, navigating conflict/failure questions       |
| Salary Negotiation & Offers      | How to read an offer (base, bonus, equity), equity 101 (options vs RSUs, cliff, vesting), how to counter, Indian vs global comp structures        |
| Staying Relevant Long-term       | How to keep learning without burning out, reading engineering blogs effectively, contributing to open source strategically, building in public    |

> This track's execution tasks are all `design` or `trace` type. They simulate real interview thinking — not knowledge retrieval.

---

### Track 13: Java & JVM Mastery

_12 modules, ~90 pages_

| Module                                 | Key Topics                                                                                                                                                               |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Java Language Fundamentals (Revisited) | Generics deep dive (bounded wildcards, PECS, type erasure, raw types), covariance vs contravariance                                                                      |
| Java Collections Framework             | ArrayList vs LinkedList vs ArrayDeque internals, HashMap (hash function, load factor, resize, tree bins), LinkedHashMap, TreeMap (Red-Black tree), PriorityQueue         |
| Java Streams & Functional Programming  | Lambda mechanics, method references, stream pipeline (lazy evaluation), collectors (groupingBy, partitioningBy, toMap), parallel streams (ForkJoinPool)                  |
| Java I/O & NIO                         | InputStream/OutputStream vs Reader/Writer, NIO channels and buffers, Selector for non-blocking I/O, `Files` utility, memory-mapped files                                 |
| Java Concurrency Primitives            | Thread lifecycle, `synchronized` (monitor locks), `volatile` (visibility guarantee), `AtomicInteger`/`AtomicReference`, `LockSupport`, `ReentrantLock` vs `synchronized` |
| Java Concurrent Collections            | `ConcurrentHashMap` internals (segment locking → CAS), `CopyOnWriteArrayList`, `BlockingQueue` variants, `CountDownLatch`, `CyclicBarrier`, `Semaphore`, `Phaser`        |
| Java Memory Model                      | Happens-before relationship, instruction reordering, visibility without volatile, double-checked locking problem and fix                                                 |
| JVM Internals                          | Class loading (bootstrap/ext/app classloaders), bytecode format, method area vs heap vs stack, JIT compilation (C1 vs C2), tiered compilation                            |
| Garbage Collection Deep Dive           | GC roots, mark phase, sweep vs compact, generational hypothesis, G1GC (regions, mixed GC), ZGC & Shenandoah (concurrent collection), choosing a GC                       |
| Java Performance Profiling             | JFR (Java Flight Recorder), JMC, heap dump analysis, thread dump analysis, GC log parsing, common JVM flags                                                              |
| Project Loom & Virtual Threads         | Platform threads vs virtual threads (carrier thread, pinning), structured concurrency, `ScopedValue`, when virtual threads shine vs when they don't                      |
| Modern Java (11–21)                    | Text blocks, records, sealed classes + pattern matching, `instanceof` pattern, switch expressions, `SequencedCollection`, unnamed patterns                               |

---

### Track 14: Concurrency & Parallel Programming

_8 modules, ~60 pages_

| Module                            | Key Topics                                                                                                                                                   |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Concurrency vs Parallelism        | Conceptual difference, CPU-bound vs I/O-bound tasks, Amdahl's law, when parallelism doesn't help                                                             |
| Thread Safety Deep Dive           | Race conditions, atomicity, visibility, ordering — the three things that can go wrong                                                                        |
| Lock-Free & Wait-Free Algorithms  | Compare-and-swap (CAS), ABA problem and solutions, lock-free stack, lock-free queue, why lock-free ≠ always faster                                           |
| Executor Framework & Thread Pools | `ThreadPoolExecutor` parameters (core size, max size, queue type), `ForkJoinPool`, `ScheduledExecutorService`, `CompletableFuture` chaining                  |
| Reactive Programming              | Reactive Streams specification (Publisher/Subscriber/Subscription/Processor), Project Reactor, operators (map, flatMap, zip, buffer, window), error handling |
| Actor Model                       | Shared-nothing architecture, message passing, Akka actors (conceptually), supervision trees, why actors avoid lock complexity                                |
| Parallel Algorithms               | Parallel sort, parallel reduce, parallel prefix scan, work stealing, theoretical speedup limits                                                              |
| Concurrency Bugs & Debugging      | Deadlock detection (thread dumps), livelock, starvation, priority inversion, tools (jstack, VisualVM)                                                        |

---

### Track 15: Testing & Quality Engineering

_9 modules, ~65 pages_

| Module                           | Key Topics                                                                                                                                                      |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Testing Philosophy               | Test pyramid vs test trophy, what to unit test vs integration test vs E2E test, cost of tests, testing as design tool                                           |
| JUnit 5 Mastery                  | `@Test`, `@ParameterizedTest` (all sources), `@RepeatedTest`, test lifecycle, `@ExtendWith`, nested tests, dynamic tests                                        |
| Mockito Deep Dive                | Mock vs spy vs stub vs fake vs dummy, argument captors, `@InjectMocks`, verification modes, `ArgumentMatchers`, answer implementations                          |
| Spring Boot Testing              | `@SpringBootTest` vs sliced tests (`@WebMvcTest`, `@DataJpaTest`, `@JsonTest`), `MockMvc`, `@MockBean`, `TestRestTemplate`                                      |
| Testcontainers                   | Running real databases/services in tests, `@Container`, `@DynamicPropertySource`, generic containers, network configuration                                     |
| API & Contract Testing           | RestAssured for API tests, consumer-driven contracts with Pact (provider verification, pact broker), OpenAPI contract validation                                |
| TDD & BDD                        | Red-green-refactor discipline, test naming conventions, BDD with Gherkin syntax, Cucumber setup, writing specs as documentation                                 |
| Performance Testing              | Load testing concepts (virtual users, ramp-up, steady state, ramp-down), k6 scripting concepts, interpreting percentiles (p50/p95/p99), identifying bottlenecks |
| Code Coverage & Mutation Testing | JaCoCo — what coverage means and what it doesn't, branch coverage vs line coverage, PIT mutation testing (mutants, kill rate), the right coverage targets       |

---

### Track 16: Distributed Systems

_9 modules, ~70 pages_

| Module                             | Key Topics                                                                                                                                            |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Fallacies of Distributed Computing | The 8 fallacies, partial failure (the defining challenge), failure modes (crash-stop, crash-recovery, Byzantine)                                      |
| CAP Theorem In Depth               | Formal definition, partition tolerance is not optional, CP systems (HBase, ZooKeeper, etcd), AP systems (Cassandra, DynamoDB), real tradeoffs         |
| Consistency Models                 | Linearizability, sequential consistency, causal consistency, eventual consistency, monotonic reads/writes — spectrum from strong to weak              |
| Consensus: Raft                    | Why consensus is necessary, Raft leader election, log replication, safety properties, log matching property, how etcd uses Raft                       |
| Consensus: Paxos & Variants        | Basic Paxos (prepare/promise/accept/learn), Multi-Paxos, why Raft was designed to be understandable vs Paxos                                          |
| Distributed Transactions           | Two-Phase Commit (coordinator failure problem), Three-Phase Commit, saga pattern (orchestration vs choreography), Google Spanner external consistency |
| Replication Strategies             | Single-leader (synchronous vs asynchronous lag), multi-leader (conflict resolution: LWW, CRDTs), leaderless (quorum reads/writes, W+R>N)              |
| Partitioning & Sharding            | Range partitioning, hash partitioning, consistent hashing (virtual nodes), secondary indexes in partitioned systems, rebalancing without downtime     |
| Distributed Clocks                 | Why wall clocks fail (clock skew, leap seconds), Lamport timestamps, vector clocks (causality tracking), Hybrid Logical Clocks (HLC), Google TrueTime |

---

### Track 17: Observability & SRE

_7 modules, ~55 pages_

| Module                     | Key Topics                                                                                                                                                                     |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Observability Fundamentals | Observability vs monitoring, the three pillars (logs/metrics/traces) and why each alone is insufficient, cardinality, the shift from reactive to proactive                     |
| Structured Logging         | Log levels and when to use each, structured vs unstructured logs, correlation IDs, log aggregation (ELK/EFK stack, GCP Cloud Logging), log sampling                            |
| Metrics & Alerting         | Prometheus data model (time series, labels), PromQL (rate, irate, histogram_quantile), recording rules, Grafana dashboard design, alert fatigue                                |
| Distributed Tracing        | OpenTelemetry architecture (SDK, API, Collector), trace context propagation (W3C TraceContext), spans and attributes, Jaeger, sampling strategies (head vs tail)               |
| SLOs, SLIs & Error Budgets | Defining SLIs for your service, SLO target selection (why 99.99% is often wrong), error budget burn rate alerting (fast burn vs slow burn), error budget policy                |
| Incident Management        | Incident classification and severity, incident commander role, communication templates, postmortem structure (timeline, contributing factors, action items), blameless culture |
| Chaos Engineering          | Steady-state hypothesis, blast radius minimization, GameDays, Chaos Monkey principles, chaos in Kubernetes (Chaos Mesh, LitmusChaos)                                           |

---

### Track 18: Computer Networks & Protocols

_8 modules, ~60 pages_

| Module                         | Key Topics                                                                                                                                                                  |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TCP Deep Dive                  | 3-way handshake, sequence numbers, ACKs, sliding window, flow control (receiver window), congestion control (slow start, congestion avoidance, fast retransmit, CUBIC, BBR) |
| UDP & QUIC                     | Why UDP exists, UDP use cases (DNS, gaming, video), QUIC protocol (0-RTT, multiplexing without head-of-line blocking, connection migration)                                 |
| HTTP/1.1 vs HTTP/2 vs HTTP/3   | HTTP/1.1 problems (head-of-line blocking, connection limits), HTTP/2 (multiplexing, header compression/HPACK, server push), HTTP/3 (QUIC-based)                             |
| TLS 1.3 Deep Dive              | TLS record protocol, handshake (1-RTT vs 0-RTT), key exchange (ECDHE), certificate validation, OCSP stapling, certificate transparency, mTLS                                |
| DNS Architecture               | Recursive vs authoritative resolution, resolver caching, TTL implications, DNSSEC, split-horizon DNS, DNS over HTTPS/TLS, common DNS attack vectors                         |
| CDN Internals                  | PoP architecture, anycast routing, cache headers (`Cache-Control`, `ETag`, `Vary`), origin shield, cache invalidation, Cloudflare vs AWS CloudFront architecture            |
| Network Security               | DDoS types and mitigation (volumetric, protocol, application layer), WAF concepts, BGP hijacking, rate limiting at network layer, network segmentation                      |
| Service & Container Networking | Virtual networks (veth pairs, network namespaces), overlay networks (VXLAN), NAT and port forwarding, CNI plugins in Kubernetes, kube-proxy modes (iptables, IPVS)          |

---

### Track 19: API Design & Ecosystem

_7 modules, ~50 pages_

| Module                          | Key Topics                                                                                                                                                                             |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| REST Maturity & Hypermedia      | Richardson Maturity Model (levels 0–3), HATEOAS done right, why most APIs are not truly RESTful, when hypermedia is worth the complexity                                               |
| OpenAPI & API-First Development | Contract-first vs code-first, OpenAPI 3.1 spec anatomy, code generation (client SDKs, server stubs), Spectral linting, breaking change detection                                       |
| GraphQL Architecture            | Type system and schema design principles, resolver execution model, N+1 problem (DataLoader batching), federation (Apollo Federation), subscriptions, persisted queries                |
| gRPC Deep Dive                  | Protobuf wire format (why it's compact), all 4 RPC types with use cases, error model (Status codes, rich error details), deadlines vs timeouts, interceptors, reflection               |
| AsyncAPI & Event-Driven APIs    | Designing async APIs (channels, messages, bindings), CloudEvents standard, schema registry and Avro, API-first for event-driven systems                                                |
| API Gateway Patterns            | Gateway responsibilities breakdown, authentication delegation, request transformation, response aggregation (BFF pattern), rate limiting in the gateway, API versioning at the gateway |
| API Lifecycle & Governance      | Semantic versioning for APIs, deprecation policy, changelog conventions, consumer notification, generating client SDKs across languages, internal vs external API governance           |

---

### Track 20: Programming Paradigms & Language Theory

_6 modules, ~45 pages_

| Module                                | Key Topics                                                                                                                                                                   |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Object-Oriented Programming Deep Dive | Polymorphism (subtype, parametric, ad-hoc), inheritance vs composition (why favor composition), SOLID revisited through OOP lens                                             |
| Functional Programming Concepts       | Pure functions and referential transparency, immutability (why it matters for concurrency), higher-order functions, function composition, functors and monads (conceptually) |
| Reactive Programming Paradigm         | Dataflow programming, push vs pull models, the reactive manifesto, Rx pattern, marble diagrams                                                                               |
| Type Systems                          | Static vs dynamic, strong vs weak, nominal vs structural typing, algebraic data types (product types, sum types), generics vs templates, dependent types (concept only)      |
| Metaprogramming & Reflection          | Java reflection API, `java.lang.reflect`, annotations (retention, target), annotation processors, AspectJ/AOP concepts, code generation at build time vs runtime             |
| Language Internals Comparison         | How Go handles concurrency (goroutines, channels) vs Java, Rust ownership model vs GC, Python GIL, JavaScript event loop vs Java thread model — concepts, not syntax         |

---

## 15. Progress & Mastery Computation

```
Completion %   = completed_pages / total_pages * 100  (per track, module, topic, overall)

Mastery %      = mastered_topics / total_topics * 100
                 -- This is the number that actually matters

DSA Progress = {
  solved: count(status='solved'),
  attempted: count(status='attempted'),
  by_pattern: [ { pattern, weakness_score, solved, attempted } ]
}

Weak Areas     = topics WHERE mastery_level = 'weak'
               + topics WHERE last_engaged > 21 days ago AND mastery_level = 'mastered'
               + dsa_patterns WHERE weakness_score > 0.6

Activity Score (daily) =
  Σ (pages_read_simple * 1) +
  Σ (pages_read_deep * 2) +
  Σ (pages_read_system * 3) +
  Σ (recall_checks * 3) +
  Σ (execution_tasks * 4) +
  Σ (dsa_solved * 2)
```

All of these are computed server-side. Completion and activity score are cached in Redis (TTL: 5 min). Mastery levels and weak area signals are recomputed on every meaningful event (page complete, recall submit, DSA status update) and on a nightly background job that applies the 21-day decay rule.

---

## 16. Search

### Phase 1: PostgreSQL Full-Text Search

```sql
ALTER TABLE pages ADD COLUMN search_vector tsvector
  GENERATED ALWAYS AS (
    setweight(to_tsvector('english', title), 'A') ||
    setweight(to_tsvector('english', coalesce(content_simple, '')), 'B') ||
    setweight(to_tsvector('english', coalesce(content_deep, '')), 'C')
  ) STORED;

CREATE INDEX pages_search_idx ON pages USING GIN(search_vector);

SELECT id, title, ts_headline('english', content_simple, q) AS excerpt
FROM pages, plainto_tsquery('english', 'circuit breaker pattern') q
WHERE search_vector @@ q
ORDER BY ts_rank(search_vector, q) DESC
LIMIT 20;
```

### Phase 2 (later): Elasticsearch

When search load grows, migrate to Elasticsearch. Index pages + DSA problems + algorithms. Add semantic search via embeddings (future).

---

## 17. Security Architecture

### HTTPS

- All traffic over TLS 1.2+.
- Frontend: Vercel handles TLS termination automatically.
- Backend: GCP Cloud Run with managed certificates.
- HTTP → HTTPS redirect enforced at infra level.

### JWT Flow

```
1. Login → Server issues Access Token (15min TTL) + Refresh Token (7 days TTL)
2. Access Token stored in memory (React state), NOT localStorage (XSS risk)
3. Refresh Token stored in HttpOnly, Secure, SameSite=Strict cookie
4. Silent refresh: ~30s before access token expiry, frontend calls /auth/refresh
5. Logout: Refresh token deleted from DB + cookie cleared
6. Redis blocklist for invalidated tokens (logout-before-expiry support)
```

### Input Validation

- All API inputs validated with Spring Validation (`@Valid`, `@NotBlank`, `@Size`, etc.)
- SQL injection: impossible via JPA/Hibernate parameterized queries
- XSS: Content is read-only (admin-authored), but all user inputs (notes, self-assessments) sanitized on save

---

## 18. Content Authoring

In Phase 1, all content is written by you (or AI-assisted) and stored directly in the DB via a seed SQL script. No CMS needed.

**Content workflow:**

1. Write pages in Markdown in a `/content` folder in the repo. Each page has up to three depth files: `01-what-is-di.simple.md`, `01-what-is-di.deep.md`, `01-what-is-di.system.md`.
2. A seed script (`ContentSeeder.java`) reads all markdown files, parses front matter, pre-computes `tts_text` for each depth, and inserts into PostgreSQL.
3. Rerunning the seeder does upsert (update on slug conflict), so content can be iteratively improved without resetting user progress.
4. Recall prompts and execution tasks are authored as YAML sidecar files alongside the content.

**Front matter format:**

```markdown
---
track: backend
module: spring-boot
topic: dependency-injection
page: 01-what-is-di
depth: simple
title: What is Dependency Injection?
order: 1
---

Dependency Injection (DI) is a design pattern where an object's dependencies
are provided from the outside rather than created internally...
```

---

## 19. Build Phases

### Phase 1 — Foundation (2 weeks)

- [ ] Spring Boot project scaffold: Auth (register/login/JWT), User model
- [ ] PostgreSQL schema: all tables created and seeded with dummy data
- [ ] Redis setup: streak caching, JWT blocklist, recall queue
- [ ] Core REST APIs: course hierarchy, page fetch, progress endpoints
- [ ] Next.js scaffold: auth pages, basic reader layout, API client

### Phase 2 — Reader Experience (2 weeks)

- [ ] Full reader UI: sidebar nav, breadcrumb, prev/next, markdown rendering
- [ ] Depth mode toggle: Simple / Deep / System (per page)
- [ ] TTS integration: Web Speech API, play/pause/speed, code block skipping, depth-aware
- [ ] Progress marking: complete page with depth recorded, visual state in sidebar
- [ ] Bookmarks: add/remove, bookmarks list page

### Phase 3 — Intelligence Layer (1.5 weeks)

- [ ] Topic overview page: pages + execution task + recall check section
- [ ] Mastery computation: `user_topic_mastery` updates on page complete + recall submit
- [ ] Recall flow: prompts surfaced after all pages complete, score submission, mastery update
- [ ] Weak area detection: nightly decay job + immediate downgrade on low recall score
- [ ] Dashboard: weak areas panel, next-recommended panel, mastery % vs completion %

### Phase 4 — DSA Module (1 week)

- [ ] DSA UI: categories, algorithm pages, problem viewer
- [ ] Problem status with duration tracking: unseen/attempted/solved/revisit
- [ ] Pattern-level weakness scoring: `user_dsa_pattern_signal` updates
- [ ] Intelligent problem queue: weakness-weighted sort

### Phase 5 — Dashboard & Streaks (0.5 weeks)

- [ ] Weighted heatmap component (activity score, not raw page count)
- [ ] Streak tracking (meaningful action required, not just login)
- [ ] Dashboard page: mastery overview, weak areas, streak card, DSA pattern breakdown

### Phase 6 — Execution Layer (Enhanced) (1.5 weeks)

- [ ] Execution task authoring format (YAML sidecar) with reasoning criteria
- [ ] Task seeder: reads YAML, inserts into execution_tasks
- [ ] Task UI: self-assessment form, timer, skip option, post-submission comparison
- [ ] Engagement depth computation and mastery gates

### Phase 7 — Active Thinking Layers (2 weeks)

- [ ] Thinking Validation: keyword matching, anti-pattern detection, calibration tracking
- [ ] Concept Graph: seed relationships, query graph, display on topic overview/dashboard
- [ ] Failure Simulation: scenario UI, diagnosis flow, red herring tracking
- [ ] Structured Output: audience-aware prompts, rubric self-evaluation UI
- [ ] Constraint Modes: user preferences, persistent timers via Redis

### Phase 8 — Content (ongoing, ~4–6 weeks)

- [ ] Write/generate all 20 tracks × simple depth content
- [ ] Write/generate deep + system depth for highest-priority topics
- [ ] Write 200 DSA problems + solutions + pattern tags
- [ ] Author reasoning expectations, output prompts, failure scenarios, concept edges
- [ ] Seed all content to DB

### Phase 9 — Polish (1 week)

- [ ] Full-text search implementation
- [ ] Notes per page
- [ ] Streak freeze mechanic
- [ ] Mobile responsive reader
- [ ] Performance audit

---

## 20. Folder Structure

```
forge/
├── backend/                          # Spring Boot
│   ├── src/main/java/com/forge/
│   │   ├── auth/                     # JWT, Spring Security config
│   │   ├── user/                     # User entity, service, controller
│   │   ├── course/                   # Track/Module/Topic/Page CRUD
│   │   ├── progress/                 # User progress, daily activity
│   │   ├── intelligence/             # Mastery engine, weak area service, recall
│   │   ├── dsa/                      # Algorithm, problem entities, pattern signals
│   │   ├── execution/                # Execution tasks, engagement depth
│   │   ├── validation/               # Thinking validation, expectation matching
│   │   ├── graph/                    # Concept graph edges, cross-track queries
│   │   ├── failure/                  # Failure scenarios, diagnosis logic
│   │   ├── output/                   # Structured output, rubric evaluation
│   │   ├── constraints/              # User preferences, timer state management
│   │   ├── search/                   # Full-text search service
│   │   ├── analytics/                # Session ping, heatmap data
│   │   ├── scheduler/                # Nightly mastery decay job
│   │   └── common/                   # DTOs, exceptions, config
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   └── db/migration/             # Flyway migration scripts
│   └── build.gradle
│
├── frontend/                         # Next.js 14
│   ├── app/
│   │   ├── (auth)/login, register
│   │   └── (app)/
│   │       ├── dashboard/
│   │       ├── learn/[track]/[module]/[topic]/[page]/
│   │       ├── dsa/[...], dsa/queue/
│   │       ├── failures/             # Failure scenario browser
│   │       ├── weak-areas/
│   │       ├── bookmarks/
│   │       ├── settings/             # Constraint preferences
│   │       └── search/
│   ├── components/
│   │   ├── reader/                   # PageReader, TTSBar, ProgressSidebar, DepthToggle, ConceptGraphPanel
│   │   ├── dashboard/                # Heatmap, StreakCard, WeakAreasPanel, MasteryBar, EngagementStats
│   │   ├── topic/                    # TopicHub, RecallCheck, ExecutionTask, ReasoningValidation, OutputPrompt
│   │   ├── dsa/                      # ProblemCard, AlgorithmDetail, PatternWeakness
│   │   └── failures/                 # ScenarioViewer, DiagnosisForm, RevealPanel
│   ├── lib/
│   │   ├── api.ts                    # Typed API client
│   │   └── tts/useTTS.ts
│   └── package.json
│
├── content/                          # Raw markdown course content
│   ├── backend/spring-boot/dependency-injection/
│   │   ├── 01-what-is-di.simple.md
│   │   ├── 01-what-is-di.deep.md
│   │   ├── 01-what-is-di.system.md
│   │   ├── recall.yaml               # Recall prompts
│   │   ├── execution.yaml            # Execution tasks + criteria
│   │   ├── validation.yaml           # Reasoning expectations
│   │   ├── graph.yaml                # Concept edges
│   │   ├── failures.yaml             # Failure scenarios
│   │   └── output.yaml               # Structured output prompts
│   └── ...
│
├── scripts/
│   └── ContentSeeder.java            # Parses /content and seeds DB
│
└── docker-compose.yml                # Local dev: PostgreSQL + Redis
```

---

## 21. Estimated Scope

| Metric                 | Target             |
| ---------------------- | ------------------ |
| Tracks                 | 20                 |
| Modules                | ~186               |
| Topics                 | ~300               |
| Pages (simple depth)   | ~1,500             |
| Pages (deep + system)  | ~600 (Phase 2+)    |
| DSA Algorithms         | 50                 |
| DSA Problems           | 200                |
| Recall prompts         | ~600 (2 per topic) |
| Execution tasks        | ~200 (1 per topic) |
| Estimated reading time | 150–200 hours      |
| Estimated build time   | 9–11 weeks         |
| Backend endpoints      | ~48                |
| DB tables              | 30                 |

---

## 22. Future Features (Post-v1)

- **PDF Export:** Export any track/module as a formatted PDF for offline reading.
- **Mobile App:** React Native reader with offline page caching.
- **AI Tutor:** "Ask a question about this page" powered by Claude API with the page as context. Constrained to the current depth layer — if you're in `simple`, the tutor explains simply.
- **Leaderboard:** Compare your mastery score (not completion) with friends (optional, invite-based).
- **Annotations:** Highlight text on a page and add inline comments.
- **Semantic Search:** Embedding-based search via pgvector — find pages by concept, not just keyword.
- **Automated Validation Feedback:** Replace keyword matching in validation layers with an LLM call to generate specific, conversational feedback on reasoning gaps.

---

_Architecture version: 3.0 | Author: Dheeraj | Date: May 2026_
_Revised: Thinking Validation, Concept Graph, Failure Simulation, Constraint Modes, Structured Output, Enhanced Execution Friction._
