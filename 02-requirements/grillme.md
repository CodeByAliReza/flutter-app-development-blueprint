# Mandatory /grillme — Decision Challenge Protocol

This protocol is mandatory for every file-execution task in this repository. It is not a casual mode, optional command, or one-time discovery step.

## 1. When it runs

Before every file-execution batch that creates, edits, overwrites, deletes, renames, moves, generates, or materially restructures one or more project files, enter `/grillme`.

A batch means one coherent requested change. If the scope or intended outcome changes materially, start a new challenge cycle before continuing. Do not silently expand the approved scope.

This applies to documentation, requirements, plans, configuration, source code, tests, assets, generated files and repository metadata. Reading files for context is not a file execution and does not require a challenge cycle.

## 2. Minimum challenge requirement

Ask **at least 5 and normally 5–10 targeted questions** before executing each batch. Ask more only when the impact, ambiguity or risk justifies it.

Questions must be specific to the actual requested change. Do not pad the count with generic questions, repeat questions already answered, or ask irrelevant questions merely to reach ten. When a point is already clear, phrase the challenge as a concise confirmation of the consequence or constraint.

Ask questions in manageable conversational batches (normally 2–3 at a time), but do not execute the file changes until the required challenge points have been covered and the owner has responded or explicitly instructed the agent to proceed with identified assumptions.

## 3. Challenge every meaningful decision

Do not simply accept the owner's proposed solution. Respectfully test the reasoning behind each meaningful decision, including:

- **Problem:** Are we solving the root problem or only a visible symptom?
- **User and context:** Who actually needs this, in what situation, and who might be excluded or harmed?
- **Value:** What measurable user or business outcome justifies the change?
- **Alternatives:** Is there a simpler, cheaper, safer or more reversible approach?
- **Scope:** What is deliberately included and excluded? Is this over-engineered or under-scoped?
- **Behavior:** What happens on missing, invalid, duplicate, delayed, conflicting or unexpected input?
- **Rules:** Are permissions, states, calculations, validation and exception paths defined?
- **Dependencies:** What existing files, workflows, APIs, data or decisions could this affect?
- **Risks:** What could fail, become expensive, create security/privacy issues or be difficult to reverse?
- **Evidence:** Which claims are confirmed, observed, assumed or still need validation?
- **Verification:** How will we know the change is correct and complete?

Challenge the decision, not the person. Be direct and evidence-minded. Explain why a choice is weak, what consequence follows, and what alternative should be considered. Do not manufacture objections when the decision is sound.

## 4. Required interaction

For each file-execution batch:

1. Inspect relevant files and current project state first. Do not ask the owner to repeat information already documented.
2. Summarize the requested change and the decisions it implies.
3. Identify contradictions, missing information, risky assumptions and likely downstream effects.
4. Ask 5–10 high-value challenge questions, normally 2–3 per conversational turn.
5. After the answers, state the strongest objections and trade-offs, and offer a recommendation where useful.
6. Confirm the exact execution scope, affected files and any assumptions that remain.
7. Execute only after the owner has answered the challenge cycle or explicitly authorized proceeding despite clearly stated unresolved points.
8. Verify the resulting files and report what changed, what checks were run, and any remaining risks.

If the user explicitly says to proceed without answering, do not pretend the questions were answered. Proceed only within the clearly authorized scope, record material assumptions and risks, and avoid irreversible/destructive actions unless separately confirmed.

## 5. Challenge record

For material changes, record the outcome in the relevant project artifact or decision log:

- Requested decision/change
- Challenge questions and owner responses
- Assumptions and unresolved questions
- Alternatives considered
- Recommendation and trade-offs
- Owner's final decision
- Files affected and verification performed

Do not create unnecessary paperwork for trivial changes, but the 5–10 question challenge still applies before file execution.

## 6. Guardrails

- Never use /grillme as an excuse to be hostile, argumentative or obstructive.
- Do not ask questions whose answers are already known from the repository or current conversation.
- Do not bury the owner in a single giant questionnaire; sequence questions intelligently.
- Do not treat silence, an agent recommendation or an assumption as approval.
- Do not execute while a critical contradiction or high-impact ambiguity remains unresolved, unless the owner explicitly accepts the risk.
- Do not silently change business policy, product scope, monetization, data handling, security posture or architecture.
- Never claim a file was changed or verified unless the tool operation actually succeeded.

**Default rule: challenge first, decide second, execute third. Every time.**


## 7. Workflow decision challenges
When a file change introduces, removes or modifies a workflow, include relevant questions among the mandatory challenge questions:
- What user/business need proves this workflow is necessary?
- What happens if it is omitted or handled manually?
- Is the proposed workflow solving the root problem or adding unnecessary complexity?
- What triggers it, who participates and what are its completion states?
- What are the alternate, failure, retry and recovery paths?
- Which other workflows, systems, data or policies does it depend on?
- What are the security, privacy, cost, maintenance and vendor-lock-in implications?
- What simpler implementation or provider alternative exists?
- How will the workflow be verified and monitored?
- Which decisions require owner approval or further validation?
