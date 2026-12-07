---
sidebar_position: 8
id: cleanup
title: cleanup
---

# cleanup

Remove installed skills that their source no longer has.

When a skill is deleted from its source repository or local folder, the installed copy stays. [`update`](./update.md) only reports it as skipped. `cleanup` finds these skills and removes them.

## Synopsis

```bash
aiskills cleanup [options]
```

## Interactive Mode (Recommended)

```bash
aiskills cleanup
```

The interactive flow is:

1. **Select scope** - `global`, `project` or `both`. `cleanup` asks only when installed skills exist in both scopes.
2. **Check the sources** - `cleanup` prints one result line for each skill that is not in its source, and a summary.
3. **Select the skills to remove** - a multi-select prompt shows the orphaned skills, with all of them selected. Unselect the skills to keep.
4. **Confirm removal** - a final `Are you sure? (y/N)` prompt before deletion.

:::note Tip
In any multi-select prompt, press **Shift+Tab** to toggle select/deselect all.
:::

## Non-Interactive Mode

```bash
aiskills cleanup --yes                 # Remove all orphaned skills in both scopes
aiskills cleanup --project --yes       # Remove orphaned project skills
aiskills cleanup --global --yes        # Remove orphaned global skills
```

- `--yes` (`-y`) removes all orphaned skills without a prompt. Without a scope flag, it checks both scopes.
- Without terminal input (for example in Continuous Integration (CI)) and without `--yes`, `cleanup` only lists the orphaned skills and removes nothing:

```
Nothing was removed. Run `aiskills cleanup --yes` to remove the orphaned skills.
```

## Options

| Flag        | Short | Description                                 |
|-------------|-------|---------------------------------------------|
| `--project` | `-p`  | Clean up project skills only                |
| `--global`  | `-g`  | Clean up global skills only                 |
| `--yes`     | `-y`  | Remove all orphaned skills without a prompt |

Use both `--project` and `--global` to check both scopes without a scope prompt. The scope works as it does for [`update`](./update.md#choose-the-scope).

## How It Works

`cleanup` checks only the skills that ai-skills installed, that is the skills with a `.aiskills.json` file. It never touches a skill that you copied into a skills directory by hand.

For each skill, `cleanup` reads the source from `.aiskills.json` (see [Source Metadata](../misc.md#source-metadata)) and looks for the skill's `SKILL.md` there:

1. **Git sources** - `cleanup` clones each repository and branch one time, as [`update`](./update.md) does, through the [Git authentication](../git-authentication.md) fallback chain. Then it looks for `SKILL.md` at the recorded `subpath`.
2. **Local sources** - `cleanup` looks for `SKILL.md` in the recorded local folder.

`cleanup` only reads the source. It never switches a skill to another branch.

## Results

`cleanup` prints one result line for each skill that is not in its source. A skill that is still in its source gets no line.

```
🟥 Orphaned:    old-skill (global, Claude): ~/.claude/skills (SKILL.md not found in source at skills/old-skill)
🟨 Moved:       review (global, Claude): ~/.claude/skills (now at plugins/dev/skills/review - re-install to track it)
⬜ Not checked: foo (global, Claude): ~/.claude/skills (git clone failed)
Summary: 1 orphaned, 1 moved, 1 not checked, 12 in source, 2 not installed by aiskills (17 total)
```

| Status           | Meaning                                                                                                   | What `cleanup` does |
|------------------|-----------------------------------------------------------------------------------------------------------|---------------------|
| 🟥 `Orphaned`    | The source no longer has the skill's `SKILL.md`. For a local source, the folder exists but has no `SKILL.md` | Removes the skill   |
| 🟨 `Moved`       | The recorded path has no `SKILL.md`, but a skill folder with the same name is at another path in the repository | Keeps the skill. Re-install it to track the new path |
| ⬜ `Not checked` | `cleanup` could not check the source                                                                       | Keeps the skill     |

A skill is **Not checked** for one of these reasons:

| Detail                                 | Cause                                                                     |
|----------------------------------------|---------------------------------------------------------------------------|
| `git clone failed`                     | The clone failed with every authentication method                         |
| `branch '<branch>' not found`          | The recorded [branch](./install.md#named-branches) is missing in the repository |
| `local source folder not found: <path>` | The local source folder does not exist, for example on a drive that is not mounted |
| `missing repo URL metadata`            | `.aiskills.json` of a Git skill has no `repoUrl`                          |
| `missing local path metadata`          | `.aiskills.json` of a local skill has no `localPath`                      |

When no skill is orphaned, `cleanup` prints `No orphaned skills found.`

## Removal

`cleanup` removes a skill as [`remove`](./remove.md) does:

- It deletes the skill folder and prints a `✅ Removed:` line for each skill.
- It deletes a [group folder](../skill-groups.md) of Claude or Codex when its last skill is removed.
- It updates `AGENTS.md` for the agents that use it. See [AGENTS.md](../supported-agents.md#agentsmd).
- It refuses to remove a skill without a group from a Claude or Codex folder that also holds a group with the same name, as `remove` does. See [Clashes](../skill-groups.md#clashes).

```
✅ Removed: old-skill (global, Claude): ~/.claude/skills

✅ Removed 1 skill(s)
```
