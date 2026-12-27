# Run a workshop with this repo

Use this 60-minute workshop plan to help product managers, product owners, and non-engineers turn a recurring job into a Claude Skill and open their first pull request.

No coding or local Git setup is required — attendees can do every step in the GitHub web interface and Claude.

## Before the session (5 minutes for the facilitator)

- Make sure every attendee has a free GitHub account and access to Claude.
- Open the [good first skill issues](https://github.com/shereenm88/pm-claude-skills/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+skill%22) so attendees have ready-made ideas to claim.
- Keep [`template/SKILL.md`](template/SKILL.md) and one worked example like [`skills/requirements-from-recap/example.md`](skills/requirements-from-recap/example.md) open to share on screen.

## 60-minute agenda

### 0–10 min — What a Skill is (and live demo)
- Explain the core idea: a Skill is a plain-text `SKILL.md` file that teaches Claude how to do one recurring job the same way every time.
- Walk through one existing Skill ([`requirements-from-recap`](skills/requirements-from-recap/SKILL.md)) alongside its [`example.md`](skills/requirements-from-recap/example.md).
- Point out the three rules that make a Skill safe for real work:
  1. One job, one fixed output format.
  2. Mark missing facts `"Not stated"` instead of guessing.
  3. Always list what Claude should flag for a human to decide.

### 10–15 min — Pick a job and claim it
- Attendees either comment on an open `good first skill` issue to claim it, or pick one repetitive task from their own week (for example: retro summary, release notes, metrics review, or interview synthesis).
- Keep the scope tight: if it takes more than one sentence to describe the job, narrow it down.

### 15–35 min — Draft `SKILL.md`
- Copy [`template/SKILL.md`](template/SKILL.md).
- Fill in every section in plain language:
  - `name` and `description`
  - **When to use this Skill** and **What you need from the user**
  - **Steps** and **Output format** (be specific about headings, tables, or word limits)
  - **Rules** and **Flag for a human to decide**

### 35–50 min — Test twice on fictional inputs and fix what breaks
- Ask each attendee to invent two short, **fictional** inputs (never real company or customer data) — one clean, one messy or missing information.
- Run the Skill in Claude on both inputs.
- Look for failure modes: Did Claude guess missing details? Ignore the format? Sound too vague? Skip human decisions?
- Edit `SKILL.md` until both outputs look right, then save one fictional input + output as `example.md`.

### 50–60 min — Open a pull request (right in the browser)
1. Fork this repo on GitHub.
2. Click **Add file → Create new file** and type `skills/your-skill-name/SKILL.md`.
3. Paste the tested Skill and commit it to a new branch.
4. Optionally add `skills/your-skill-name/example.md` to the same branch.
5. Open a pull request, fill in the checklist, and link the issue if you claimed one (for example, `Closes #1`).

## Facilitator tips

- **Pair people up** if someone is new to GitHub — one person drives the writing, the other tests the Skill in Claude.
- **Remind everyone about privacy** before the testing block: fictional names, fictional numbers, fictional companies only.
- **Merge momentum matters:** aim to review and leave encouraging, specific feedback on workshop PRs within 48 hours.
