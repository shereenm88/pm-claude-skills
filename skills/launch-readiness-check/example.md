# Example: `launch-readiness-check`

> All names, companies, and details below are fictional.

## Input

**Launch plan:** Shift Swap Request  
**Target date:** June 1 (set to match the start of the summer schedule)  
**Sponsor:** Priya Nair (Ops Manager)

**Plan notes:**
> Engineering finished building R1–R5 and unit tests are passing. QA tested the 24-hour cutoff and audit trail, though regional supervisors have not yet run through the approval flow themselves.
>
> We plan to enable Shift Swap Request for the North Region (18 technicians and 2 supervisors) on June 1, then open it to all five regions on June 15. During those two weeks we will monitor how it goes.
>
> Support has a short FAQ in the internal help center and Hannah's team knows how to log tickets. If something breaks, engineers can turn off the feature flag in under 10 minutes and technicians will go back to the email process.

---

## Output

| Check | Answer | Evidence from the plan | First action to close the gap |
|---|---|---|---|
| 1. A date we can defend | No | June 1 is tied to the summer schedule, but the plan does not say whether schedule/certification data dependencies are ready or list any remaining blockers. | Confirm schedule data readiness and list all open blockers with owners before locking June 1. |
| 2. Acceptance criteria met | No | Engineering unit tests and QA checks ran for the 24-hour cutoff and audit trail, but regional supervisors (the business) have not tested the approval flow yet. | Schedule a hands-on acceptance test with at least two regional supervisors and record sign-off against R1–R5. |
| 3. A limited rollout first | Yes | Rolling out first to the North Region (18 technicians and 2 supervisors) before opening to all five regions. | None |
| 4. A watch period | No | A two-week window (June 1–15) is planned, but the plan does not name who is watching or define what counts as bad behavior. | Name the watch-period owner and write down specific red flags (for example, missed shifts or failed schedule updates) that pause the broader rollout. |
| 5. A sponsor | Yes | Priya Nair (Ops Manager) is named as launch sponsor. | None |
| 6. Support ready | Yes | Support has an FAQ in the internal help center and Hannah's team knows how to log tickets. | None |
| 7. A way back | Yes | Engineers can turn off the feature flag in under 10 minutes and technicians can fall back to the email process. | None |

**Verdict:** Not ready (business acceptance testing is not complete, dependencies/blockers for June 1 are unconfirmed, and the watch period lacks an owner and failure criteria).

### Flagged for a human to decide

- **Hold or move the date:** Decide whether business acceptance testing and watch-period criteria can be finished before June 1, or whether to move the date.
- **Launch blockers:** Decide whether launching without regional supervisor sign-off or defined watch-period failure criteria blocks the June 1 rollout.
