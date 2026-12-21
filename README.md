# How to use Cursor AI: developer guidelines

These rules apply to every developer who uses Cursor on our projects. They help us use fewer tokens, avoid rework and keep code quality consistent.

> **The main rule: No MD approval = No development.**
> Cursor writes the requirements first. You review and approve them. Only then does Cursor write code.

## Quick start

For every new feature:

1. Open the project in the official Cursor IDE and set model effort to **Medium**.
2. Start a new chat and paste [Prompt 1](#prompt-1-create-the-requirements), with your feature details filled in.
3. Cursor creates `FEATURE_REQUIREMENTS.md` and stops.
4. Review the file with the [review checklist](#phase-2-review-the-requirements). Ask Cursor to correct the file until it is right.
5. Approve it by sending [Prompt 2](#prompt-2-build-the-approved-feature).
6. Cursor builds the feature, then runs the tests, lint and build.
7. Check the result yourself against every acceptance criterion before you mark the feature complete.

## 1. Set up Cursor

### Use the official IDE

- Always use the official Cursor IDE.
- Prefer Cursor's built-in features.
- Do not add extensions or integrations you don't need.

### Choose the right model effort

| Effort | Use it for |
|---|---|
| **Medium** (default) | Most work: new screens, API endpoints, forms, normal bug fixes, tests |
| **High** | Complex architecture, difficult debugging and other challenging tasks |

Go back to Medium when the difficult task is finished. Do not pick an expensive model configuration when a cheaper one can do the job.

## 2. Write clear prompts

One complete prompt costs less than many small ones, because each follow-up message adds to the conversation Cursor has to process.

Include these in every prompt:

- **Objective:** what you want and why
- **Expected behaviour:** what the user sees and what happens
- **Functional requirements:** the rules it must follow
- **Edge cases:** empty data, no internet, wrong input, no permission
- **Limits:** what must not change

**Avoid:**

```text
Fix the notifications.
```

**Better:**

```text
Tapping a push notification for a relate, comment or reply opens the Activity
tab. It should open the post the notification is about.

Requirements:
- Use topic_id from the notification data to open the post.
- For comments and replies, highlight the comment in comment_id.
- It must work when the app is open, in the background and fully closed.

Edge cases:
- topic_id is missing: open the Activity tab, as it does today.
- The post was deleted: show a clear message and do not crash.

Do not change how other notification types behave.
```

## 3. Give only the context that is needed

- Let Cursor find the relevant code in the codebase.
- If you already know the exact file, mention it once. Do not attach the same file again and again.
- Do not include unrelated modules, long logs or whole folders.
- Keep project rules short. They use tokens too.
- Start a new chat for a new feature, so old context is not carried along.

## 4. Follow the four phases

| Phase | Who | Result | Can source code change? |
|---|---|---|---|
| 1. Requirements | Cursor | `FEATURE_REQUIREMENTS.md` | **No** |
| 2. Review | Developer | Approved MD file | **No** |
| 3. Development | Cursor | Complete feature | Yes |
| 4. Verification | Cursor and developer | Tested feature and a short summary | Only to fix issues from this feature |

### Phase 1: Create the requirements

Cursor must:

1. Analyse the existing codebase.
2. Understand the architecture and coding conventions.
3. Identify the relevant modules and dependencies.
4. Create `FEATURE_REQUIREMENTS.md` with all functional and technical requirements, including user flows, API requirements, validations, edge cases and acceptance criteria.
5. **Stop and wait for approval.**

If Cursor starts writing code in this phase, stop it, undo the code changes and tell it to finish the MD file first.

### Phase 2: Review the requirements

Read the whole file. This is the cheapest time to catch a mistake.

- [ ] The feature scope and expected behaviour are correct.
- [ ] No requirement is missing or wrong.
- [ ] Frontend and backend requirements are both covered.
- [ ] Database and API changes are correct.
- [ ] Security and validation requirements are included.
- [ ] Edge cases are covered.
- [ ] Every acceptance criterion can be tested.
- [ ] Cursor has not guessed any business rule. Open questions are answered.

If something needs to change, **update the MD file first**. Do not correct it later in the code.

### Phase 3: Build the feature

After approval, Cursor must:

1. Read the approved requirements again.
2. Prepare a short implementation plan.
3. Build the complete feature end to end.
4. Reuse existing components and utilities.
5. Avoid unrelated refactoring.
6. Handle validations and errors.
7. Leave nothing half finished.

If a business requirement has to change during development, stop, update the MD file and get it approved again.

### Phase 4: Verify

- [ ] Relevant tests pass.
- [ ] Lint checks pass.
- [ ] The build succeeds.
- [ ] Every acceptance criterion has been checked.
- [ ] Issues caused by this feature are fixed.
- [ ] Cursor has given a short summary of what changed.
- [ ] You have read the changes and tried the feature yourself.

**Commands for the Ventspace project:**

| Project | Tests | Lint and checks | Build |
|---|---|---|---|
| `ventspace-app` | `npm test` | `npm run lint` and `npm run typecheck` | `npm run android:assemble-debug` |
| `ventspace-flutter` | `flutter test` | `flutter analyze` | `flutter build apk --debug` |
| `ventspace-backend` | `php artisan test` | No lint tool is set up | `npm run build` |

The backend's database tests need a MySQL test database. They fail with the default SQLite setting in `phpunit.xml`. Tests erase the database they run on, so **never point them at a real one**.

## 5. Prompts to copy

### Prompt 1: Create the requirements

Replace the text in square brackets before you send it.

```text
I want to implement a new feature.

Feature: [name]
Objective: [what it should do and why]
Expected behaviour: [what the user sees and does]
Known requirements: [list]
Known edge cases: [list]
Must not change: [list]

Do NOT start coding or modifying application source files.

First, analyse the existing codebase and understand its architecture, coding
patterns, database structure, APIs and relevant dependencies.

Create a detailed FEATURE_REQUIREMENTS.md containing:

1. Feature overview and objective
2. Functional requirements
3. Complete user flows
4. Frontend requirements
5. Backend and API requirements
6. Database changes, if needed
7. Authentication and authorization
8. Validations and error handling
9. Edge cases and failure scenarios
10. Integration requirements
11. Acceptance criteria
12. Testing requirements
13. Expected files and modules affected

Do not make assumptions about unclear business requirements. Ask questions if
necessary.

After creating the MD file, STOP and wait for developer review and approval.
```

### Prompt 2: Build the approved feature

Send this only after you have reviewed and approved the MD file.

```text
The FEATURE_REQUIREMENTS.md file has been reviewed and approved.

Now implement the complete feature according to the approved requirements.

Before coding:
- Re-read the approved requirements.
- Analyse reusable existing components.
- Prepare a concise implementation plan.

During development:
- Implement the complete feature end to end.
- Follow the existing architecture and coding standards.
- Avoid unrelated changes.
- Handle validations, errors and edge cases.
- Avoid unnecessary dependencies and duplicate code.

After development:
- Run relevant tests, lint and build checks.
- Verify all acceptance criteria.
- Fix issues caused by your changes.
- Provide a concise summary of the implementation.

Do not change approved business requirements without developer approval.
```

### Prompt 3: Correct the requirements

Use this during review. Put all your corrections in one message.

```text
Update FEATURE_REQUIREMENTS.md with these corrections. Do not write any code.

1. [correction]
2. [correction]
3. [answer to an open question]

Then stop and wait for my approval.
```

## 6. Common mistakes

| Mistake | Do this instead |
|---|---|
| Asking for code straight away | Create and approve the MD file first |
| Approving the MD file without reading it | Go through the review checklist |
| Sending many small follow-up prompts | Collect the changes and send them together |
| Attaching the same files in every message | Mention a file once, or let Cursor find it |
| Using High effort for everything | Use Medium unless the task is complex |
| Using one long chat for many features | Start a new chat for each feature |
| Trusting "done" without checking | Run the checks and test the feature yourself |

## 7. Team rules

1. No MD approval = No development.
2. No vague prompts.
3. Avoid unnecessary repeated conversations.
4. Keep model effort at Medium by default.
5. Build complete, logical features instead of many small back-and-forth changes.
6. Verify before marking a feature complete.
7. Do not waste tokens on unrelated context.
