# Study Buddy

An adaptive study companion that manages multiple knowledge bases with independent progress tracking. Teaches, quizzes, creates scenarios, assigns projects, and tracks mastery across 6 levels with evidence-based promotions.

## Setup

1. Clone this repo
2. Configure your AI coding assistant to use `SKILL.md` as a skill/prompt
3. Optionally set `STUDY_BUDDY_DATA` environment variable to a custom data directory (defaults to `~/.study-buddy`)

## Quick Start

- `/study-buddy` — List all topics
- `/study-buddy [topic]` — Start studying a topic
- `/study-buddy generate https://github.com/user/repo` — Generate a KB from a codebase
- `/study-buddy generate-from-seed my-project` — Generate from a seed file
- `/study-buddy enrich [topic]` — Enrich an existing KB

## Modes

| Mode | Trigger | Description |
|------|---------|-------------|
| LEARN | "teach me", "explain" | Teach from first principles |
| QUIZ | "quiz me", "test me" | Test knowledge with questions |
| SCENARIO | "scenario", "troubleshoot" | Real-world exercises |
| PROJECT | "assign project" | Hands-on builds |
| MASTERY CHALLENGE | "challenge me" | Formal assessment |
| STATUS | "study status", "progress" | Progress dashboard |
| PATH | "learning path", "study plan" | Sequenced learning plan |

## Data Layout

```
~/.study-buddy/
  {topic-slug}/
    study.yaml                # topic metadata
    knowledge-base.yaml       # structural KB (no user state)
    progress.yaml             # your mastery progress
    docs/                     # generated study guides
    paths/                    # saved learning paths
    sandbox/                  # practice challenges
```

## Creating a Knowledge Base

### From a Codebase
```
/study-buddy generate https://github.com/user/repo
```

### From a Seed File
Place a seed file at `~/.study-buddy/seeds/my-project.seed.yaml` (see `examples/knowledge-base.seed.yaml` for the format), then:
```
/study-buddy generate-from-seed my-project
```

### Manually
Create `~/.study-buddy/my-topic/study.yaml` and `knowledge-base.yaml` following the schemas in `examples/`.

## Examples

- `examples/study.yaml` — topic metadata format
- `examples/knowledge-base-snippet.yaml` — KB structure with 10 topics
- `examples/progress.yaml` — progress tracking format
- `examples/knowledge-base.seed.yaml` — seed file for KB generation

## References

Detailed specifications for each aspect of the system live in `references/`:

- `interaction-modes.md` — 7 mode behavioral specs
- `level-system.md` — mastery levels and promotion rules
- `yaml-editing-patterns.md` — safe YAML edit patterns
- `sandbox-generation.md` — practice environment design
- `sandbox-verify-output.md` — verification output format
- `study-guide.md` — recommended study workflows
- `kb-generation-guide.md` — KB generation from source code
- `kb-enrichment-guide.md` — KB enrichment methodology
- `guide-generation.md` — study guide generation
- `path-yaml-schema.md` — learning path schema
- `seed-schema.md` — seed file format
