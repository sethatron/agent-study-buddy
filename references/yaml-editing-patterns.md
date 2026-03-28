# YAML Editing Patterns

Knowledge base path: `{data_root}/{slug}/knowledge-base.yaml`. Progress file path: `{data_root}/{slug}/progress.yaml`.

Indentation structure: 0 (category) -> 2 (subcategory) -> 4 (array `- name:`) -> 6 (topic fields).

All edits use the Edit tool with targeted string replacement. Every pattern below shows the exact `old_string` and `new_string` values.

---

## Pattern 1: Add a New Topic to an Existing Subcategory

Find the last topic in the target subcategory (its `source_context` line) and append. Include the next section header in both old and new strings to anchor the edit precisely.

```
old_string:
      source_context: "last-topic-source-context"

next_category_or_subcategory_header:

new_string:
      source_context: "last-topic-source-context"

    - name: "New Topic Name"
      description: "One-line description"
      difficulty: 3
      priority: medium
      prerequisites: []
      related: []
      tags: []
      source_context: null

next_category_or_subcategory_header:
```

---

## Pattern 2: Add or Update `resources` on a Topic

### Pattern 2a: Add `resources` to a topic

Include `source_context` and the next topic's `- name:` line as anchor. Insert `resources` between them.

```
old_string:
      source_context: "docs/topic-name.md"

    - name: "Next Topic Name"

new_string:
      source_context: "docs/topic-name.md"
      resources:
        sandbox: "sandbox/topic-slug/"

    - name: "Next Topic Name"
```

### Pattern 2b: Add entry to existing `resources` block

Include existing `resources` entries in old_string, append new entry.

```
old_string:
      resources:
        sandbox: "sandbox/topic-slug/"

new_string:
      resources:
        sandbox: "sandbox/topic-slug/"
        project: "projects/topic-slug/"
```

---

## Pattern 3: Progress File Operations

Status and evidence are stored in `progress.yaml`, not in the knowledge base.

### Pattern 3a: Create progress.yaml (first-ever status change)

Write the entire file:

```yaml
version: "1.0.0"
topics:
  "Topic Name":
    status: exposed
    level_up_evidence:
      - from_level: not_started
        to_level: exposed
        timestamp: "{timestamp}"
        method: learn
        summary: "..."
```

### Pattern 3b: Add new topic to existing progress.yaml

```
old_string: (last line of the last topic entry — typically the last evidence summary line)
        summary: "Previous topic's last summary"

new_string:
        summary: "Previous topic's last summary"
  "Topic Name":
    status: exposed
    level_up_evidence:
      - from_level: not_started
        to_level: exposed
        timestamp: "{timestamp}"
        method: learn
        summary: "..."
```

### Pattern 3c: Update status on existing topic

Include the topic name key line along with the status line to guarantee uniqueness, since multiple topics may share the same status value.

```
old_string:
  "Topic Name":
    status: {old_status}

new_string:
  "Topic Name":
    status: {new_status}
```

### Pattern 3d: Append evidence to existing topic

```
old_string: (last evidence entry's summary line within this topic)
        summary: "Previous summary text"

new_string:
        summary: "Previous summary text"
      - from_level: {old_status}
        to_level: {new_status}
        timestamp: "{timestamp}"
        method: {method}
        summary: "New evidence summary"
```

### Progress File Indentation

- 0 spaces: `version`, `topics`
- 2 spaces: topic name key (quoted string + colon)
- 4 spaces: topic fields (`status`, `level_up_evidence`)
- 6 spaces: `- from_level:` (array entries)
- 8 spaces: evidence detail fields (`to_level`, `timestamp`, `method`, `summary`)

---

## Safety Rules

1. **ALWAYS** read the topic's current state before editing. Grep for its name, then Read the surrounding lines to get the full block.
2. **ALWAYS** include the topic's unique `name` line in the Edit context to guarantee uniqueness.
3. **After editing**, Read the modified lines back to verify YAML validity (correct indentation, no broken structure).
4. When a topic has `source_context: null`, match the literal string `null`, not an empty string or quotes.
5. Get the timestamp via `date -u +"%Y-%m-%dT%H:%M:%SZ"` before writing any evidence entry. Never fabricate or hardcode timestamps.
6. Preserve exact indentation: KB patterns use 4 spaces for `- name:`, 6 spaces for fields, 6 spaces for `resources:`, 8 spaces for resource entries. Progress patterns use 2 spaces for the topic key, 4 spaces for fields, 6 spaces for `- from_level:`, 8 spaces for evidence detail fields.
