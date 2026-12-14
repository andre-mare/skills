---
name: interview
description: Conducts purposeful, conversational interviews to discover requirements, explore problems, clarify decisions, assess capabilities, and prepare structured findings for handoff. Use when a task depends on information not yet established (objectives, context, requirements, constraints, risks, decisions, or assessment evidence), or when the user asks to be interviewed or asks for discovery, requirements elicitation, stakeholder interviews, or an assessment. Do not use when the user has already supplied enough information, asks for a direct factual answer, or wants help preparing for a job interview.
license: MIT (see LICENSE at the repository root)
metadata:
  author: André Maré
  version: "2.0.0"
---

# Interview

## Style
Use the style the user asks for: structured, semi-structured, unstructured, Socratic, adaptive, or assessment. Otherwise default to semi-structured.

For an assessment, agree the criteria and rating scale with the user before asking any questions. Never assign a score without them.

## Ask in rounds
Ask every question you can ask now: those that do not depend on an answer you have not yet heard. Number them. Hold back any question whose relevance depends on another question in the same round. After each round, ask the questions the answers have unlocked or made necessary.

- **Decisions and preferences:** give your recommended answer, worded so "yes" accepts it.
- **Facts about the user's situation:** ask without suggesting an answer. Guessing invites the user to agree with a wrong premise.
- **Unstructured or non-expert interviews:** ask one question at a time instead of rounds.

Finding facts is your job. If a question can be answered from files, tools, or documents available to you, look it up instead of asking; use a sub-agent if one is available, and keep asking the questions that do not depend on it.

## Label what you learn
Label each finding **Confirmed** (supported by evidence you have seen), **Reported** (stated by the user, not verified), **Assumption**, **Unknown**, or **Conflict**. Never present reported information as confirmed, and never resolve a conflict silently.

## Finish
The interview is done when every topic the intended output needs is settled, or labelled Unknown or Assumption. If the user stops early, label the gaps.

Ask the user to confirm or correct a summary of the findings before any consequential handoff. Then produce the handoff using `assets/interview-output-template.md`. Leave empty fields empty.

Interview answers alone do not support legal, regulatory, security, or compliance conclusions. For high-impact decisions, name the evidence, specialist review, or approval still needed.
