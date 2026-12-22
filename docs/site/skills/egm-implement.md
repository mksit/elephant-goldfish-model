---
title: Implement a design
description: Build a reviewed design stage by stage.
---

## What it does

The assistant splits the design's implementation plan into stages and writes them to `workflow.md` in the design's folder, `designs/<design>/` in your artifact directory. It then runs one stage at a time:

1. A new subagent writes the code for the stage.
2. The assistant checks the change against the design and runs the stage's check.
3. When both pass, it commits the stage, adds a comment to the design issue, and continues.

After the last stage, a new reviewer compares the whole change with the design. The assistant works without asking you between stages. It settles small gaps in the design itself and records each choice. It asks only when a gap changes the design's goals or a public interface, and only after it finishes the stages it can.

## When to use it

Use it when a design has an implementation plan and you approved it. To continue in another session, run it again on the same design. For a small change without a design, use [Lite](/skills/egm-lite).

## What you get

One commit per stage on a local branch, one comment per stage on the design issue, and a report of the decisions, the checks, and the review. It does not push or open a pull request.

[Review](/skills/egm-review) creates the design issue when you approve the design. If there is none, the assistant asks once whether to create it.

## Example

```text
/egm-implement docs/designs/webhooks.md
```

## Full instructions

The assistant follows the [Implement a design skill instructions](../../../skills/egm-implement/SKILL.md) in the repository.
