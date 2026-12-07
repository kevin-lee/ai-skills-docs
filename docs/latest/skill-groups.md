---
sidebar_position: 3.5
id: skill-groups
title: Skill Groups
---

# Skill Groups

Many skill repositories put their skills into groups with a plugin manifest. For example, `anthropics/skills` has `.claude-plugin/marketplace.json` with the groups `document-skills` and `example-skills`. Claude Code, Codex and other agents show the skills of a plugin as `group:skill`.

Since 2.12.0, [`install`](commands/install.md) keeps the group of each skill, and you can name a skill as `group:skill` in ai-skills commands.

## Where the Group Comes From

ai-skills takes the group from the source repository:

1. `.claude-plugin/marketplace.json`: each plugin gives its `name` to the skills in its `skills` list, or to all skills under its `source` folder. When 2 plugins list one skill, the first one wins and ai-skills prints a warning.
2. Otherwise, the nearest plugin manifest above the skill:
   - `.claude-plugin/plugin.json`
   - `.codex-plugin/plugin.json`
   - `.cursor-plugin/plugin.json`
   - a root `plugin.json` with the [Agent Plugins](https://agent-plugins.org) `$schema`

A skill with no manifest above it has no group. A group name that is not a valid skill name, or a path outside the repository, is ignored with a warning.

The group is recorded as `group` in `.aiskills.json`. See [Source Metadata](misc.md#source-metadata). An old `.aiskills.json` without `group` still loads.

## How a Grouped Skill Is Installed

The folder layout depends on the agent:

| Agent            | Installed as                                                     | Name in the agent |
|------------------|------------------------------------------------------------------|-------------------|
| Claude, Codex    | `<group>/.claude-plugin/plugin.json` + `<group>/skills/<skill>/` | `group:skill`     |
| All other agents | `<skill>/`                                                       | `skill`           |

For example, `document-skills:pdf` installed for Claude in project scope is in:

```
.claude/skills/
└── document-skills/
    ├── .claude-plugin/
    │   └── plugin.json        # {"name": "document-skills"}
    └── skills/
        └── pdf/
            ├── SKILL.md
            └── .aiskills.json
```

Claude Code and Codex load such a group folder as a plugin, with no install step. A project group folder in `.claude/skills/` loads in Claude Code only after you accept the workspace trust dialog, and only when you start Claude Code in the project root.

`install`, the marketplace install in [`search`](commands/search.md) and [`sync`](commands/sync.md) use the layout of the target agent. So `sync` from Claude to Cursor copies `document-skills/skills/pdf/` to `pdf/`, and `sync` from Cursor to Claude puts it back into the group folder.

## Names in Commands

[`read`](commands/read.md), [`remove`](commands/remove.md), [`sync`](commands/sync.md) and [`update`](commands/update.md) accept 3 forms of a name:

| Form          | Example               | Meaning                                                      |
|---------------|-----------------------|--------------------------------------------------------------|
| `group:skill` | `document-skills:pdf` | One skill in a group                                         |
| `skill`       | `pdf`                 | The same skill, when no other group has a skill named `pdf`  |
| `group`       | `document-skills`     | All skills in the group                                      |

```bash
aiskills read document-skills:pdf --agent claude --project  # One skill in a group
aiskills read pdf --agent claude --project                  # The same skill, when no other group has a skill named pdf
aiskills remove document-skills --agent all --project       # All skills in the group
```

- A name that is in more than one group is an error that lists the choices, for example `one:review, two:review`.
- [`list`](commands/list.md), [`search`](commands/search.md), the messages of all commands and `AGENTS.md` show a grouped skill as `group:skill`.
- `remove` deletes a group folder when its last skill is removed. [`cleanup`](commands/cleanup.md) does the same.

## Clashes

### Same Skill Name in 2 Groups

In a flat folder (all agents except Claude and Codex), `one:review` and `two:review` both need the folder `review/`.

- Without `--yes`, `install` asks what to do. `Rename` suggests `group-skill`, for example `two-review`.
- With `--yes`, `install` and `sync` skip the second skill and print a warning. `install` lists the skipped skills at the end.
- Installing the same skill again still replaces it.

### Group and Skill with the Same Name

In the Claude and Codex directories, a group `review` and a skill `review` without a group both need the folder `review/`.

- `install` and `sync` refuse such a skill or group with an error, in both orders, and change nothing.
- `list` shows both parts of a folder that already has both.
- `remove` and `cleanup` refuse to remove the skill without a group from such a folder. Remove it by hand.

### Codex and Universal

Codex reads both `.codex/skills/` and `.agents/skills/`. If you install a grouped skill for both Codex and Universal, Codex can list it two times, and `install` warns about it.
