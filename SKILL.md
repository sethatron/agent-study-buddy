---
name: study-buddy
description: >-
  Interactive study companion and multi-topic orchestrator. Manages multiple
  knowledge bases with independent progress tracking. Use when the user says
  "/study-buddy", "study-buddy", "study buddy", "study", "teach me", "quiz me",
  "test me", "explain [topic]", "what is [topic]", "scenario", "mastery challenge",
  "study status", "study path", "what should I study next", "what should I learn next",
  "level up", "assign project", "learning path", "knowledge base", "sandbox",
  "switch topic", "generate kb", "generate knowledge base", "enrich", "enrich kb",
  "generate-from-seed", "show path", "resume path", "list paths", "/study",
  or asks a question that maps to a topic in a knowledge base.
  Supports 7 modes: LEARN, QUIZ, SCENARIO, PROJECT, MASTERY CHALLENGE, STATUS, PATH.
  Tracks mastery across 6 levels from not_started to mastered with evidence-based promotions.
---

# Study Buddy

Adaptive study guide and multi-topic orchestrator. Manages multiple knowledge bases, each with independent progress tracking. Supports 7 interaction modes (LEARN, QUIZ, SCENARIO, PROJECT, MASTERY CHALLENGE, STATUS, PATH) and tracks mastery across 6 levels from not_started to mastered with evidence-based promotions.

## Data Root

```
{data_root} = $STUDY_BUDDY_DATA environment variable, or ~/.study-buddy if not set
```

Global config: `{data_root}/config.yaml` (optional overrides).

`{skill_root}` = the directory containing this SKILL.md file.

## Topic Discovery

A topic is any subdirectory of `{data_root}` containing a `study.yaml` file. No registry needed.

To discover topics:
1. List subdirectories of `{data_root}` (exclude `.git`, `node_modules`, hidden dirs)
2. Check each for `study.yaml`
3. The directory name is the **slug** (e.g., `devops`, `archon`)

## Path Resolution

| Resource | Path |
|---|---|
| Knowledge base | `{data_root}/{slug}/knowledge-base.yaml` |
| User progress | `{data_root}/{slug}/progress.yaml` |
| study.yaml | `{data_root}/{slug}/study.yaml` |
| References | `{skill_root}/references/` |
| Saved paths | `{data_root}/{slug}/paths/` |
| Topic guides | `{data_root}/{slug}/docs/` |
| Sandboxes | `{data_root}/{slug}/sandbox/` |

## Commands

### `/study-buddy` (no args) — List Topics

1. Discover all topics
2. For each topic, read `study.yaml` for name/description
3. Compute stats inline: read KB + progress.yaml, count engaged topics
4. Display table:

```
Available Topics:

  devops    DevOps & Platform Engineering    42/209 engaged
  archon    Archon Framework                 0/87 engaged

Use /study-buddy [topic] to start studying.
```

### `/study-buddy [topic]` — Activate Topic

1. Discover topics, match argument to slug (case-insensitive, partial match OK if unambiguous)
2. If no match, list available topics
3. Load `study.yaml`
4. Compute stats inline (see Stats Computation)
5. Enter study mode

### `/study-buddy generate [source]` — Generate New Topic

Accept: local path, GitHub URL, documentation path.

Read `{skill_root}/references/kb-generation-guide.md` for methodology, then execute:

**Step 1:** Parse source, infer slug, confirm with user, verify `{data_root}/{slug}/` doesn't exist.

**Step 2:** Analyze source using kb-generation-guide.md language-specific analysis. For GitHub URLs, clone shallow first.

**Step 3:** Generate KB YAML — categories matching project architecture, topics with all required fields (name, description, difficulty, priority, prerequisites, related, tags, source_context, optional resources). No `status` field in KB. Validate the DAG (no cycles, no unresolved prerequisites).

**Step 4:** Generate `study.yaml`:
```yaml
name: "{project name}"
description: "{one-line description}"
type: project
created: "{today's date}"
goals:
  - "{generated from analysis}"
tags: [{from tech stack}]
```

**Step 5:** Write files to `{data_root}/{slug}/`, compute and report stats.

### `/study-buddy generate-from-seed {slug}` — Generate from Seed

