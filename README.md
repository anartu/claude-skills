# Claude Skills

Personal Claude Code slash commands. Each `.md` file in `commands/` is a `/skill-name` you can invoke in Claude Code.

## Skills

| Command | Description |
|---|---|
| `/start-news` | Starts the naver-daily news server at localhost:8000 |

## How to install

Clone this repo and symlink the commands folder to Claude's commands directory:

```bash
# Windows (PowerShell as Admin)
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\commands" -Target "C:\Users\Lenovo\Desktop\claude-skills\commands" -Force
```

Or manually copy any `.md` file into `C:\Users\Lenovo\.claude\commands\`.

## Adding a new skill

1. Create a new `.md` file in `commands/`
2. Write a short, clear prompt describing what Claude should do
3. The filename becomes the slash command (e.g. `fix-lint.md` → `/fix-lint`)
4. Commit and push
