# create_spec_user_story_skill

This repository contains an opencode skill that turns a user story into a structured product specification. The skill drafts a spec, lists the assumptions it made, refines rejected assumptions one at a time, and only offers final file/action options after the user explicitly approves the final spec.

## When To Use It

Use this skill when you want to create a product spec from a user story or requirement.

Example prompt:

```text
Create a spec based on the following user story: As a user, I want to be able to log in with my username and password, have the option "I forgot my password", and, when I enable "remember me", I want my session to remain saved so I do not have to enter my credentials again.
```

The skill should activate because the request:

- Asks to create a spec.
- Starts from a user story.
- Describes functional product behavior.

## Expected Workflow

The skill follows this sequence:

1. Create an initial spec from the story.
2. List the assumptions it made as stable numbered items.
3. Ask which assumptions the user dislikes.
4. Refine rejected assumptions one question at a time.
5. Ask whether to generate the final spec.
6. Show the final spec.
7. Ask whether the user agrees with the final spec.
8. If the user does not agree, adjust the spec and repeat the approval question.
9. After explicit approval, ask whether to create the spec, create and apply it, or only show it.

## Initial Spec Content

The initial and final specs use `.agents/skills/create-spec-user-story/assets/spec-template.md` as the canonical structure and should include:

- Context
- Objective
- Scope
- Functional requirements
- Technical requirements
- Acceptance criteria
- Risks / tradeoffs
- Applicable skills
- Skill-based validation
- Assumptions made

## Assumption Review

After the first draft, the skill asks which assumptions should be changed.

Valid user responses include:

```text
I do not like assumptions 2 and 4.
```

```text
All of them are fine.
```

```text
I want to change assumption 3.
```

For each rejected assumption, the skill asks exactly one question and waits for the answer before continuing.

Example refinement question:

```text
Progress: 1/2 [#####-----]
Original assumption: 2. The "remember me" option keeps the session active for 30 days.

Question: How long should the session remain active?
A. 7 days
B. 15 days
C. 30 days
D. Until manual logout
E. Other
```

## Final Approval Rule

After showing the final spec, the skill must ask:

```text
Do you agree with this final spec?
```

If the answer is no, the skill must not close the flow. It asks what should change, updates the spec, shows it again, and repeats the approval question until the user confirms agreement.

## Final Options

Only after explicit approval, the skill shows:

```text
Perfect, the final spec is confirmed.

What do you want to do now?

A. Only create the spec.
B. Create the spec and apply it.
C. Only show it.
```

Option meanings:

- `A. Only create the spec`: create the final spec file under `docs/` and do not implement changes.
- `B. Create the spec and apply it`: create the final spec file under `docs/`, then continue with follow-up implementation work if the user and environment allow it.
- `C. Only show it`: do not create files or modify anything; only show the spec in the conversation.

Simple rule: approve the spec first, then choose what to do with it. The final options must never appear before explicit approval.

## Correct Closing Example

```text
Assistant: Do you agree with this final spec?
User: Yes.

Assistant:
Perfect, the final spec is confirmed.

What do you want to do now?
A. Only create the spec.
B. Create the spec and apply it.
C. Only show it.
```

## Incorrect Closing Example

```text
Here is the final spec. Do you want to create it, apply it, or only show it?
```

This is incorrect because the user has not explicitly approved the final spec yet.
