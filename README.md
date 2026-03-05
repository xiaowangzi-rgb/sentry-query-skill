# Sentry Query Skill

A Claude Code skill for querying Sentry errors by user ID.

## Setup

1. Add this skill to your Claude Code config:

```bash
# In your ~/.claude/settings.json, add to "skills" array:
# Or use Claude Code command:
claude skill add /path/to/sentry-query-skill
```

2. Set your Sentry Auth Token as environment variable:

```bash
# Add to your ~/.zshrc or ~/.bashrc
export SENTRY_AUTH_TOKEN="your_token_here"
```

3. Reload your shell:

```bash
source ~/.zshrc
```

## Usage

In Claude Code, just say:

> "Query Sentry errors for user 319013"

Claude will use the skill to fetch and display the user's recent errors with links.

## Configuration

Default settings in `SKILL.md`:
- **Organization**: `matching-story`
- **Project**: `matching-story`

Edit `SKILL.md` to change these for your own Sentry setup.
