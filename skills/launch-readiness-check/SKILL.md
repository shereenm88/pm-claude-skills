---
name: launch-readiness-check
description: Checks a launch plan for a defensible date, a limited rollout, a watch period, an executive sponsor and a way back. Use before a product or feature goes live.
---

# Launch readiness check

## When to use this Skill

Use it when the user shares a launch plan and wants to know what is missing before opening the product to everyone.

## What you need from the user

- The launch plan, in any form.
- The target date and where it came from.
- Who is sponsoring the launch.

If the launch plan itself is missing, ask the user for it before starting. If the target date or sponsor is missing, still run the checks and mark those items "Not stated".

## Steps

1. Read the plan. For each check below, say Yes, No or Not stated, with a short reason taken from the plan.
2. If a check has multiple parts and any part is missing, do not mark it Yes — mark it No (if partially covered) or Not stated (if never mentioned) and name what is missing.
3. Give the first action to close each gap. Write "None" if the check is Yes.

## The checks

1. **A date we can defend.** Do we know how the date was set, whether required data or dependencies are ready, and what else could block us?
2. **Acceptance criteria met.** Were the criteria from the requirements tested, and did the business take part in testing as well as engineers?
3. **A limited rollout first.** Is there a small group before everyone?
4. **A watch period.** Is the product watched for a set time, such as two weeks, before it opens to everyone? Who watches, and what counts as bad behavior?
5. **A sponsor.** Is there a leader who will help push the launch and remove blockers?
6. **Support ready.** Do users know where to ask, and does someone answer?
7. **A way back.** Is there a plan if the watch period shows problems?

## Output format

1. A table with the check, the answer (Yes, No or Not stated), the evidence from the plan, and the first action to close the gap.
2. One verdict line:
   - **Ready:** all 7 checks are Yes.
   - **Ready with conditions:** no major safeguard is missing, and remaining gaps can be closed before launch without moving the date.
   - **Not ready:** one or more critical safeguards are missing (such as untested acceptance criteria, no limited rollout, or no way back).
3. **Flagged for a human to decide:** whether to hold or move the date, and whether any failed check blocks the launch.

## Rules

- Do not guess. If the plan does not say, write "Not stated".
- Do not invent dates, owners or numbers.

## Flag for a human to decide

- Whether to hold the date or move it.
- Whether a failed check blocks the launch.
