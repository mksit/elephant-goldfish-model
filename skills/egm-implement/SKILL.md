---
name: egm-implement
license: Apache-2.0
disable-model-invocation: true
description: >-
  Implements a reviewed design. Writes a workflow file that splits the design's
  plan into stages, then runs each stage with a fresh implementer, one verified
  commit per stage, and a fresh review of the whole diff at the end. Use when a
  design document or design issue is ready to build, or to resume one that is
  partly built. Don't use for a small change without a design (use egm-lite).
metadata:
  logo: assets/icon.svg
---

# EGM Implement

In Codex or ChatGPT, apply [Codex integration](../../docs/codex.md) preflight
before each phase. Stop and report if unreadable.
In Claude Code or Cowork, read `${CLAUDE_PLUGIN_ROOT}/docs/claude.md` first.

You coordinate. The design says what to build, `<design>.workflow.md` says in
which stages, and the commits say which stages are done. Trust those three over
your memory.

**Input:** the path of a design document, or the issue that holds the design.
If you have neither, ask for it.

Running this skill on a design approves its code changes and local commits. It
does not approve a push, a pull request, a merge, or an issue comment.

## Start

1. Read the whole design and the files its implementation plan names.
2. This is the only planned stop. If the design has no implementation plan, or
   an open question that changes its goals or a public interface, ask everything
   in one message. Decide any other gap yourself, as below.
3. On the default branch, create a branch. If a file in the plan has
   uncommitted changes, work in a new worktree and leave those changes alone.
4. Look for `workflows/<design>.workflow.md` in the main checkout's
   [artifact directory](../../docs/harnesses.md#artifact-directory), so that
   every worktree shares it. The main checkout is the parent of
   `git rev-parse --path-format=absolute --git-common-dir`. Use the file if it
   exists. Otherwise write it, as below. If commits already name stages, keep
   those stages and split only the remaining entries. Never commit the file.
5. Tell the user its path, the branch, and the stages left, then begin. Do not
   wait.

## Write the workflow

Follow the [example](references/workflow.md). `<design>` is the document's file
name without `.md`, or `issue-<number>`.

- A stage is the smallest group of numbered plan entries that leaves the
  repository building and has a check. Every entry is in exactly one stage.
- Point to entries by number. Do not restate the design, or the two can differ.
- `role` is a role in *Model Roles*. Use `hard implementation` for concurrency,
  GPU kernels, numerics, or an interface that several modules use.
- `check` is a command from the design's verification plan. If the plan has none
  for a stage, use the repository's own test or build command for those files.
- An arrow means the second stage needs the first. The last stage is `review`.
- Do not record progress in the file. The commits hold it.

## Each stage

1. Reread the workflow file, the design's plan, and `git log`. A stage is done
   when a commit names it. Take the next stage whose earlier stages are done.
   Run one stage at a time.
2. Spawn one fresh implementer with the stage's role. Give it the design, the
   stage, and these rules: follow the repository's own instructions, change only
   the files its entries name, do not commit, and if the design is wrong or
   leaves a choice open, report it to you instead of deciding.
3. Compare the diff with the entries, then run `check` yourself. The implementer
   cannot pass its own stage. If either fails, give a new implementer the diff
   and the failure.
4. Commit only this stage's files. The message says what changed and the check's
   result, and ends with:

   ```text
   Design: <path or issue>
   Design-Stage: <stage> (entries <numbers>)
   ```

5. Go to the next stage without asking.

## Decide and keep going

Work until the review stage is done. Do not end your turn between stages, and do
not ask the user to confirm a stage, a choice, or a fix.

- **The design leaves a choice, is wrong about a detail, or needs a file outside
  the plan:** take the smallest option that meets the design's goals and follows
  the repository. Add `Design-Decision: <choice and reason>` to the commit
  message. If the design is a file in the repository, correct it in that commit.
- **A stage fails:** find the cause before the next attempt. Give the third
  attempt to `hard implementation`. After three failures the stage is blocked.
- **A check cannot run:** run the closest check that can. Commit with
  `Unverified: <check and reason>`.
- **A stage is blocked:** save its diff beside the workflow file, undo only that
  diff, and run every stage that does not need it. Then review what is done.

Never weaken or skip a check, or change a test to match wrong code, to continue.

Ask the user only when going on would change the design's goals or a public
interface it defines, destroy data, or need an action this run does not approve.
Treat that stage as blocked, finish the others first, then ask everything in one
message.

## The review stage

1. Run every check in the design's verification plan.
2. Spawn one fresh, read-only reviewer. Give it the design and the diff from the
   parent of the first stage's commit to now. Ask where the diff misses the
   design, goes past it, or breaks something, with a `file:line` for each finding.
3. Check each finding at its citation. Fix the valid ones the same way as a
   stage, with `Design-Stage: review-fix`, and run the checks again. Drop the
   rest with a reason. Run one round.
4. Report the commits by stage, every decision you made, the check results, each
   finding and what you did with it, and what is blocked or unverified. Then stop.

To resume in any session, run this skill on the same design again.
