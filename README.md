# PM Claude Skills

An open source collection of Agent Skills for product managers, product owners and the people who work with them. Built by a product owner, for people who are not engineers.

A Skill is a folder with a `SKILL.md` file that teaches Claude how to do one job the same way every time. Product work is full of those jobs: turning a meeting recap into requirements, asking stakeholders for approval, checking whether a launch is ready.

## Skills in this repo

| Skill | What it does | Example |
|---|---|---|
| [`requirements-from-recap`](skills/requirements-from-recap/SKILL.md) | Turns a meeting recap into a requirements document in one fixed template, and marks anything not said as "Not stated" instead of guessing. | [Example](skills/requirements-from-recap/example.md) |
| [`stakeholder-approval-request`](skills/stakeholder-approval-request/SKILL.md) | Drafts the approval request for a requirements document, plus a reminder to send if nobody replies in a week. | [Example](skills/stakeholder-approval-request/example.md) |
| [`launch-readiness-check`](skills/launch-readiness-check/SKILL.md) | Checks a launch plan for a date you can defend, a limited rollout, a watch period, a sponsor and a way back. | [Example](skills/launch-readiness-check/example.md) |

## How to use a Skill

1. Download the skill folder you want.
2. Add it to Claude. Upload it in Claude's Skills settings, or put the folder in your project's `.claude/skills/` directory if you use Claude Code.
3. Ask Claude to do the job in plain words, for example "write requirements from this recap."

Skills are plain text. Open `SKILL.md`, read it, and change it to fit your team before you use it.

## Contribute your own Skill

You do not need to code. If you have a task you do the same way every time, you can turn it into a Skill. Start with [CONTRIBUTING.md](CONTRIBUTING.md) and copy the [skill template](template/SKILL.md).

Good first contributions: a retro summary, a user interview synthesis, a release notes writer, a roadmap update, a metrics review. Open or claim a [`good first skill` issue](https://github.com/shereenm88/pm-claude-skills/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+skill%22).

Running a team session or meetup? See [Run a workshop with this repo](WORKSHOP.md) for a 60-minute plan.

## Rules of the road

- Never put confidential company data, customer data or secrets in a Skill or an example.
- Examples must be fictional.
- A Skill should say what it will not do, and what it will flag for a human to decide.
- Participation is governed by our [Code of Conduct](CODE_OF_CONDUCT.md).

## License

MIT. See [LICENSE](LICENSE).
