# Agent Instructions for matth

## Windows File Explorer

When opening Windows File Explorer from Git Bash/terminal:

**Correct approach:**
```bash
cd /path/to/directory && start .
```

This opens File Explorer at the current directory correctly.

**Why other methods fail:**
- `explorer "/c/Users/..."` - explorer.exe doesn't understand Git Bash POSIX paths
- `explorer "C:\Users\..."` - backslash escaping issues in bash strings  
- Use `start .` (open current directory) to avoid path conversion issues entirely

**Alternative (direct path):**
```bash
start "" "C:\Users\matth\path\to\directory"
```

Always use the `start` command with Windows native paths when needed.

## Project Setup

- **Location:** ~/HelloWorld
- **GitHub:** https://github.com/xmateosx/HelloWorld
- **Skills Folder:** ~/.pi/agent/npm/node_modules/pi-web-access/skills
- **Prompts Folder:** ~/.pi/agent/prompts/

## Available Prompt Templates

Type these in Pi to expand templates:
- `/review` - Code review
- `/test` - Test writing
- `/debug` - Debugging help
- `/docs` - Documentation generation
- `/refactor` - Code refactoring
- `/optimize` - Performance optimization
- `/explain` - Code explanation

## Preferred AI Models for Tasks

- **Install/Update tasks:** Claude 3.5 Sonnet (best for CLI and packages), GPT-4o, or Claude Opus 4.8 for complex issues
- **Switch models:** Use `/model` or `Ctrl+P` to cycle through favorites
