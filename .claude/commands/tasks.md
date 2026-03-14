You have access to Taskwarrior for task management. Use the `task` CLI directly (not the REST API) to manage tasks.

## Available Commands

```bash
# List pending tasks
task list

# List tasks with filters
task project:tas list
task +bug list
task priority:H list

# Full JSON export (for programmatic use)
task export
task project:tas export

# Add a task
task add "description" project:<project> priority:<H|M|L> +tag1 +tag2

# Modify a task
task <id> modify priority:H +newtag
task <id> modify project:newproject

# Complete a task
task <id> done

# Start/stop working on a task
task <id> start
task <id> stop

# Add notes to a task
task <id> annotate "note text"

# Delete a task
task <id> delete

# Dependencies
task <id> modify depends:<other_id>

# Undo last action
task undo

# View task details
task <id> info

# List projects and tags
task _projects
task _tags
```

## Conventions

- **Projects**: Use lowercase (e.g., `tas`, `setup`, `android-app`)
- **Tags**: Use `+bug`, `+feature`, `+enhancement`, `+setup`, `+refactor`, `+docs`, `+urgent`
- **Priority**: `H` (high), `M` (medium), `L` (low)
- **Workflow**: `task add` → `task start` → annotate progress → `task done`

## When to Use

- When the user asks to track, add, list, update, or complete tasks
- When breaking down work into subtasks
- When reporting progress on a project
- Before starting work, check `task project:<project> list` for existing tasks

## Task API (alternative)

A REST API is also available at `http://localhost:8278` when running. Start with `task-api`. Use this only if HTTP access is needed (e.g., remote Claude workers). For local use, prefer the CLI directly.
