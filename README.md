# task-guide

This skill records engineering work in numbered files in the `tasks/` folder.
The text follows the ASD-STE100 writing rules in the user's language.

## Installation

Clone the repository into your agent's skills folder:

```bash
git clone git@github.com:naoeosavio/task-guide.git ~/.claude/skills/task-guide
```

If your agent uses a different folder, change the path.

## Update

```bash
git -C ~/.claude/skills/task-guide pull
```

## Structure

- `SKILL.md`: the main skill rules.
- `references/`: the details the agent reads when needed.