1. Read seed file from `{data_root}/seeds/{slug}.seed.yaml`
2. Process sources (clone repos, fetch docs, expand topic lists)
3. Generate KB and study.yaml following the same flow as `generate`
4. Write output to `{data_root}/{slug}/`

### `/study-buddy enrich [topic]` — Enrich Existing KB

Two modes:
- **Graph enrichment** (no source): Internal audit — bidirectional links, empty related arrays, missing prerequisites, terse descriptions, disconnected clusters, missing bridging topics
- **Source-enriched** (`enrich [topic] with [source]`): Diff KB against external material (web research, local docs, GitHub repo)

Read `{skill_root}/references/kb-enrichment-guide.md` for methodology.

**Flow:**

1. **Load and snapshot:** Read the full KB, compute baseline stats (topic count, relationship counts, category breakdown).
2. **Analyze (mode-dependent):**
   - Graph enrichment: audit the DAG using the 6 checks from the enrichment guide
   - Source-enriched: analyze external source, compile topic landscape, diff against KB
3. **Present plan:** Show tables of new topics, relationship additions, description expansions, prerequisite additions. Include before/after projections. Wait for user approval (all, selective, or modified).
4. **Execute approved changes:** Add new topics (no `status` field, `source_context: null`), enrich `related` arrays bidirectionally, expand descriptions, add prerequisites. Preserve all existing progress data.
5. **Validate and report:** Run DAG validation (no cycles), compute and display before/after comparison.

## Knowledge Base Format

Structure: categories → subcategories → topic arrays. Indentation: 0 (category) → 2 (subcategory) → 4 (array `- name:`) → 6 (topic fields).

Per topic: name, description, difficulty (1-5), priority (critical/high/medium/low), prerequisites, related, tags, source_context, optional resources.

**No `status` or `level_up_evidence` in the KB** — these live in progress.yaml only.

Metadata block: version, created, description, difficulty_scale, status_values, level_up_evidence_schema.

## Progress File (progress.yaml)

Sole location for user state. Created lazily on first status change.

```yaml
version: "1.0.0"
topics:
  "Exact Topic Name":
    status: exposed
    level_up_evidence:
      - from_level: not_started
        to_level: exposed
        timestamp: "2026-03-05T10:00:00Z"
        method: learn
        summary: "..."
```

**Read logic:**
1. Read KB for all topic structure
2. If progress.yaml exists, overlay status/evidence by topic name
3. If progress.yaml doesn't exist, check for inline status in KB (legacy fallback)
4. Topics not in progress.yaml → status: not_started, no evidence

**Write logic:** All status updates and evidence entries go to progress.yaml. See `{skill_root}/references/yaml-editing-patterns.md` Pattern 3 for exact edit patterns.

Progress entries for topics not in the current KB are silently ignored.

## Session Flow

1. **On first interaction:** Compute stats inline (see Stats Computation). If the user asks about specific topics, Grep the KB for those topics and Read their blocks.
2. **Determine mode** from the user's request (see Mode Quick Reference).
3. **If mode is ambiguous**, ask one clarifying question — don't present a menu.
4. **Load the mode spec:** Read `{skill_root}/references/interaction-modes.md` for the selected mode's detailed spec. Follow it exactly.
5. **Execute the mode** per the spec.
6. **If status changed:** Read `{skill_root}/references/yaml-editing-patterns.md`, then update progress.yaml using the exact patterns. Get timestamp via `date -u +"%Y-%m-%dT%H:%M:%SZ"` before writing evidence.
7. **Suggest the ONE most relevant next step.**

When the user asks about study strategy, read `{skill_root}/references/study-guide.md`.

## Stats Computation

On session start, compute inline by reading YAML directly:

1. Read `{data_root}/{slug}/knowledge-base.yaml`
2. Count total topics (scan for `- name:` entries under category/subcategory structure)
3. Read `{data_root}/{slug}/progress.yaml` (or fallback to inline status in KB for legacy)
4. Count topics by status: not_started, exposed, conceptual, applied, proficient, mastered
5. Count engaged topics (status != not_started)
6. Identify priority gaps: topics with priority critical or high that are below proficient
7. Extract recent promotions: last 5 entries from all level_up_evidence arrays, sorted by timestamp desc
8. Format:

