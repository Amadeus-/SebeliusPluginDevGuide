# SibeliusPlugin-Expert - Quick Start Guide

## Architecture

The Sibelius plugin system uses a **coordinator/worker architecture**:

| Component | Role |
|-----------|------|
| `/sibelius` command (coordinator) | Handles user interaction, asks clarifying questions, delegates heavy work to the agent |
| `SibeliusPlugin-Expert` agent (worker) | Does the actual work: reads documentation, analyzes plugins, creates/edits files |

This conserves context in the main conversation while maintaining thoroughness.

---

## Installation

1. Copy `SibeliusPlugin-Expert.md` to `~/.claude/agents/`
2. Copy `sibelius.md` to `~/.claude/commands/`
3. Edit `SibeliusPlugin-Expert.md` and update the **Local Paths** section at the top:
   - `PLUGINS_DIR`: Your Sibelius plugins directory
   - `GUIDE_DIR`: Your Sibelius Plugin Development Guide directory
4. Edit `sibelius.md` and update the **User Configuration** table at the top:
   - **Plugins Directory**: Your Sibelius plugins directory
   - **Guide Directory**: Your Sibelius Plugin Development Guide directory

---

## How to Use

Simply invoke `/sibelius` and describe what you need:

```
/sibelius "I need a plugin that transposes selected notes up an octave"
```

The coordinator will:
1. Ask clarifying questions if needed
2. Delegate heavy work to the SibeliusPlugin-Expert agent
3. Summarize results

You can also spawn the agent directly via Task tool:

```
Task(subagent_type="SibeliusPlugin-Expert", prompt="Create a transposition plugin...")
```

---

## What the Agent Does

- Reads your comprehensive guide (10 documentation files)
- Knows your directories (Plugins, Guide location)
- Follows best practices (score hierarchy, null checks, iteration patterns)
- Handles all tasks (creating, editing, debugging, refactoring plugins)
- Applies correct API usage (Sibelius objects, ManuScript syntax)
- Ensures code quality (proper error handling, edge case handling)
- Can spawn sub-subagents for complex research tasks

---

## Context Efficiency

The architecture is designed to conserve context:

- Coordinator stays lightweight (no large file reads)
- Agent reads documentation in isolated context
- Large plugin analysis happens in agent context
- Only results/summaries return to main conversation

> **Note:** Sibelius documentation files are all relatively small (under 1,200 lines), so the agent can usually read them directly without needing sub-subagents.
