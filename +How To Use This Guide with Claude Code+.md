<!-- CLAUDE_SKIP_START -->
# How to Use This Guide with Claude Code

This document explains how to set up and use the Sibelius Plugin Development Guide with Claude Code for ManuScript plugin development. This document is NOT intended to be read by Claude Code for any sort of reference -- it's intended for human users only.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Installation](#installation)
3. [Using the /sibelius Command](#using-the-sibelius-command)
4. [How It Works](#how-it-works)
5. [Example Usage](#example-usage)
6. [Tips for Best Results](#tips-for-best-results)
7. [Alternative: Direct Path Reference](#alternative-direct-path-reference)
8. [Troubleshooting](#troubleshooting)

---

## Architecture Overview

The Sibelius Claude Code integration uses a **coordinator/worker architecture** designed to conserve context while maintaining thoroughness:

```
┌─────────────────────────────────────────────────────────────────┐
│                     Your Conversation                           │
│                                                                 │
│  You ──► /sibelius ──► Coordinator ──► SibeliusPlugin-Expert   │
│                            │                    │               │
│                       (lightweight)        (isolated context)   │
│                            │                    │               │
│                       Asks questions       Reads docs           │
│                       Plans approach       Analyzes code        │
│                       Summarizes           Creates/edits files  │
│                            │                    │               │
│                            ◄────── Results ─────┘               │
└─────────────────────────────────────────────────────────────────┘
```

**Benefits:**
- **Context Conservation**: Documentation files are read in isolated agent context, not your main conversation
- **Thoroughness**: The agent has full access to all 10 documentation files
- **Efficiency**: Coordinator stays lightweight; only results return to main conversation
- **Sub-subagent Support**: For complex research tasks, the agent can spawn additional subagents

---

## Installation

The command and agent files are located in `Claude AI Commands (optional)/` within this guide directory.

### Step 1: Copy the Agent File

Copy `Claude AI Commands (optional)/SibeliusPlugin-Expert.md` to your Claude agents directory:

```
~/.claude/agents/SibeliusPlugin-Expert.md
```

On Windows, this is typically:
```
C:\Users\<YourUsername>\.claude\agents\SibeliusPlugin-Expert.md
```

### Step 2: Copy the Command File

Copy `Claude AI Commands (optional)/sibelius.md` to your Claude commands directory:

```
~/.claude/commands/sibelius.md
```

On Windows, this is typically:
```
C:\Users\<YourUsername>\.claude\commands\sibelius.md
```

### Step 3: Update the Agent's Local Paths

Edit `SibeliusPlugin-Expert.md` and update the **Local Paths** section at the very top of the file:

```
## Local Paths (UPDATE THESE FOR YOUR SYSTEM)

PLUGINS_DIR: C:\Dev\+Sibelius Plugins+\
GUIDE_DIR:   C:\Dev\+Sibelius Plugins+\+++Sibelius Plugin Development Guide (AI Generated)+++\
```

Change these paths to match where you have:
- **PLUGINS_DIR**: Your Sibelius plugins development directory
- **GUIDE_DIR**: This Sibelius Plugin Development Guide directory

**Note:** The coordinator file (`sibelius.md`) has no paths to update - only the agent file needs configuration.

### Step 4: Verify Installation

1. Start a new Claude Code session
2. Type `/` and look for `sibelius` in the command list
3. If it appears, you're ready to go!

---

## Using the /sibelius Command

Once installed, simply invoke the command and describe what you need:

```
/sibelius I need a plugin that transposes selected notes up an octave.
```

The coordinator will:
1. **Ask clarifying questions** if your request is ambiguous
2. **Delegate the heavy work** to the SibeliusPlugin-Expert agent
3. **Summarize the results** and ask if you need anything else

---

## How It Works

### The Coordinator (`/sibelius`)

The coordinator is a lightweight prompt that:
- Understands user requests
- Asks clarifying questions when needed
- Delegates actual work to the SibeliusPlugin-Expert agent
- Synthesizes and summarizes results

It does NOT read documentation files directly, keeping your main conversation context clean.

### The Worker Agent (SibeliusPlugin-Expert)

The agent runs in an isolated context and:
- Reads documentation files (all 10 guides)
- Analyzes existing plugins
- Creates and edits plugin files
- Debugs issues
- Has full edit authority

**Note:** Sibelius documentation files are all relatively small (under 1,200 lines), so the agent can usually read them directly without needing sub-subagents.

---

## Example Usage

### Example 1: Creating a New Plugin

```
/sibelius

I need to create a plugin that:
1. Finds all notes above C5
2. Colors them red
3. Adds "High Note" text above them
```

The coordinator will ask clarifying questions like:
- "Should this affect only selected notes or the entire score?"
- "What color value should be used for red?"
- "Should the text be system text or staff text?"

Then it delegates to the agent to create the plugin.

### Example 2: Debugging Existing Code

```
/sibelius

My plugin crashes when I try to access staff.NthBar(100). Here's the code:
[paste your code]

What's wrong?
```

The agent will analyze your code, reference the documentation, and identify the issue (likely accessing a bar beyond the staff's length without checking).

### Example 3: Learning a Specific Topic

```
/sibelius I want to learn how to use for each loops to iterate through notes in a selection. Show me examples.
```

The agent will read the relevant documentation and provide examples with explanations.

### Example 4: Score Manipulation

```
/sibelius Help me create a plugin that adds rehearsal marks every 8 bars.
```

The agent will reference the API documentation and create the plugin.

---

## Tips for Best Results

### Be Specific About Your Needs

**Good:**
```
/sibelius

I need a plugin that transposes all selected notes in the first staff
down a major third. I want proper error handling for empty selections.
```

**Less Effective:**
```
/sibelius Help with transposition.
```

### Mention Your Experience Level

```
/sibelius I'm familiar with programming but new to ManuScript. I need help understanding
how to access individual notes in a chord using the NoteRest object.
```

### Reference Existing Code When Debugging

```
/sibelius

Here's my plugin code:
[paste code]

It's not working as expected. The loop never finds any notes.
```

### Ask About Musical Concepts

```
/sibelius Show me how to calculate the correct rhythmic position for a dotted
eighth note in the middle of a 4/4 bar.
```

---

## Alternative: Direct Path Reference

If you don't want to set up the command/agent system, you can still reference the guide directly:

```
I need help with Sibelius plugin development. Please read the documentation at:
C:\Path\To\Sibelius Plugin Development Guide

Then help me [describe your task].
```

**However, this approach:**
- Consumes more context in your main conversation
- Requires specifying the path each time
- Doesn't benefit from the coordinator/worker architecture

The custom command setup is recommended for regular Sibelius plugin development.

---

## Troubleshooting

### Command Not Appearing

If `/sibelius` doesn't appear in the command list:

1. Verify the file exists at: `~/.claude/commands/sibelius.md`
2. Restart Claude Code
3. Check that the file has proper markdown formatting

### Agent Not Working

If the agent doesn't seem to work properly:

1. Verify the agent file exists at: `~/.claude/agents/SibeliusPlugin-Expert.md`
2. Check that the Local Paths section has valid paths
3. Ensure the GUIDE_DIR path points to this guide directory

### Documentation Not Found

If the agent reports it can't find documentation:

1. Verify GUIDE_DIR in the agent file points to the correct location
2. Check that all documentation files exist in that directory
3. Make sure paths don't have trailing spaces

---

## File Reference

### Files in `Claude AI Commands (optional)/`

| File | Purpose |
|------|---------|
| `sibelius.md` | Coordinator command - copy to `~/.claude/commands/` |
| `SibeliusPlugin-Expert.md` | Worker agent - copy to `~/.claude/agents/` |
| `README.md` | Quick reference for installation |

### Documentation Files (10 total)

| File | Lines | Description |
|------|-------|-------------|
| `00_MASTER_GUIDE.md` | ~1,150 | Master guide |
| `QUICK_START_GUIDE.md` | ~430 | Quick start |
| `01_API_Reference.md` | ~730 | API reference |
| `02_Architecture_Overview.md` | ~620 | Architecture |
| `03_Core_Concepts.md` | ~970 | Core concepts |
| `04_Patterns_And_Best_Practices.md` | ~850 | Best practices |
| `05_Working_Examples.md` | ~840 | Working examples |
| `06_Advanced_Topics.md` | ~690 | Advanced topics |
| `07_Error_Handling_And_Debugging.md` | ~750 | Debugging guide |
| `08_Troubleshooting_Guide.md` | ~890 | Troubleshooting |

---

*This guide helps you make the most of the Sibelius Plugin Development Guide when working with Claude Code. The coordinator/worker architecture ensures efficient context usage while providing comprehensive documentation access.*
<!-- CLAUDE_SKIP_END -->
