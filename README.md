# Skills

Agent skills that follow the [Agent Skills specification](https://agentskills.io/specification). Each skill is a folder containing a `SKILL.md` plus optional `references/` (guidance the agent reads when needed) and `assets/` (templates and other files used to produce output).

Skills are grouped by category under `skills/`, for example `skills/information-gathering/interviewing/`. When you install a skill, copy only the skill's own folder (`interviewing/`), not its category folder.

## Install in Claude Code

This repository is a Claude Code plugin marketplace called `javanibble`. Each skill category is a separate plugin. The `information-gathering` plugin is currently available and contains the interviewing skill.

Run these commands inside Claude Code.

### Add the marketplace

```
/plugin marketplace add andre-mare/skills
```

This registers the marketplace so Claude Code can see its plugins. It doesn't install anything yet.

### Install the plugin

```
/plugin install information-gathering@javanibble
```

You can also run `/plugin` on its own and pick the plugin from the menu. Restart Claude Code after installing so the skills load.

### Use a skill

You don't need to call a skill by name. Claude reads each skill's description and loads the skill when your request matches it. For example, "Interview me to work out the requirements for a new customer portal" loads the interviewing skill. See [Usage](#usage) for more examples.

To start a skill directly, type its name with the plugin prefix:

```
/information-gathering:interviewing
```

### Update

Fetch the latest version of the marketplace, then restart Claude Code:

```
/plugin marketplace update javanibble
```

To update automatically, run `/plugin`, open the **Marketplaces** tab, select `javanibble`, and turn on auto-update.

### Remove

Uninstall the plugin:

```
/plugin uninstall information-gathering@javanibble
```

To also remove the marketplace:

```
/plugin marketplace remove javanibble
```

Removing the marketplace also uninstalls any plugins you installed from it.

### Install without the plugin system

To install a single skill without the marketplace, clone the repository and copy the skill's folder into your personal skills directory:

```bash
git clone https://github.com/andre-mare/skills.git
mkdir -p ~/.claude/skills
cp -R skills/skills/information-gathering/interviewing ~/.claude/skills/
```

To share a skill with everyone working on a project, copy it into that project's `.claude/skills/` directory and commit it. Skills installed this way are called without a prefix, for example `/interviewing`. Start a new session after you copy a skill.

## Other platforms

### Claude apps (claude.ai and desktop)
1. Clone the repository, then zip the skill folder so that the zip contains the `interviewing/` folder with `SKILL.md` inside it:
   ```bash
   git clone https://github.com/andre-mare/skills.git
   cd skills/skills/information-gathering
   zip -r interviewing.zip interviewing
   ```
2. In Claude, open the Skills section of your settings and upload the zip.
3. Make sure the skill is switched on.

Skills in the Claude apps need code execution to be enabled. Some plans and organizations need an administrator to allow custom skills.

### Claude API
Upload the skill folder through the Skills API, then reference the skill in your requests. See the [Claude Agent Skills documentation](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for the current endpoints and request format.

### Other agents
Any agent that supports the Agent Skills specification can load these skills. Copy the skill folder into the skills directory your agent uses; check its documentation for the location.

## Usage

You don't need to call a skill by name. The agent reads each skill's description and loads the skill when your request matches it. For example, these requests would load the interviewing skill:

- "Interview me to work out the requirements for a new customer portal."
- "Before you write the architecture decision record, ask me what you need to know."
- "Run a discovery interview about our current integration platform."
- "Help me think through whether we should move our reporting to the cloud. Ask me questions first."

In Claude Code you can also start a skill directly as a slash command: `/information-gathering:interviewing` if you installed the plugin, or `/interviewing` if you copied the folder.

To check that a skill is installed, ask the agent which skills it has available.

## Catalogue

### Information gathering

#### [interviewing](skills/information-gathering/interviewing/)
Conducts focused, conversational interviews for discovery, requirements elicitation, decision exploration, and assessments, then hands off structured findings to another skill or deliverable.

How it works:
- Picks an interview style to suit the goal. The default is semi-structured, with follow-up questions that adapt to your answers.
- Asks one question at a time and skips anything you've already answered.
- Labels each finding as confirmed, reported, assumed, unknown, or in conflict, so gaps stay visible.
- Summarises the findings and asks you to confirm them before handing off.

You can skip any question or tell it to proceed with what it has.

Contents:
- `SKILL.md`: primary skill instructions.
- `references/`: interview styles, question techniques, interview flow, information quality, and Enterprise Architecture examples.
- `assets/`: interview plan template and structured findings template.

Not for job interview preparation.

### Communication
No skills yet.

### Software architecture
No skills yet.

## License
[MIT](LICENSE)
