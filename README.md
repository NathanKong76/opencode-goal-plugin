# opencode-goal-plugin

`/goal` plugin for opencode — multi-turn autonomous goal execution.

## Install

```bash
npm install -g opencode-goal-plugin
```

Add to `opencode.json`:

```json
{
  "plugin": ["opencode-goal-plugin"]
}
```

## Skill Setup

The `/goal` slash command requires a SKILL.md file. Copy it into your project:

```
mkdir -p .opencode/skills/goal
cp -r <node_modules>/opencode-goal-plugin/skills/goal/SKILL.md .opencode/skills/goal/
```

Restart opencode.

## Usage

```
/goal fix all TypeScript errors
/goal pause
/goal resume
/goal clear
```

The AI will call `create_goal()`, work across turns, and call `update_goal("complete")` when done.
