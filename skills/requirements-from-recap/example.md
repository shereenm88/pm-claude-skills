# Example: `requirements-from-recap`

> All names, companies, and details below are fictional.

## Input

**Product:** Northstar Field Services — Shift Swap Request  
**Attendees:** Priya Nair (Ops Manager), Mateo Silva (Regional Supervisor), Hannah Brooks (Support Lead)

**Meeting recap:**
> Technicians currently trade shifts by texting each other and emailing their supervisor. Priya said "we lose track of who is actually on the schedule at least twice a week, and dispatch sends the wrong person to a job site." Technicians need a way to request a shift swap with a teammate and see whether it is approved.
>
> Priya said every swap must be approved by a supervisor before the schedule updates. Later in the call, Mateo said if both technicians hold the same certification, swaps should auto-approve so supervisors are not buried in requests. We did not settle this.
>
> Hannah asked for an audit trail showing who requested the swap, who accepted it, and who approved it, because support gets calls when someone misses a shift. Priya added that technicians should only be able to swap shifts that are at least 24 hours away.
>
> Overtime pay calculations will stay in the payroll system and are out of scope for now. Only active field technicians and regional supervisors should have access. Priya mentioned she would love to have this live before the summer schedule starts on June 1. Nobody mentioned how we will measure success after launch.

---

## Output

### 1. Problem

Technicians currently trade shifts over text and email, which causes supervisors to lose track of the schedule. As Priya put it, "we lose track of who is actually on the schedule at least twice a week, and dispatch sends the wrong person to a job site."

### 2. Users and the decision they make

- **Active field technicians:** Decide which teammate to swap a shift with and confirm whether the swap is approved before showing up.
- **Regional supervisors:** Decide whether to approve or decline a requested shift swap.
- **Support (secondary consumer of records):** Uses the swap audit trail to answer questions when a shift is missed.

### 3. Requirements

| Number | Requirement | Priority | Acceptance check |
|---|---|---|---|
| R1 | A field technician can request a shift swap with another teammate and view whether the swap is pending or approved. | Must (proposed) | A technician submits a swap request to a teammate, sees its status before approval, and sees the updated status once approved. |
| R2 | A swap request is blocked if the shift starts in fewer than 24 hours ("technicians should only be able to swap shifts that are at least 24 hours away"). | Must (proposed) | Attempting to request a swap for a shift starting in 23 hours is rejected with a clear message; a shift starting in 25 hours is allowed. |
| R3 | The schedule updates only after the swap is approved. *(Note: whether all swaps need supervisor approval or same-certification swaps auto-approve is unresolved.)* | Must (proposed) | A requested swap does not change the active schedule until approval occurs under the agreed rule. |
| R4 | Every swap records an audit trail showing who requested the swap, who accepted it, and who approved it ("an audit trail showing who requested the swap, who accepted it, and who approved it"). | Should (proposed) | After a swap is completed, a supervisor or support lead can view the requester, accepting technician, and approver for that shift. |
| R5 | Access to shift swaps is restricted to active field technicians and regional supervisors ("Only active field technicians and regional supervisors should have access"). | Must (proposed) | An active technician and a regional supervisor can access swap features; an inactive user or a user with another role cannot. |

### 4. Success measure

Not stated.

### 5. Constraints

- **Access:** Restricted to active field technicians and regional supervisors.
- **Timing rule:** Swaps must be requested at least 24 hours before the shift starts.
- **Data / Governance:** Audit trail required for requester, accepter, and approver.
- **Time:** Target of June 1 mentioned as a preference, not confirmed as a hard deadline.

### 6. Out of scope

- Overtime pay calculations (remain in the payroll system).

### 7. Open questions

- Should every shift swap require supervisor approval, or should swaps between technicians with the same certification auto-approve? — **Suggested owner:** Priya Nair and Mateo Silva
- How will we measure whether this reduced schedule mix-ups after launch? — **Suggested owner:** Priya Nair
- Does Support need read-only access to the audit trail, given the access constraint only named active field technicians and regional supervisors? — **Suggested owner:** Hannah Brooks and Priya Nair
- Is June 1 a hard deadline or a preference? — **Suggested owner:** Priya Nair

### 8. Flagged for a human to decide

- **Priorities:** All priorities (R1–R5) are proposed and need human confirmation.
- **Contradiction in the recap:** Priya stated every swap must be approved by a supervisor before the schedule updates, while Mateo proposed auto-approving swaps when both technicians hold the same certification. Decide which rule applies before building R3.
- **Access conflict:** The recap says only active field technicians and regional supervisors should have access, but also notes Support needs the audit trail when handling missed-shift calls. Confirm whether Support gets read-only access.
- **Dates mentioned (not committed):** June 1 ("before the summer schedule starts on June 1") was mentioned as a wish; confirm whether it is a real target date.
