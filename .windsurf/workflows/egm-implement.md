---
description: Route to canonical skills/egm-implement/SKILL.md without copied skill text.
---

1. Read `skills/egm-implement/SKILL.md` from the EGM package root.
2. Execute the skill. The parent session implements each stage itself.
3. For the review stage, require fresh-context, read-only subagents that receive zero parent history. If the host agent cannot provide them, stop and report that a same-context review is not a Goldfish review.
4. Launch each reviewer with the host's read-only subagent profile. Never use a write-capable profile and never resume a reviewer. Reviewers return findings as text; only the parent writes files.
