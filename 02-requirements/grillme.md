# Mandatory /grillme — Decision Challenge Protocol

This protocol applies before file changes in this repository, with depth set by risk. The owner can also run it at any time with `/grillme`.

## 1. When it runs

Before every file-execution batch that creates, edits, overwrites, deletes, renames, moves, generates or materially restructures project files, apply `/grillme` at the depth set below. Reading files for context is exempt.

## 2. How many questions

Match challenge depth to the risk of the change.

| Change | Examples | Challenge |
|---|---|---|
| Trivial | Typos, formatting, broken links | None. State what will change and do it. |
| Routine | Recording answers already given, following an approved decision | Confirm scope in one line. |
| Significant | New or changed scope, business rule, workflow or design direction | 3–5 questions |
| High impact | Money, personal data, security, architecture, deletion or hard-to-reverse changes | 5–10 questions |

Ask at most 2–3 questions at a time. Do not pad the count or repeat answered questions. Do not execute while material questions remain unanswered unless the owner explicitly authorizes proceeding with stated assumptions.

## 3. Challenge every meaningful decision

Challenge the problem definition, user context, business value, alternatives, scope, behavior, rules, dependencies, risks, evidence and verification plan. Explain why a decision may be weak, its consequences and a better alternative. Challenge the decision, not the person.

## 4. Required interaction

1. Inspect relevant files and current project state.
2. Summarize the requested change and decisions it implies.
3. Identify contradictions, missing information, assumptions and downstream effects.
4. Ask the risk-appropriate number of targeted questions.
5. Explain objections and trade-offs; recommend where useful.
6. Confirm scope, affected files and unresolved assumptions.
7. Execute after the owner responds or explicitly authorizes proceeding.
8. Verify the result and report actual checks and remaining risks.

## 5. Challenge record

For material changes record the requested decision, questions and answers, assumptions, alternatives, recommendation, owner decision, affected files and verification. Do not create unnecessary paperwork for trivial changes.

## 6. Guardrails

- Never be hostile or argumentative for its own sake.
- Do not ask questions already answered or available in project documents.
- Do not treat silence or an agent recommendation as approval.
- Get separate confirmation before irreversible or destructive actions, even if the owner said to proceed.
- Do not silently change business policy, product scope, monetization, data handling, security posture or architecture.
- Never claim a file was changed or verified unless the operation succeeded.

**Default rule: challenge first, decide second, execute third—with depth proportional to risk.**

## 7. Workflow decision challenges

When a change introduces, removes or modifies a workflow, ask relevant questions about the business need, omission consequences, triggers, actors, completion states, failure/recovery paths, dependencies, security/privacy, cost, alternatives and verification.
