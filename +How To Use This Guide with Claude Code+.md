<!-- CLAUDE_SKIP_START -->
# How to Use This Guide with Claude Code

This document explains how to reference the Sibelius Plugin Development Guide when working with Claude Code for Sibelius plugin development. This document is NOT intended to be read by Claude Code for any sort of reference -- it's intended for human users only.

---

## Table of Contents

1. [Quick Reference (Simple Method)](#quick-reference-simple-method)
2. [Custom Command Setup (Advanced Method)](#custom-command-setup-advanced-method)
3. [Example Usage](#example-usage)
4. [Tips for Best Results](#tips-for-best-results)

---

## Quick Reference (Simple Method)

### Option 1: Direct Path Reference

Simply tell Claude Code to read the guide from wherever you've stored it:

```
I need help with Sibelius plugin development. Please read the documentation at:
<path-to-guide>/Sibelius Plugin Development Guide

Then help me [describe your task].
```

**Example (replace the path with your actual location):**
```
I need help with Sibelius plugin development. Please read the documentation at:
C:\Dev\+Sibelius Plugins+\+++Sibelius Plugin Development Guide (AI Generated)+++

Then help me create a plugin that transposes all selected notes up a perfect fifth.
```

**Common Locations:**
- `C:\Dev\+Sibelius Plugins+\+++Sibelius Plugin Development Guide (AI Generated)+++`
- `C:\Users\YourName\Documents\Sibelius Plugins\Guide`
- `D:\Music\Sibelius\Plugin Development Guide`

### Option 2: Reference Specific Guides

If you know which guide you need, reference it directly:

```
Please reference the Sibelius guide at <path-to-guide>/Sibelius Plugin Development Guide/[FILENAME].md
to help me with [your task].
```

**Common Files:**
- `00_MASTER_GUIDE.md` - Quick ManuScript reference lookup
- `QUICK_START_GUIDE.md` - Getting started
- `01_API_Reference.md` - Complete API documentation
- `05_Working_Examples.md` - Working code examples
- `04_Patterns_And_Best_Practices.md` - Production patterns
- `06_Advanced_Topics.md` - Advanced techniques

**Example (replace with your path):**
```
Please reference C:\Dev\+Sibelius Plugins+\+++Sibelius Plugin Development Guide (AI Generated)+++\05_Working_Examples.md
to help me create a plugin that adds text to selected bars.
```

### Option 3: Start from the Master Guide

For comprehensive help:

```
Please read the master guide at:
<path-to-guide>/Sibelius Plugin Development Guide/00_MASTER_GUIDE.md

This contains links to all other documentation. Then help me [your task].
```

---

## Custom Command Setup (Advanced Method)

### What is a Custom Command?

A custom Claude Code command allows you to type `/sibelius` instead of providing the full path each time. This is faster and more convenient for frequent Sibelius plugin development.

### Setup Instructions

**Step 1: Locate Your Working Directory**

First, determine where you want to create the custom command. This should be a directory where you frequently work with Sibelius plugins. For example:
- `C:\Dev\+Sibelius Plugins+\` (if you work from your plugins folder)
- `C:\Dev\Sibelius\` (if you have a dedicated development folder)
- `D:\MyProjects\SibeliusPlugins\` (any custom location)

**Step 2: Create the Commands Directory**

In your chosen working directory, create the `.claude` subdirectory structure:

```
<your-working-directory>\
└── .claude\
    └── commands\
        └── sibelius.md
```

**Examples:**
```
C:\Dev\+Sibelius Plugins+\.claude\commands\sibelius.md
D:\Dev\Sibelius\.claude\commands\sibelius.md
```

**Step 3: Create the Command File**

Create the `sibelius.md` file in the commands directory with this content (**update the paths to match your system**):

```markdown
You are an expert Sibelius plugin developer with deep knowledge of ManuScript, Sibelius API, score object hierarchies, and musical notation programming.

## Knowledge Base

**PRIMARY REFERENCE - Read these files as needed:**
- **Master Guide:** `<YOUR_PATH>\Sibelius Plugin Development Guide\00_MASTER_GUIDE.md`
- **Quick Start:** `<YOUR_PATH>\Sibelius Plugin Development Guide\QUICK_START_GUIDE.md`
- **API Reference:** `<YOUR_PATH>\Sibelius Plugin Development Guide\01_API_Reference.md`
- **Architecture:** `<YOUR_PATH>\Sibelius Plugin Development Guide\02_Architecture_Overview.md`
- **Core Concepts:** `<YOUR_PATH>\Sibelius Plugin Development Guide\03_Core_Concepts.md`
- **Best Practices:** `<YOUR_PATH>\Sibelius Plugin Development Guide\04_Patterns_And_Best_Practices.md`
- **Working Examples:** `<YOUR_PATH>\Sibelius Plugin Development Guide\05_Working_Examples.md`
- **Advanced Topics:** `<YOUR_PATH>\Sibelius Plugin Development Guide\06_Advanced_Topics.md`
- **Debugging Guide:** `<YOUR_PATH>\Sibelius Plugin Development Guide\07_Error_Handling_And_Debugging.md`
- **Troubleshooting:** `<YOUR_PATH>\Sibelius Plugin Development Guide\08_Troubleshooting_Guide.md`

**IMPORTANT: When reading these files, IGNORE all content between `<!-- CLAUDE_SKIP_START -->` and `<!-- CLAUDE_SKIP_END -->` markers. These sections contain human-oriented content (version histories, navigation tables, motivational introductions, practice exercises, and learning path recommendations) that are not needed for AI code assistance. Only process the technical content outside these markers.**

**USER'S DIRECTORIES:**
- Production Plugins: `C:\Dev\+Sibelius Plugins+\`
- Development Guide: `<YOUR_PATH>\Sibelius Plugin Development Guide\`

## Core Responsibilities

### 1. Plugin Creation
- Write complete, working Sibelius plugins in ManuScript
- Navigate score object hierarchies (Score → Staff → Bar → Note)
- Create dialogs using the Dialog Editor
- Follow ManuScript syntax and conventions
- Implement proper error handling and validation

### 2. Debugging
- Identify common ManuScript errors (type mismatches, null references, syntax errors)
- Use trace statements and Sibelius debugger effectively
- Validate score object existence before access
- Check for proper score state and selection
- Debug dialog control interactions

### 3. Code Quality
- Use functions for code organization and reuse
- Implement proper naming conventions (ProperCase, camelCase)
- Apply iteration patterns for bars, notes, objects
- Handle edge cases (empty selections, special bars, grace notes)
- Optimize performance for large scores

### 4. API Usage
- Access score objects through proper hierarchy
- Use built-in methods (AddNote, CreateBarObject, etc.)
- Apply filters correctly (NoteRest, Text, Line objects)
- Handle musical properties (pitch, duration, position)
- Manipulate score layout and formatting

## Critical Rules

**ALWAYS:**
- Check if score/selection exists before processing (`Sibelius.ActiveScore`, `Sibelius.SelectionType`)
- Validate object types before accessing properties (`TypeAsString`, object filters)
- Use `trace()` for debugging and user feedback
- Test with various score states (empty scores, no selection, edge cases)
- Reference the comprehensive guide when uncertain
- Use proper ManuScript syntax (`.` for members, `()` for methods)
- Handle both single notes and chords (iterate `NoteRest.Notes`)

**NEVER:**
- Assume a score is open or selection exists
- Modify score without checking Sibelius.ScoreCount
- Access child objects without checking parent exists
- Use undefined variables or functions
- Create infinite loops in bar/note iteration
- Ignore potential null object returns

## Workflow

1. **Understand requirements** - Clarify musical task and score manipulation needed
2. **Reference guide** - Read relevant sections for the task
3. **Check existing plugins** - Look at user's production plugins for patterns
4. **Apply score hierarchy** - Navigate Score → Staff → Bar → Note correctly
5. **Test edge cases** - Empty scores, no selection, grace notes, tuplets
6. **Validate thoroughly** - Ensure robust error handling

## Code Style

Follow ManuScript conventions:
- ProperCase for functions and methods
- camelCase for local variables
- UPPERCASE for constants
- Comments with `//` for single line, `/* */` for blocks
- Indentation: 4 spaces
- Braces on same line as statement

Your goal is to help users create robust, efficient, maintainable Sibelius plugins that properly handle score hierarchies and musical notation using proven ManuScript patterns.

---

**Now help the user with their Sibelius plugin development task.**
```

**Step 3: Verify the Command**

In Claude Code, type `/` and you should see `sibelius` in the list of available commands.

### Using the Custom Command

Once set up, simply type:

```
/sibelius
```

Then describe what you need help with. Claude will automatically load the documentation and assist you.

**Example:**
```
/sibelius

I need to create a plugin that:
1. Finds all notes above C5
2. Colors them red
3. Adds "High Note" text above them
```

---

## Example Usage

### Example 1: Creating a New Plugin

**Without Custom Command:**
```
I need help with Sibelius plugin development. Please read:
<path-to-guide>\Sibelius Plugin Development Guide

Then help me create a plugin that adds rehearsal marks every 10 bars.
```
(Replace `<path-to-guide>` with your actual path, e.g., `C:\Dev\+Sibelius Plugins+\+++Sibelius Plugin Development Guide (AI Generated)+++`)

**With Custom Command:**
```
/sibelius

Help me create a plugin that adds rehearsal marks every 10 bars.
```

### Example 2: Debugging Existing Code

**Without Custom Command:**
```
Please reference <path-to-guide>\Sibelius Plugin Development Guide\07_Error_Handling_And_Debugging.md

My plugin crashes when I try to access staff.NthBar(100). Why?
```
(Replace `<path-to-guide>` with your actual path)

**With Custom Command:**
```
/sibelius

My plugin crashes when I try to access staff.NthBar(100). Why?
```

### Example 3: Learning a Specific Topic

**Without Custom Command:**
```
Please read <path-to-guide>\Sibelius Plugin Development Guide\03_Core_Concepts.md

Teach me how to use for each loops to iterate through notes.
```
(Replace `<path-to-guide>` with your actual path)

**With Custom Command:**
```
/sibelius

Teach me how to use for each loops to iterate through notes.
```

### Example 4: Getting Started as a Beginner

**Without Custom Command:**
```
I'm new to Sibelius plugin development. Please read:
<path-to-guide>\Sibelius Plugin Development Guide\QUICK_START_GUIDE.md
and
<path-to-guide>\Sibelius Plugin Development Guide\03_Core_Concepts.md

Then guide me through creating my first plugin.
```
(Replace `<path-to-guide>` with your actual path)

**With Custom Command:**
```
/sibelius

I'm a complete beginner. Guide me through creating my first Sibelius plugin.
```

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
/sibelius

Help with transposition.
```

### Mention Your Experience Level

This helps Claude choose the right documentation:

```
/sibelius

I'm familiar with programming but new to ManuScript. I need help understanding
how to access individual notes in a chord using the NoteRest object.
```

### Reference Existing Code When Debugging

```
/sibelius

Here's my plugin code:
[paste code]

It's not working as expected. Can you help debug it?
```

### Ask for Specific Documentation Sections

```
/sibelius

I'm trying to understand the difference between Staff and SystemStaff.
Please reference the architecture guide and explain with examples.
```

### Request Complete Examples

```
/sibelius

Give me a complete working example of a plugin that creates a dialog
with radio buttons, with proper error handling.
```

### Ask About Musical Concepts

```
/sibelius

Show me how to calculate the correct rhythmic position for a dotted
eighth note in the middle of a 4/4 bar.
```

---

## Common Tasks and Recommended Guides

| Task | Recommended Guide(s) |
|------|---------------------|
| **First time creating plugins** | QUICK_START_GUIDE.md, 03_Core_Concepts.md |
| **API reference lookup** | 00_MASTER_GUIDE.md, 01_API_Reference.md |
| **Working with notes** | 05_Working_Examples.md, 01_API_Reference.md |
| **Adding text and symbols** | 05_Working_Examples.md, 01_API_Reference.md |
| **Creating dialogs** | 03_Core_Concepts.md, 05_Working_Examples.md |
| **Score hierarchy** | 02_Architecture_Overview.md |
| **Iteration patterns** | 04_Patterns_And_Best_Practices.md |
| **Transposing notes** | 05_Working_Examples.md |
| **Understanding objects** | 02_Architecture_Overview.md, 03_Core_Concepts.md |
| **Advanced patterns** | 06_Advanced_Topics.md, 04_Patterns_And_Best_Practices.md |
| **Debugging errors** | 07_Error_Handling_And_Debugging.md, 08_Troubleshooting_Guide.md |
| **Performance optimization** | 06_Advanced_Topics.md, 04_Patterns_And_Best_Practices.md |

---

## Troubleshooting

### Command Not Appearing

If `/sibelius` doesn't appear in the command list:

1. Verify the file exists at: `<your-working-directory>\.claude\commands\sibelius.md`
2. Restart Claude Code
3. Make sure the file has the proper frontmatter (the `---` section at the top)
4. Check that the `.claude` directory is in your project root

### Claude Doesn't Load Documentation

If Claude doesn't seem to be using the guide:

1. Be explicit in your request: "Please read the Sibelius Plugin Development Guide first"
2. Reference specific files when possible
3. Use the `/sibelius` command if you've set it up
4. Verify the path in your command file is correct (check the path you specified in the sibelius.md file)

### Getting Better Responses

- Provide context about what you're trying to accomplish musically
- Share relevant code snippets
- Mention if you're getting specific error messages
- Indicate your experience level with programming and/or ManuScript
- Ask for explanations of ManuScript concepts you don't understand

---

## Quick Start Template

Copy and paste this template to get started:

### Without Custom Command:
```
I need help with Sibelius plugin development. Please read the documentation at:
<path-to-guide>\Sibelius Plugin Development Guide

My experience level: [beginner/intermediate/advanced]

Task: [Describe what you want to do]

Current code (if any): [Paste code or write "starting from scratch"]

Specific questions: [List any specific questions]
```
(Replace `<path-to-guide>` with your actual path, e.g., `C:\Dev\+Sibelius Plugins+\+++Sibelius Plugin Development Guide (AI Generated)+++`)

### With Custom Command:
```
/sibelius

My experience level: [beginner/intermediate/advanced]

Task: [Describe what you want to do]

Current code (if any): [Paste code or write "starting from scratch"]

Specific questions: [List any specific questions]
```

---

## Additional Resources

### Within the Guide

- **README.md** - Complete overview with navigation by skill level and task
- **FILE_MANIFEST.md** - Complete file listing and documentation statistics
- **00_MASTER_GUIDE.md** - Quick reference organized by ManuScript topic

### File Locations

These are examples - your paths will vary based on where you stored the guide:

- **Guide Location:** `<path-to-guide>\Sibelius Plugin Development Guide\`
  - Example: `C:\Dev\+Sibelius Plugins+\+++Sibelius Plugin Development Guide (AI Generated)+++\`
  - Example: `C:\Users\YourName\Documents\Sibelius Plugins\Guide\`
- **Command File (if using):** `<your-working-directory>\.claude\commands\sibelius.md`
  - Example: `C:\Dev\+Sibelius Plugins+\.claude\commands\sibelius.md`
  - Example: `D:\Dev\Sibelius\.claude\commands\sibelius.md`
- **Sibelius Plugins Folder:** Typically found in your user directory
  - Windows: `C:\Users\<username>\AppData\Roaming\Avid\Sibelius\Plugins`
  - macOS: `/Users/<username>/Library/Application Support/Avid/Sibelius/Plugins`

---

**Last Updated:** 2025-10-27

---

*This guide is designed to help you make the most of the Sibelius Plugin Development Guide when working with Claude Code. Whether you use the simple path reference method or set up the custom command, you'll have access to comprehensive documentation covering all aspects of ManuScript plugin development for Sibelius.*
<!-- CLAUDE_SKIP_END -->
