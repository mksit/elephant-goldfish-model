---
design: docs/designs/webhooks.md
stages:
  store:
    title: Store each delivery attempt
    role: implementation
    entries: [1, 2]
    check: pytest tests/test_delivery_store.py
  retry:
    title: Retry failed deliveries
    role: hard implementation
    entries: [3, 4]
    check: pytest tests/test_retry.py
  docs:
    title: Document the retry settings
    role: implementation
    entries: [5]
    check: mkdocs build --strict
  review:
    title: Review the whole diff against the design
    role: code and plan review
    check: every command in the design's verification plan
---

```mermaid
flowchart TD
  store --> retry
  store --> docs
  retry --> review
  docs --> review
```
