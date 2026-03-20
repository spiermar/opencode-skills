# OpenCode Skills

Custom skills for OpenCode CLI.

## About

This repository contains a collection of skills that extend OpenCode's capabilities. Each skill provides specialized instructions and workflows for specific tasks.

## Available Skills

| Skill | Description |
|-------|-------------|
| [opencode-session-manager](skills/opencode-session-manager/SKILL.md) | Monitor OpenCode sessions, check status, find sessions waiting for user input |

## Using Skills

Skills in this repository can be used with OpenCode by referencing their location. See the [OpenCode documentation](https://opencode.ai) for details on skill installation.

## Contributing

To add a new skill:

1. Create a directory under `skills/` with your skill name
2. Add a `SKILL.md` file with frontmatter:
   ```yaml
   ---
   name: skill-name
   description: When to use this skill
   ---
   ```
3. Include instructions, examples, and any supporting files
