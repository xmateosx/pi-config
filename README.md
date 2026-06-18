# Pi Configuration Backup

This repository backs up the Pi coding agent configuration and customizations for user **xmateosx**.

## Contents

- **AGENTS.md** - Project-level instructions and guidelines loaded automatically by Pi
- **prompts/** - Custom prompt templates for common coding tasks
- **settings.json** - Pi settings and preferences

## Structure

```
pi-config/
├── AGENTS.md              # Agent instructions and project notes
├── prompts/
│   ├── review.md          # Code review template
│   ├── test.md            # Test writing template
│   ├── debug.md           # Debugging template
│   ├── docs.md            # Documentation template
│   ├── refactor.md        # Code refactoring template
│   ├── optimize.md        # Performance optimization template
│   └── explain.md         # Code explanation template
└── settings.json          # Pi application settings
```

## Installation

To restore this configuration:

```bash
# Copy to Pi agent directory
cp -r prompts/ ~/.pi/agent/
cp AGENTS.md ~/.pi/agent/
cp settings.json ~/.pi/agent/
```

## Prompt Templates

Quick reference for available templates:

- `/review` - Code review
- `/test` - Test writing  
- `/debug` - Debugging help
- `/docs` - Documentation generation
- `/refactor` - Code refactoring
- `/optimize` - Performance optimization
- `/explain` - Code explanation

## Agent Instructions

See AGENTS.md for:
- Windows File Explorer usage
- Preferred AI model recommendations
- Project setup information
- Available customizations

---

Backup created on: 2026-06-17
