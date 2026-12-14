# Skills

Agent skills that follow the [Agent Skills specification](https://agentskills.io/specification). Each skill is a folder containing a `SKILL.md` plus optional `references/` (guidance the agent reads when needed) and `assets/` (templates and other files used to produce output).

## Installation
Copy a skill's folder into the skill location your agent platform supports. The platform must support skill discovery and loading; these files alone do not install a skill or guarantee runtime dependency resolution.

## Catalogue

### Information gathering

#### [interviewing](skills/information-gathering/interviewing/)
A reusable interviewing capability for discovery, requirements elicitation, decision exploration, and assessments.

- `SKILL.md`: primary skill instructions.
- `references/`: interview styles, question techniques, workflow, information quality, and Enterprise Architecture examples.
- `assets/`: optional interview plan template and structured findings handoff template.

Default approach: a semi-structured interview with adaptive follow-up questions, one question at a time, with a concise findings summary validated before handoff.

### Communication
No skills yet.

### Software architecture
No skills yet.

## License
[MIT](LICENSE)
