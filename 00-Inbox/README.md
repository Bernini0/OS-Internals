---
tags: [meta]
---

# Inbox — capture workflow

Drop anything you read/watch here immediately, unsorted. Zero-friction capture: don't organize while learning, organize later.

## Capture template (copy per item)

```markdown
---
source: <URL>
captured: <YYYY-MM-DD>
status: unprocessed
---

# <short title>

<raw notes, quotes, key points — messy is fine>
```

Save as `00-Inbox/<short-title>.md`.

## Processing (weekly, or end of a phase)

For each unprocessed note:
1. Does it belong to an existing [[01-Concepts]] note? Merge the useful bits in, link source.
2. New concept? Create `01-Concepts/<Concept-Name>.md` from it.
3. Delete the inbox file once folded in — don't keep duplicates.

Claude Code can do this processing pass for you (it's compilation, not learning) — ask it to "process the inbox."
