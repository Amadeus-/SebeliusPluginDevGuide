# Sibelius Plugin Quick Start Guide

**A 5-10 Minute Tutorial for Absolute Beginners**

---

## Table of Contents

- [Introduction](#introduction)
- [What You'll Learn](#what-youll-learn)
- [Prerequisites](#prerequisites)
- [Step 1: Creating Your First Plugin](#step-1-creating-your-first-plugin)
- [Step 2: Understanding the Basic Structure](#step-2-understanding-the-basic-structure)
- [Step 3: Adding Simple Functionality](#step-3-adding-simple-functionality)
- [Step 4: Working with Score Elements](#step-4-working-with-score-elements)
- [Step 5: Your First Complete Plugin](#step-5-your-first-complete-plugin)
- [Next Steps](#next-steps)
- [Quick Reference](#quick-reference)

---

<!-- CLAUDE_SKIP_START -->
## Introduction

Welcome to Sibelius plugin development! This guide will get you from zero to your first working plugin in about 10 minutes. ManuScript is a simple, music-focused programming language designed specifically for Sibelius.

## What You'll Learn

By the end of this guide, you'll be able to:
- Create a new plugin from scratch
- Understand the Initialize and Run methods
- Add text to a score programmatically
- Run and test your plugin

## Prerequisites

- Sibelius | Ultimate installed and running
- An open score (any score will do)
- Basic familiarity with any programming language (helpful but not required)
<!-- CLAUDE_SKIP_END -->

---

## Step 1: Creating Your First Plugin

Let's create a simple plugin that adds text to your score.

### 1.1 Open the Plugin Editor

1. Start Sibelius and open or create a new score
2. Go to **File > Plug-ins > Edit Plug-ins**
3. Click **New** in the dialog that appears

### 1.2 Name Your Plugin

You'll be prompted for three pieces of information:

- **Internal name**: `HelloWorld` (used as the filename)
- **Menu name**: `Hello World` (displayed in menus)
- **Category name**: `Tutorial` (creates a new menu category)

Click **OK** when done.

### 1.3 Find Your Plugin

Your new plugin now appears in **Home > Plug-ins > Tutorial > Hello World**.

If you run it now, it will just display a message box saying "HelloWorld" - this is the default behavior Sibelius creates for you.

---

## Step 2: Understanding the Basic Structure

Let's look at what Sibelius created for you.

### 2.1 Open Your Plugin for Editing

1. Go to **File > Plug-ins > Edit Plug-ins** again
2. Select **Tutorial/HelloWorld (user copy)** from the list
3. Click **Edit** (or double-click the plugin name)

You'll see the plugin editor with three tabs: **Methods**, **Dialogs**, and **Data**.

### 2.2 The Two Essential Methods

Every plugin has at least two methods:

#### Initialize Method

```manuscript
{
    // This method is called when Sibelius starts up
    // It adds the plugin to the menu
    AddToPluginsMenu("Hello World", "Tutorial");
}
```

**Purpose**: Registers your plugin with Sibelius when the program starts. You rarely need to change this.

#### Run Method

```manuscript
{
    // This method is called when you run the plugin
    Sibelius.MessageBox("HelloWorld");
}
```

**Purpose**: Contains the code that executes when you select your plugin from the menu. This is where you'll do your work.

### 2.3 Edit the Run Method

1. Click on **Run** in the Methods list
2. Click **Edit** (or double-click **Run**)
3. You'll see the code editor

---

## Step 3: Adding Simple Functionality

Let's modify the Run method to do something more interesting.

### 3.1 Simple Calculations

Replace the Run method with this code:

```manuscript
{
    x = 1;
    x = x + 1;
    Sibelius.MessageBox("1 + 1 = " & x);
}
```

**What this does:**
- Line 1: Creates a variable `x` and sets it to 1
- Line 2: Adds 1 to `x` (now `x` equals 2)
- Line 3: Shows a message box with the result
- The `&` operator combines strings (text)

**Try it:**
1. Click **OK** to close the editor
2. Click **Close** to close the plugin editor
3. Run your plugin from **Home > Plug-ins > Tutorial > Hello World**
4. You should see "1 + 1 = 2"

### 3.2 Check Your Syntax

Before running code, you can check for errors:
- Click the **Check Syntax** button in the code editor
- Sibelius will tell you if there are any obvious mistakes

---

## Step 4: Working with Score Elements

Now let's interact with an actual musical score.

### 4.1 Understanding the Score Hierarchy

Sibelius organizes music in a hierarchy:

```
Score
  ├── Staff 1
  │     ├── Bar 1
  │     │     ├── NoteRest (chords, notes, rests)
  │     │     ├── Text
  │     │     └── Other bar objects
  │     ├── Bar 2
  │     └── Bar 3...
  ├── Staff 2
  └── System Staff (for titles, tempo, rehearsal marks)
```

### 4.2 Get the Active Score

Every plugin that works with music starts the same way:

```manuscript
score = Sibelius.ActiveScore;
```

This gets the currently open score and stores it in a variable called `score`.

### 4.3 Get a Staff and Bar

To add something to a score, you need to know WHERE to add it:

```manuscript
score = Sibelius.ActiveScore;
staff = score.NthStaff(1);      // Get the first staff
bar = staff.NthBar(1);           // Get the first bar of that staff
```

**Note**: Staves and bars are numbered starting from 1, not 0.

---

## Step 5: Your First Complete Plugin

Let's create a plugin that adds performance instructions to your score.

### 5.1 The Complete Code

Edit your Run method to contain this code:

```manuscript
{
    // Get the active score
    score = Sibelius.ActiveScore;

    // Get the first staff and first bar
    staff = score.NthStaff(1);
    bar = staff.NthBar(1);

    // Add text at the beginning of the bar (position 0)
    // "Technique" is the text style to use
    bar.AddText(0, "pizz.", "Technique");

    // Show a confirmation message
    Sibelius.MessageBox("Added 'pizz.' to bar 1!");
}
```

### 5.2 Understanding the AddText Method

```manuscript
bar.AddText(position, text, style);
```

**Parameters:**
- `position`: Where in the bar (0 = start, 256 = one quarter note in, etc.)
- `text`: The text to display
- `style`: The text style (must be a staff text style like "Technique", "Expression", "Plain")

### 5.3 Using Predefined Constants

Instead of numbers like 256, use named constants for clarity:

```manuscript
bar.AddText(0, "pizz.", "Technique");              // At the start
bar.AddText(Quarter, "arco", "Technique");         // After 1 quarter note
bar.AddText(Quarter*2, "sul pont.", "Technique");  // After 2 quarter notes
bar.AddText(DottedQuarter, "text", "Technique");   // After dotted quarter
```

**Available constants:**
- `Breve`, `Whole`, `Half`, `Quarter`, `Eighth`, `Sixteenth`, `ThirtySecond`, `SixtyFourth`
- British equivalents: `Semibreve`, `Minim`, `Crotchet`, `Quaver`, `Semiquaver`, `Demisemiquaver`, `Hemidemisemiquaver`
- Dotted versions: `DottedHalf`, `DottedQuarter`, etc.

### 5.4 Test Your Plugin

1. Make sure you have a score open with at least one staff
2. Run your plugin: **Home > Plug-ins > Tutorial > Hello World**
3. You should see "pizz." appear at the start of bar 1!

---

<!-- CLAUDE_SKIP_START -->
## Next Steps

Congratulations! You've created your first working Sibelius plugin. Here's what to explore next:

### Immediate Next Steps

1. **Experiment with variations:**
   - Change the text to something else
   - Try different positions (Quarter, Half, etc.)
   - Try different text styles ("Expression", "Plain")

2. **Add text to multiple bars:**
   ```manuscript
   for i = 1 to 5 {
       bar = staff.NthBar(i);
       bar.AddText(0, "Bar " & i, "Technique");
   }
   ```

3. **Add system text (titles, tempo):**
   ```manuscript
   sys = score.SystemStaff;
   bar = sys.NthBar(1);
   bar.AddText(0, "Allegro", "Tempo");
   ```

### Further Learning

- **[03_Core_Concepts.md](03_Core_Concepts.md)** - Learn about loops, conditionals, and objects
- **[05_Working_Examples.md](05_Working_Examples.md)** - See 20+ complete, ready-to-use examples
- **[01_API_Reference.md](01_API_Reference.md)** - Complete reference for all objects and methods
<!-- CLAUDE_SKIP_END -->

---

## Quick Reference

### Essential Plugin Structure

```manuscript
// Run method - executes when plugin is selected
{
    // 1. Get the score
    score = Sibelius.ActiveScore;

    // 2. Get a staff
    staff = score.NthStaff(1);

    // 3. Get a bar
    bar = staff.NthBar(1);

    // 4. Do something!
    bar.AddText(0, "Hello!", "Technique");
}
```

### Common Operations

```manuscript
// Display a message
Sibelius.MessageBox("Hello!");

// Add staff text (technique, expression, etc.)
bar.AddText(position, "text", "Technique");

// Add system text (tempo, titles, etc.)
systemBar = score.SystemStaff.NthBar(1);
systemBar.AddText(0, "Allegro", "Tempo");

// Loop through bars
for i = 1 to 10 {
    bar = staff.NthBar(i);
    // do something with bar
}

// Variables
x = 5;              // number
name = "John";      // string (text)
result = x & name;  // combine strings: "5John"
```

### Position Constants

```
Whole = 1024        Semibreve = 1024
Half = 512          Minim = 512
Quarter = 256       Crotchet = 256
Eighth = 128        Quaver = 128
Sixteenth = 64      Semiquaver = 64
```

### Text Styles

**Staff Text Styles** (for regular staves):
- "Technique" - Performance instructions (pizz., arco, etc.)
- "Expression" - Dynamic expressions (dolce, espressivo, etc.)
- "Plain" - Plain text

**System Text Styles** (for system staff):
- "Tempo" - Tempo markings (Allegro, Andante, etc.)
- "Title" - Main title
- "Subtitle" - Subtitle/Composer
- "Composer" - Composer name

### Getting Help

- **Check Syntax**: Use the "Check Syntax" button in the code editor
- **Trace Window**: Use `trace("Debug message");` to print debug info
- **Stop Plugin**: If your plugin gets stuck, use the "Stop Plug-in" button that appears when running

---

<!-- CLAUDE_SKIP_START -->
## Tips for Success

1. **Start simple**: Get one thing working before adding complexity
2. **Use Check Syntax**: Catch errors before running your plugin
3. **Comment your code**: Use `//` for notes to yourself
4. **Test frequently**: Run your plugin often as you develop
5. **Save versions**: Keep working copies as you experiment
<!-- CLAUDE_SKIP_END -->

### Common Beginner Mistakes

❌ **Forgetting semicolons**
```manuscript
x = 1  // ERROR - missing semicolon
```

✅ **Always end statements with semicolons**
```manuscript
x = 1;  // Correct
```

❌ **Using + to combine strings**
```manuscript
result = "Hello" + "World";  // This adds numbers, not strings!
```

✅ **Use & to combine strings**
```manuscript
result = "Hello" & "World";  // Correct: "HelloWorld"
```

❌ **Forgetting braces**
```manuscript
if (x = 1)
    Sibelius.MessageBox("Hi");  // ERROR - needs braces
```

✅ **Always use braces for blocks**
```manuscript
if (x = 1) {
    Sibelius.MessageBox("Hi");  // Correct
}
```

---

<!-- CLAUDE_SKIP_START -->
**Version**: 1.0
**Last Updated**: 2025
**Source**: Based on ManuScript Language Guide for Sibelius | Ultimate
**File**: `C:\Dev\+Sibelius Plugins+\+ManuScript_Language_Guide+.md`
<!-- CLAUDE_SKIP_END -->
