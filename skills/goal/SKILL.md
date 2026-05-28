---
name: goal
description: Set a goal with create_goal — main conversation manages state, subagents only for parallel data fetches.
---

**CRITICAL: create_goal / update_goal / get_goal must be called in the main conversation. Subagents (task) write to their own session — goal state is invisible to them. Never delegate goal state management to a subagent.**

---

# Goal — State-Tracked Iteration

## Architecture Rule

```
+-----------------------------------------------+
|  Main Conversation (owns goal state)          |
|  - create_goal() / update_goal() / get_goal() |
|  - Decide next step                           |
|  - Aggregate results, judge completion         |
|  - CAN launch task() for data gathering        |
+-----------------------------------------------+
|  Subagent (task) — stateless worker           |
|  - Search, scrape, fetch data in parallel      |
|  - Return raw results to main conversation     |
|  - MUST NOT call create_goal / update_goal     |
+-----------------------------------------------+
```

## Tools

| Tool | Where | Purpose |
|------|-------|---------|
| create_goal(objective) | Main only | Set the goal at start |
| get_goal() | Main only | Check state before each step |
| update_goal(status) | Main only | Mark complete / blocked |
| task(...) | Main only | Parallel data gathering (not state mgmt) |

## Workflow

### Iteration-based tasks (compile -> fix -> compile)

AI does everything directly, no subagents needed:

```
create_goal("Fix all TypeScript errors")
-> run typecheck -> see 5 errors
-> fix each error
-> run typecheck -> 0 errors
-> update_goal("complete")
```

### Data-gathering tasks (search 50 sources)

Main conversation manages state, subagents do parallel searches:

```
create_goal("Collect E260 prices from 50 sources")
-> Launch parallel tasks to search different sites
-> Collect results, merge, deduplicate
-> 50 sources covered? -> update_goal("complete")
-> Not enough? -> launch more tasks, repeat
```

## Commands

| Command | Effect |
|---------|--------|
| /goal <objective> | Set a new goal |
| /goal pause | Pause auto-continuation |
| /goal resume | Resume auto-continuation |
| /goal clear | Remove the goal |

## Notes

- Cross-turn: call get_goal() at the start of the next conversation to continue
- If blocked, call update_goal(status: "blocked") with an explanation
- Subagents CANNOT see or modify goal state
