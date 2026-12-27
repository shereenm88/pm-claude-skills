# Contributing

Thank you for adding a Skill. This repo is meant for product people, so first time contributors and non-engineers are welcome.

## What makes a good Skill

- **One job.** "Write release notes" is a Skill. "Do my whole job" is not.
- **Same output every time.** Say exactly what the output looks like.
- **Honest about gaps.** Tell Claude to mark missing information instead of inventing it.
- **A human decides.** List what Claude should flag for a person to decide.

## How to contribute

1. Fork this repo.
2. Copy `template/SKILL.md` into a new folder: `skills/your-skill-name/SKILL.md`. Use lowercase words joined by dashes for the folder name.
3. Fill in every section. Keep the `name` in the frontmatter the same as the folder name.
4. Test it. Run it at least twice on a fictional example and note any changes you made as a result.
5. Open a pull request. Say what job the Skill does and who it is for.

## Checklist for your pull request

- [ ] The folder name matches the `name` in `SKILL.md`.
- [ ] The `description` says what the Skill does and when to use it.
- [ ] There is no confidential or personal data anywhere in the files.
- [ ] Any example is fictional.
- [ ] I ran it on at least two examples.

## Reviewing

Reviews focus on clarity, safety and usefulness. We will suggest edits instead of rejecting a first attempt. If your Skill overlaps with an existing one, we may ask you to improve that one instead.

## Conduct

Be kind and specific. Assume good intent. Critique the Skill, not the person.
