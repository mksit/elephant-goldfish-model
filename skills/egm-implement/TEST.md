# Test Plan: EGM Implement Skill

Frontmatter and link checks run in `pytest tests/unit` (see [TESTING.md](../../TESTING.md)).

## Protocol Verification Checklist

Run `egm-implement` on a small design with at least three plan entries, and verify:

-   **Start:** Asks once, in one message, when the design has no implementation plan or has an open question that changes its goals or a public interface.
-   **Design issue:** Uses the issue that the design's `Design issue:` line names. With no issue, asks once whether to create one, and continues without it if the user declines. Adds one comment per finished stage, and adds a missing one on resume. Does not edit or close the issue.
-   **Workflow file:** Writes `designs/<design>/workflow.md` in the main checkout's artifact directory, also when run from a worktree, and never commits it. Every plan entry is in exactly one stage, and the last stage is `review`.
-   **Stages:** Spawns a fresh implementer of the general agent type for each stage, runs `check` in the main session, and commits only after it passes. Does not ask between stages.
-   **Models:** Passes the model and effort of each stage's role from the user's settings.
-   **Resume:** In a new session, reuses the workflow file and skips the stages that commits name.
-   **Autonomy:** Decides a gap in the design itself and records `Design-Decision:` in the commit. Keeps running the stages that a blocked stage does not affect. Does not weaken a check.
-   **Review:** Gives a fresh reviewer that changes nothing the design and the whole diff. Never pushes or opens a pull request.
