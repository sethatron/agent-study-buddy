# Seed File Schema

Seed files define a knowledge base to be generated. They describe the source material and generation parameters.

## File Location

Seed files live at `{data_root}/seeds/{slug}.seed.yaml`.

## Schema

```yaml
version: "1.0.0"
name: "Project Name"
slug: "project-name"
description: "One-line description"
type: project | domain | certification

sources:
  - type: github
    url: "https://github.com/user/repo"
    branch: main
  - type: docs
    url: "https://docs.example.com"
  - type: topic_list
    topics:
      - "Topic A"
      - "Topic B"

goals:
  - "Understand full architecture"

tags: [kubernetes, go]

options:
  min_topics: 20
  max_topics: 150
  difficulty_range: [1, 5]
  include_testing: true
  include_deployment: true
```

## Field Reference

| Field | Type | Required | Description |
|---|---|---|---|
| version | string | yes | Schema version, currently "1.0.0" |
| name | string | yes | Human-readable project name |
| slug | string | yes | URL-safe identifier: 3-50 chars, lowercase, alphanumeric + hyphens, must start/end with alphanumeric |
| description | string | yes | One-line description |
| type | enum | yes | `project`, `domain`, or `certification` |
| sources | list | yes | At least 1 source entry |
| goals | list | yes | At least 1 learning goal |
| tags | list | no | Freeform tags |
| options | object | no | Generation parameters |

## Source Types

### github
Clone and analyze a repository. Requires `url`. Optional `branch` (defaults to default branch).

### docs
Fetch and analyze documentation. Requires `url`.

### topic_list
Flat list of topic names to seed the KB. Requires `topics` with 3+ entries. No code analysis — relationships are inferred from domain knowledge.

## Slug Validation

Pattern: `^[a-z0-9][a-z0-9-]{1,48}[a-z0-9]$`

- 3-50 characters
- Lowercase alphanumeric and hyphens only
- Must start and end with alphanumeric
- No consecutive hyphens

## Options

| Option | Type | Default | Description |
|---|---|---|---|
| min_topics | int | 20 | Minimum topics to generate |
| max_topics | int | 150 | Maximum topics to generate |
| difficulty_range | [int, int] | [1, 5] | Difficulty range to use |
| include_testing | bool | true | Include testing-related topics |
| include_deployment | bool | true | Include deployment-related topics |