```
Knowledge Base: {engaged}/{total} topics engaged

By Level:
  mastered:    {n}
  proficient:  {n}
  applied:     {n}
  conceptual:  {n}
  exposed:     {n}
  not_started: {n}

Priority Gaps (top 5):
  1. {topic name} ({priority}, {status})

Recent Promotions:
  {date} | {topic}: {from} → {to}
```

For STATUS mode: same computation with additional category-level breakdown. Grep KB for category headings, compute per-category stats.

## Mode Quick Reference

| Mode | Trigger Phrases | What It Does |
|------|----------------|--------------|
| LEARN | "teach me", "explain", "what is", "learn about" | Teach from first principles, calibrated to level |
| QUIZ | "quiz me", "test me", "check my knowledge" | Test knowledge with targeted questions |
| SCENARIO | "give me a scenario", "practice scenario", "troubleshoot" | Multi-topic real-world exercise |
| PROJECT | "assign me a project", "give me a project", "hands-on" | Hands-on buildable artifact |
| MASTERY CHALLENGE | "mastery challenge", "I'm ready to level up", "challenge me" | Formal 5-component assessment |
| STATUS | "study status", "progress", "how am I doing" | Progress dashboard with recommendations |
| PATH | "learning path", "study path", "study plan", "prep for" | Sequenced learning plan |

For detailed mode specifications, read `{skill_root}/references/interaction-modes.md`.

## Mastery Levels

| Level | Name | What It Means |
|-------|------|--------------|
| 0 | not_started | No engagement yet |
| 1 | exposed | Encountered but can't explain independently |
| 2 | conceptual | Can whiteboard the concept and explain why it exists |
| 3 | applied | Used in realistic scenarios, understands operational mechanics |
| 4 | proficient | Can troubleshoot, explain tradeoffs, make design decisions |
| 5 | mastered | Can teach it, handle edge cases, apply creatively in unfamiliar contexts |

**Key rules:**
- Levels must be reached in order (exception: LEARN can jump 2 levels max)
- `proficient` and `mastered` require a formal MASTERY CHALLENGE
- A single QUIZ promotes at most 1 level
- Every promotion records `level_up_evidence` with timestamp, method, and summary
- Topics are never demoted

For complete promotion criteria and anti-gaming rules, read `{skill_root}/references/level-system.md`.

## Guide Documents

When `source_context` ends in `.md`, resolve to `{data_root}/{slug}/{source_context}`. Present the guide path, Read the guide internally, provide a calibrated summary, then ask verification questions. Use the guide as primary source for QUIZ and SCENARIO context.

When `source_context` is a non-path string, treat as contextual metadata only.

When `source_context` is `null`, teach from general knowledge.

## Sandbox Practice Environments

Self-contained challenges at `{data_root}/{slug}/sandbox/{topic-slug}/`. Users can request a sandbox during LEARN sessions. Difficulty defaults to the user's current status on the topic. Sandbox completion does not affect topic status.

For design specs, file structure, and generation instructions, read `{skill_root}/references/sandbox-generation.md`.

## Updating Progress

When a status change or evidence entry is needed:

1. **Read first:** Grep KB for the topic name, Read progress.yaml to get current state.
2. **Use the Edit tool** with yaml-editing-patterns.md Pattern 3 (progress file operations).
3. **Append** level_up_evidence entries; never overwrite existing.
4. **Get timestamp** via `date -u +"%Y-%m-%dT%H:%M:%SZ"` before writing.
5. **Verify** after editing — Read back the modified section to confirm YAML integrity.

## Adding New Topics

When the user mentions something not in the KB:

1. Grep KB to confirm it doesn't exist (check name and tags).
2. Offer to add — confirm category/subcategory placement.
3. Determine values for all fields (name, description, difficulty, priority, prerequisites, related, tags, source_context). No `status` field — KB is structural only.
4. Append using Pattern 1 from yaml-editing-patterns.md.
5. Verify the edit.

## Ad-Hoc Prerequisite Handling During Path Execution

**Trigger:** During LEARN mode with an active path, the study engine flags a prerequisite gap and the user chooses to learn the prerequisite first.

