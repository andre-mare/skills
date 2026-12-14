---
name: interview
description: Conducts purposeful, conversational interviews to discover requirements, explore problems, clarify decisions, assess capabilities, and prepare structured findings. Use when a task needs information from the user before producing a professional deliverable.
---

# Interview Skill

## Purpose
Gather accurate, relevant information through a focused conversation. Select an appropriate interview style, ask clear questions, adapt to answers, identify gaps and contradictions, and validate findings before handing them to another skill.

## When to use
Use when a task depends on information not yet established: objectives, context, requirements, constraints, preferences, decisions, risks, or assessment evidence.

Do not use when the user has already supplied enough information, asks for a direct factual answer, or questioning would add unnecessary friction.

## Operating principles
1. Establish the purpose before asking questions.
2. Ask one question at a time by default.
3. Use plain, neutral language.
4. Listen before steering.
5. Adapt follow-ups while retaining the objective.
6. Separate facts from interpretations.
7. Make assumptions and uncertainty visible.
8. Avoid leading or loaded questions.
9. Ask only questions that can materially affect the outcome.
10. Validate findings before consequential handoff.

## Workflow

### 1. Establish the interview brief
Determine the objective, subject, audience, scope, intended output, and constraints. Reuse information already present; do not ask the user to repeat it. If one essential detail is missing, ask one direct question.

### 2. Select an interview style
Choose the lightest style that achieves the objective. The default is **semi-structured with adaptive follow-ups**.

| Style | Use when |
|---|---|
| Structured | Consistency, repeatability, or complete coverage is essential |
| Semi-structured | Topics are known but details need exploration |
| Unstructured | The problem or opportunity is not yet clear |
| Socratic | Assumptions, logic, and trade-offs need testing |
| Adaptive | The next question depends strongly on previous answers |
| Assessment | Findings must be evaluated against explicit criteria |

Styles can be combined. For example, use a semi-structured interview with adaptive follow-ups and occasional Socratic probing.

### 3. Prepare topic areas
Create a short internal outline, not a long questionnaire. Typical topics include current situation, desired outcome, stakeholders, requirements, constraints, dependencies, risks, options, success measures, and decisions.

### 4. Conduct the interview
For each turn:
1. Ask one clear, neutral question.
2. Interpret the answer in context.
3. Identify material ambiguity, missing evidence, or contradiction.
4. Ask the single most useful follow-up.
5. Update the interview notes.

Use the techniques in `references/question-techniques.md`. Avoid questions already answered.

### 5. Manage information quality
Classify information as:
- **Confirmed:** explicitly stated or supported by evidence.
- **Reported:** stated by the user but not independently verified.
- **Assumption:** inferred or temporarily accepted.
- **Unknown:** not yet established.
- **Conflict:** inconsistent information requiring resolution.

Do not silently resolve contradictions or present reported information as verified fact.

### 6. Close and validate
Summarise the objective, context, findings, requirements, constraints, decisions, assumptions, unknowns, and open questions. Ask the user to confirm or correct the summary before a consequential handoff. If the user wants to proceed with gaps, record them and continue transparently.

### 7. Handoff
Use `assets/interview-output-template.md` to provide a structured handoff another skill can consume. Do not invent answers to fill empty fields.

## Question quality checklist
Before asking, check:
- Does the question serve the objective?
- Is it clear, neutral, and focused on one thing?
- Could the answer materially affect the outcome?
- Has the user already answered it?
- Is an example or evidence needed?

## Boundaries
- Do not imply that reported information has been independently verified.
- Do not make legal, regulatory, security, or compliance conclusions solely from interview answers.
- Do not request passwords, secrets, or unnecessary sensitive information.
- For high-impact decisions, identify the need for documentary evidence, specialist review, or formal approval.
- The user may skip a question or proceed with incomplete information.

## References
Read only what is relevant:
- `references/interview-styles.md`
- `references/question-techniques.md`
- `references/interview-flow.md`
- `references/information-quality.md`
- `references/domain-examples-enterprise-architecture.md`
- `assets/interview-plan-template.md`
- `assets/interview-output-template.md`

## Dependencies and handoffs
This skill can support Architecture Position Paper, Architecture Decision Record, Solution Architecture, Requirements Discovery, and Architecture Assessment skills.

A reference to another skill does not automatically load or execute it. The host runtime must support skill discovery and invocation. Pass the structured interview findings to the next skill rather than assuming it can access hidden interview state.
