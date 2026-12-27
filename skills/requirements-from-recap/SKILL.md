---
name: requirements-from-recap
description: Turns a meeting recap or transcript into a requirements document using one fixed template. Use when the user shares notes from a stakeholder meeting and wants requirements, acceptance criteria and open questions.
---

# Requirements from a recap

## When to use this Skill

Use it when the user shares a meeting recap, transcript or notes and wants a requirements document that looks the same every time.

## What you need from the user

- The recap or transcript.
- The product or project name.
- Who attended, if known.

If the recap has no clear problem statement, ask the user one question to confirm it before writing.

## Steps

1. Read the whole recap. Start with the problem, not the solution.
2. Write the document in the template below, in this order.
3. Give every requirement a number (R1, R2, ...) and a priority: Must, Should or Could. If the recap does not state a priority, mark it as proposed (for example, "Must (proposed)") so a human can confirm it.
4. Write an acceptance check for every requirement. The check says how someone will confirm it works. These checks are what the testers and the business will use later.
5. List open questions with a suggested owner from the attendee list, or write "Not stated" if no owner fits or attendees were not provided.

## Output format

1. **Problem.** One or two sentences, in the users' words.
2. **Users and the decision they make.** Who uses it and what decision it supports.
3. **Requirements.** A table: number, requirement, priority, acceptance check.
4. **Success measure.** How we will know it worked.
5. **Constraints.** Data, access, governance, time.
6. **Out of scope.** What we are not doing now.
7. **Open questions.** Question and suggested owner.
8. **Flagged for a human to decide.** Proposed priorities to confirm, any contradictions in the recap, and any dates or promises mentioned (listed without committing).

## Rules

- If the recap does not state something, write "Not stated". Do not guess.
- Do not invent numbers, dates or names.
- Keep requirements about the need, not the technology.
- Quote the recap when a requirement depends on a specific sentence.

## Flag for a human to decide

- The priority of every requirement.
- Anything the recap contradicts itself on.
- Any date or promise. List them, but do not commit to them.