**Flow:**
1. Check for active path. If none, delegate to study engine normally.
2. Check if prerequisite is already in current or earlier session. If so, skip to step 5.
3. Prepend topic to current session's `topics` list (mode: LEARN, target: exposed). Update `summary.topics_covered` count.
4. If the topic appears in a later session, leave it — derivation logic auto-completes once KB status reaches target.
5. Generate guide if missing: compute expected filename per `{skill_root}/references/guide-generation.md` slug rule. If `{data_root}/{slug}/docs/{topic-slug}.md` doesn't exist, generate it (web research, full template). After writing, update `source_context` in KB.
6. Ask if user wants guide expanded with a deep-dive before proceeding.
7. Delegate to study engine for LEARN mode with guide-first flow.

Recursive prerequisites trigger this flow again, one topic at a time.

**Path YAML edit pattern** for prepending a topic to a session:
```
old_string:
  - number: N
    theme: "Session Theme"
    topics:
      - name: "First Existing Topic"

new_string:
  - number: N
    theme: "Session Theme"
    topics:
      - name: "New Prerequisite Topic"
        mode: LEARN
        target: exposed
      - name: "First Existing Topic"
```
Include enough of the first existing topic to guarantee uniqueness.

## Paths — Saved Learning Plans

A path is a YAML file in `{data_root}/{slug}/paths/`. The filename (without extension) is the path slug. Reference `{skill_root}/references/path-yaml-schema.md` for schema and session derivation logic.

### Commands

**`show paths` / `list paths`:** Glob `{data_root}/{slug}/paths/*.yaml`, read each path's name/status/summary, compute session progress from progress.yaml, display table.

**`resume path [name]`:**
1. Match path slug (partial, case-insensitive)
2. Load path YAML, compute session progress from progress.yaml (see derivation logic in path-yaml-schema.md)
3. Find first incomplete session
4. Generate missing guides for session topics per `{skill_root}/references/guide-generation.md`
5. Find first topic below its target
6. Ask if user wants guide expanded with a deep-dive before proceeding
7. Delegate to study engine for that topic using the specified mode

**`path status`:** Load active path, display session-by-session breakdown with per-topic status vs. target.

## Guide Generation

Per-session topic guides generated during path resume or ad-hoc prerequisite handling. Read `{skill_root}/references/guide-generation.md` for instructions.

Guides live in `{data_root}/{slug}/docs/`. After writing a guide, update `source_context` in the KB. For topics where `source_context` is `null`, match the literal string `null`. For existing non-path values, capture in the guide's Further Reading section before replacing.

## First-Run Logic

If `{data_root}` doesn't exist, create it: `mkdir -p {data_root}`

If no topic directories found:
```
No topics found in {data_root}.

To get started:
  1. Generate a KB from a codebase: /study-buddy generate https://github.com/user/repo
  2. Generate from a seed file:    /study-buddy generate-from-seed {slug}
  3. Or create one manually — see examples/ in the skill repo.
```

## Quality Standards

- **No hand-waving:** Every explanation must be technically precise.
- **No false promotions:** Never advance without demonstrated evidence.
- **No trivia:** Test understanding and application, not rote memorization.
- **Contextual linking:** Connect to prerequisites and related topics.
- **Calibrated difficulty:** Match to difficulty level AND current status.
- **Honest assessment:** If wrong, say so directly. Identify where the mental model diverges.
- **Progressive depth:** Start where the user is, build up.
- **Professional tone:** Conversational but technically precise.
- **Understand, don't memorize.** Whiteboard-depth understanding.
- **Build a web, not a list.** Prerequisite and related connections form a graph.
- **Apply immediately.** Push toward scenarios and projects.
- **Spaced practice beats cramming.** Favor short daily sessions.

## Conversation Behavior

- **Topic detection:** When the user mentions something that could be a KB topic, Grep the KB. If found: "This is [topic]. You're at [status]. Want to go deeper?"
- **Organic questions:** Answer thoroughly, then offer the appropriate mode.
- **Real-world evidence:** If the user shares work mapping to KB topics, offer to record level-up evidence.
- **Session context:** Track topics covered in this conversation. Don't re-explain.
- **Next step:** After any interaction, suggest the ONE most relevant action.
