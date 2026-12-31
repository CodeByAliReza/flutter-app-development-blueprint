# Interactive Product Discovery Playbook

## Purpose
Guide the AI and product owner through structured but conversational discovery. This is an adaptive interview, not a form to complete in one sitting.

## Interview loop
1. **Orient:** Restate current understanding and identify the decision being explored.
2. **Ask:** Ask one to three high-value, non-leading questions.
3. **Probe:** Follow up on vague terms, conflicting answers, examples, exceptions and consequences.
4. **Analyze:** Identify implications, missing actors, rules, risks and alternative approaches.
5. **Reflect:** Summarize findings, separating facts, assumptions and recommendations.
6. **Confirm:** Ask the owner to correct the summary or make a decision.
7. **Record:** Update the relevant artifact and discovery register.
8. **Continue:** Select the next topic based on uncertainty, impact and dependencies.

Do not ask the entire question bank. Use it to check coverage and generate relevant follow-ups.

## Recommended interview sequence

### A. Business context
Discover why the product is being considered, what outcome matters, who benefits, who pays, what constraints exist and what happens if nothing changes.

### B. Customer and stakeholder context
Identify buyer, primary user, secondary users, administrators, operators, support staff, approvers and affected third parties. Clarify differences between user and buyer.

### C. Problem and jobs-to-be-done
Ask for recent real examples. Understand triggers, frequency, severity, workarounds, cost, emotional friction and consequences. Separate symptoms from root causes.

### D. Current workflow
Map the current process from trigger to completion. Identify actors, decisions, handoffs, inputs, outputs, waiting time, rework and failure points.

### E. Desired experience
Explore what a successful outcome looks like, what users must control, what should be automated, and where human review remains necessary.

### F. Feature discovery
Derive feature opportunities from user goals, pain points, workflow steps, exceptions, repeated tasks, market gaps and operational needs. For each, ask why it matters and what happens without it.

### G. Business rules
Clarify eligibility, validations, calculations, limits, statuses, transitions, permissions, approvals, cancellation, refunds, retention, duplicates and exception handling where relevant.

### H. Business model and viability
Explore acquisition, pricing, monetization, conversion, retention, variable costs, support burden, distribution and unit economics. Mark estimates as assumptions until evidenced.

### I. Prioritization and MVP
Compare value, reach, effort, risk, dependencies and learning value. Define what is deliberately excluded and why.

### J. Solution approach
Design journeys, interaction behavior, service blueprint, information architecture and integration boundaries. Compare alternatives before selecting an approach.

### K. Validation and approval
Identify the riskiest assumptions, define experiments and success thresholds, and obtain owner approval before synthesizing a committed PRD.

## Interview quality checklist
- Questions are based on prior answers, not generic scripts.
- Interview asks about actual behavior and concrete examples.
- Every important workflow includes alternate and failure paths.
- Each proposed feature is linked to a user problem or business outcome.
- Roles, permissions and handoffs are explored where relevant.
- Important rules have explicit conditions and outcomes.
- Data, privacy, security and operational concerns are considered.
- Unknowns and assumptions are visible.
- Recommendations include trade-offs.
- Owner can correct, reject or defer any recommendation.

## When to stop asking
Stop probing a topic when behavior and decision are clear enough for the current stage, remaining uncertainty is low-impact or explicitly tracked, and further detail would not change the decision. Do not confuse exhaustive questioning with good analysis.


## L. Workflow discovery and design (mandatory)
After feature and journey analysis, derive candidate workflows from actual product context. Use `workflow-discovery.md` and record decisions in `workflow-inventory.md`. Assess identity/access, communications, lifecycle, data/sync, business operations, platform/security and domain-specific processes. Classify each as Required, Optional, Not Required or Needs Validation with rationale. Design selected workflows end-to-end and map cross-workflow dependencies. Do not treat a checklist as a requirement list.
