# Claude Orchestrator

Spawn and manage parallel [Claude Code](https://docs.anthropic.com/en/docs/claude-code) workers using tmux and [Taskwarrior](https://taskwarrior.org/).

A parent Claude Code instance delegates coding tasks to child Claude Code workers running in tmux sessions. Each worker is tracked as a Taskwarrior task, giving you a unified view of what's running, what's done, and what's next.

## What's Included

| Component | Path | Description |
|-----------|------|-------------|
| **Orchestrator skill** | `.claude/commands/orchestrator.md` | Claude Code slash command (`/orchestrator`) for managing workers |
| **Tasks skill** | `.claude/commands/tasks.md` | Claude Code slash command (`/tasks`) for Taskwarrior integration |
| **claude-orchestrator** | `bin/claude-orchestrator` | Shell script that spawns/monitors/kills workers in tmux |
| **task-api** | `bin/task-api` | Optional REST API wrapper around Taskwarrior (for remote workers) |

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- [Taskwarrior](https://taskwarrior.org/) (`brew install task` / `apt install taskwarrior`)
- [tmux](https://github.com/tmux/tmux) (`brew install tmux` / `apt install tmux`)
- Python 3 + Flask (only for `task-api`)

## Installation

### 1. Install the slash commands

Copy the skill files into your Claude Code commands directory:

```bash
mkdir -p ~/.claude/commands
cp .claude/commands/orchestrator.md ~/.claude/commands/
cp .claude/commands/tasks.md ~/.claude/commands/
```

### 2. Install the scripts

Copy the scripts somewhere on your `$PATH`:

```bash
cp bin/claude-orchestrator ~/bin/
cp bin/task-api ~/bin/
chmod +x ~/bin/claude-orchestrator ~/bin/task-api
```

Or symlink them:

```bash
ln -s "$(pwd)/bin/claude-orchestrator" ~/bin/claude-orchestrator
ln -s "$(pwd)/bin/task-api" ~/bin/task-api
```

### 3. (Optional) Install Flask for task-api

```bash
pip install flask
```

## Usage

### Quick Start

1. Open Claude Code and create some tasks:

   ```
   /tasks
   > task add "Build REST API" project:myapp priority:H +feature
   > task add "Write tests" project:myapp priority:M +test depends:1
   ```

2. Switch to orchestrator mode and spawn workers:

   ```
   /orchestrator
   > claude-orchestrator spawn 1
   > claude-orchestrator spawn 2
   ```

3. Monitor progress:

   ```
   > claude-orchestrator status-all
   ```

4. Send instructions to a worker:

   ```
   > claude-orchestrator send 1 "use PostgreSQL, not SQLite"
   ```

5. Mark tasks complete:

   ```
   > claude-orchestrator done 1
   ```

### Orchestrator Commands

| Command | Description |
|---------|-------------|
| `claude-orchestrator spawn <task-id>` | Spawn a worker for a Taskwarrior task |
| `claude-orchestrator send <task-id> "msg"` | Send a message to a running worker |
| `claude-orchestrator status <task-id> [lines]` | View last N lines of worker output |
| `claude-orchestrator status-all` | Check all workers at once |
| `claude-orchestrator list` | List active workers |
| `claude-orchestrator attach <task-id>` | Attach to worker's tmux session |
| `claude-orchestrator log <task-id>` | View full scrollback or saved log |
| `claude-orchestrator kill <task-id>` | Kill a worker (saves log automatically) |
| `claude-orchestrator kill-all` | Kill all workers |
| `claude-orchestrator done <task-id>` | Kill worker + mark task done |

### Task API (Optional)

Start the REST API for remote access to Taskwarrior:

```bash
task-api              # runs on port 8278
task-api --port 9000  # custom port
```

Endpoints:

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/tasks` | List tasks (`?filter=project:myapp`) |
| `GET` | `/tasks/<id>` | Get a single task |
| `POST` | `/tasks` | Add a task |
| `PUT` | `/tasks/<id>` | Modify a task |
| `POST` | `/tasks/<id>/done` | Complete a task |
| `POST` | `/tasks/<id>/start` | Start a task |
| `POST` | `/tasks/<id>/stop` | Stop a task |
| `DELETE` | `/tasks/<id>` | Delete a task |
| `POST` | `/tasks/<id>/annotate` | Add annotation |
| `GET` | `/projects` | List projects |
| `GET` | `/tags` | List tags |

## How It Works

```
┌─────────────────────────┐
│  Parent Claude Code     │
│  (you interact here)    │
│                         │
│  /orchestrator          │
│  claude-orchestrator    │
│    spawn / send /       │
│    status / done        │
└──────────┬──────────────┘
           │ tmux sessions
     ┌─────┼─────┐
     ▼     ▼     ▼
  ┌─────┐┌─────┐┌─────┐
  │cw-1 ││cw-2 ││cw-3 │   Child Claude Code workers
  │     ││     ││     │   (--dangerously-skip-permissions)
  └─────┘└─────┘└─────┘
           │
     Taskwarrior
     (task tracking)
```

## License

MIT
